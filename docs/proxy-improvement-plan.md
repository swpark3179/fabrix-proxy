# fabrix-proxy 개선 계획 — 0.4.1 비교 문서 반영

## 배경

`fabrix-proxy-0.4.1` 과 이 저장소를 비교한 문서는 이 저장소(Rust/Tauri)와 파이썬 형제 프로젝트 `fabrix-proxy-0.4.1`을
비교해, 0.4.1이 에이전트 클라이언트에서 정상 동작하는 이유를 두 가지로 지목합니다.

1. FabriX를 **ADK의 OpenAI 네이티브 경로**(`/adk/llm/chat/completions`)로 호출해 도구
   호출이 프롬프트 규약이 아니라 네이티브 `tools`/`tool_calls`로 오간다.
2. 하나의 파이프라인 위에 **세 가지 클라이언트 표면**(OpenAI Chat / Anthropic Messages /
   OpenAI Responses)을 모두 얹는다.

### 문서의 현황 인식과 실제 저장소의 차이 (조사로 확인)

문서의 "현재 저장소와의 차이" 절은 이 저장소를 실제보다 후하게 기술하고 있습니다.
**아래 항목은 저장소 전체 grep으로 0건임을 확인했습니다.**

| 문서의 서술 | 실제 |
|---|---|
| `src-tauri/src/anthropic.rs`, `proxy/convert.rs` 가 있어 Anthropic 스키마/변환 일부 존재 | **두 파일 다 없음.** `anthropic`·`x-api-key`·`claude-` 전부 0건 |
| `Config::default()` 의 `upstream = "openapi"`, ADK 경로도 구현되어 있으나 기본이 아님 | **`upstream` 필드 자체가 없음.** ADK 코드도 없음 |
| `chat.rs` 에 "ADK는 이미 OpenAI를 말한다" 분기가 있음 | 그런 분기 없음 |
| ADK 경로의 `tool_choice: auto` 제거·도구 미지원 400 재시도·컨텍스트 초과 재시도 | **재시도 로직이 한 줄도 없음.** 상위 호출은 `chat.rs:584` 단 한 번 |
| Keycloak 토큰 | Keycloak/OAuth/Bearer 코드 없음. 상위 인증은 `x-fabrix-client`+`x-openapi-token` 정적 헤더 2개뿐 (`fabrix.rs:952-959`) |

즉 실제 격차는 문서가 말한 것보다 **큽니다**. 현재 상위 경로는 레거시
`/openapi/chat/v1/messages` 하나뿐이고, 도구 호출은 전부 `tools.rs` 의
`<tool_call>` 프롬프트 에뮬레이션입니다.

문서가 맞게 짚은 것: 노출 엔드포인트는 `/v1/chat/completions`·`/v1/models`·
`/v1/models/{id}`·`/v1/images/*`·`/health` 와 `/v1` 없는 별칭들뿐이고
(`proxy/mod.rs:92-105`), `/v1/messages`·`/v1/messages/count_tokens`·`/v1/responses`
는 없습니다. 기본 포트도 8787 (`config.rs:15`) 로 0.4.1 의 8100 과 다릅니다.

### 확정한 방향

- **단계적 진행**: 클라이언트 표면을 먼저, ADK 업스트림은 그 뒤에.
- **ADK 인증은 미지수** → 계획 맨 앞에 정찰(probe) 단계를 둔다.
- **실제 대상 클라이언트는 OpenCode** (`/v1/chat/completions`).
- **기본 포트를 8100 으로 변경**.

> **순서에 대한 메모.** OpenCode 는 이미 있는 `/v1/chat/completions` 만 쓰므로,
> 2단계(표면 3종)는 OpenCode 체감을 바꾸지 못합니다. OpenCode 의 도구 호출 신뢰도를
> 실제로 올리는 것은 3단계(ADK 네이티브 도구)입니다. 2단계는 Codex·Claude Code 를
> 위한 선투자입니다. 0·1단계를 끝낸 뒤 **3단계를 2단계보다 먼저** 하고 싶으면 그렇게
> 해도 무방합니다 — 1단계가 두 갈래의 공통 토대이고, 2·3단계는 서로 독립입니다.

---

## 0단계 — 기반 정리 (독립 머지 가능, 위험 없음)

### 0-1. 기본 포트 8787 → 8100

- `src-tauri/src/config.rs:15` `DEFAULT_PORT` 상수만 바꾸면 `Default::default()`
  (`config.rs:66`) 가 따라옵니다.
- 하드코딩된 나머지를 상수로 돌립니다: `src/log.tsx:45`,
  `src/components/ConnectionForm.tsx:129`, `src-tauri/src/tray.rs:58`
  (트레이 메뉴 문구가 `"포트 8787"` 리터럴), `src-tauri/src/port.rs:73` (주석).
  프런트에는 상수가 없으므로 `src/lib/ipc.ts` 근처에 `DEFAULT_PORT = 8100` 을 두고 씁니다.
- **기존 사용자는 8787 그대로 유지됩니다.** `~/.fabrix-proxy/config.json` 에 `port` 가
  이미 저장돼 있어 `#[serde(default)]`(`config.rs:18`) 이 개입하지 않습니다. 이건
  의도한 동작 — 돌던 설정이 업데이트로 조용히 바뀌면 안 됩니다. README 에 명시합니다.
- README 의 8787 전부 교체: `README.md:9, 129, 477-499, 526, 546`.

### 0-2. ADK 정찰 — `scripts/probe-fabrix.mjs` 확장

3단계 전체가 "ADK 가 어떤 인증을 요구하는가" 하나에 걸려 있습니다. 코드를 쓰기 전에
**읽기 전용 스크립트로** 답을 얻습니다. 기존 프로브는 이미 `~/.fabrix-proxy/config.json`
에서 인증 정보를 읽고(`probe-fabrix.mjs:39-59`) 항목별로 표를 찍는 구조라, `adk` 그룹만
추가하면 됩니다.

`npm run probe -- adk` 가 시도할 것:

1. `fabrixBaseUrl` 의 **첫 호스트 라벨**에 `-adk` 를 붙여 ADK 호스트 유도
   (`nsds.example.com` → `nsds-adk.example.com`). 유도 결과를 먼저 출력.
2. `POST {adk}/adk/llm/chat/completions` 를 **기존 헤더 그대로**
   (`x-fabrix-client` + `x-openapi-token`) 최소 본문으로 호출 → 상태·본문 기록.
3. 같은 요청에 `Authorization: Bearer <--token=…>` 를 추가한 변형 (플래그로 토큰 주입).
4. `--auth-file=<경로>` 로 `fadk` 가 남긴 `auth.json` 을 읽어 토큰을 뽑는 변형.
5. `tools` 를 실은 요청 / `tool_choice: "auto"` 를 실은 요청 각각 → 400 문구 수집
   (`--enable-auto-tool-choice`·`--tool-call-parser` 계열이 나오는지).
6. ADK 쪽 모델 목록 경로 후보 몇 개를 GET → `modelGuid`/컨텍스트 길이를 서버가 주는지.

**산출물**: "ADK 는 X 인증을 요구하고, 모델 메타데이터는 서버가 준다/안 준다" 한 문장.
이 답이 3단계의 범위를 확정합니다. 이 단계는 저장소 동작을 전혀 바꾸지 않습니다.

---

## 1단계 — 파이프라인 이음매 추출 (동작 변경 0, 독립 머지 가능)

`chat::handle`(`chat.rs:318`) 은 HTTP·검증·번역·상위 호출·로그 `Ctx` 조립을 한 함수에
담고 있습니다. 표면을 셋으로 늘리려면 이 중 **프로토콜 중립적인 부분**을 먼저 떼어내야
합니다. 이 저장소는 같은 판단을 이미 한 번 했습니다 — `turn.rs:1-9` 의 주석이
"스트림/비스트림이 각자 조립하다 실제로 어긋났다"고 기록하고 있고, 그래서 `Turn` 이
생겼습니다. 표면 3개를 각자 조립시키면 같은 실패를 3배로 반복하게 됩니다.

### 새 파일 `src-tauri/src/proxy/pipeline.rs`

`chat.rs:410-616` 을 그대로 옮깁니다 (검증 → 모델 해석 → `fold_messages` → 도구
에뮬레이션 → `MessagesRequest` 조립 → echo 모델/지문 결정).

```rust
pub struct Prepared {
    pub payload: fabrix::MessagesRequest,
    pub tool_names: HashSet<String>,
    pub echo_model: String,
    pub fingerprint: Option<String>,
    pub plan: validate::Plan,
}

/// 실패는 이미 `ctx` 에 기록된 채로 완성된 `Response` 를 돌려줍니다 —
/// 호출자가 로그를 다시 조립할 일이 없게.
pub async fn prepare(
    state: &Shared, cfg: &Config, req: &ChatRequest,
    incoming: &Value, ctx: &mut Ctx,
) -> Result<Prepared, Response>;
```

### 새 파일 `src-tauri/src/proxy/wire.rs`

프로토콜별 SSE 직렬화를 분리합니다. Anthropic 과 Responses 는 `data:` 만으로 부족하고
`event:` 줄이 필요하므로, 프레임에 이벤트 이름 자리를 둡니다.

```rust
/// SSE 프레임 하나. `event` 가 `None` 이면 `data:` 줄만 씁니다(OpenAI Chat).
pub struct Frame { pub event: Option<&'static str>, pub data: String }

pub trait Wire {
    fn open(&mut self, echo_model: &str, id: &str, created: i64) -> Vec<Frame>;
    fn piece(&mut self, piece: &turn::Piece) -> Vec<Frame>;
    fn error(&mut self, env: &ErrorEnvelope) -> Vec<Frame>;
    fn close(&mut self, finish: &str, usage: Option<&Usage>) -> Vec<Frame>;
    fn done(&mut self) -> Vec<Frame>;  // OpenAI 는 `[DONE]`, 나머지는 빈 벡터
}
```

`chat.rs:636` `emit_chunks` 와 `:626` `sse_data` 가 첫 구현체 `wire::OpenAiChat` 이
됩니다. 트레이트를 쓰는 이유: 세 구현이 각자 상태를 들고 있습니다 (Anthropic 은
content block 인덱스, Responses 는 `output_index`/`sequence_number`). 이 저장소는
추상화가 적은 편이라 열거형 디스패치도 가능하지만, 상태 필드가 구현마다 달라
트레이트 쪽이 깔끔합니다.

### `stream_response`/`collect_response` 를 제네릭화

`chat.rs:827-955`(`stream_response`)·`:958-1127`(`collect_response`) 를 `pipeline.rs`
로 옮기고 `W: Wire` 로 매개변수화합니다. **손대지 않을 것**: 원문 캡처 순서
(`chat.rs:872` — 디코드 **전** 바이트), `Drop` 기반 로그 기록(`chat.rs:710-788` — 클라이언트가
끊어도 남아야 함), 오류 청크 → finish 청크 → usage 청크 → `[DONE]` 의 방출 순서
(`chat.rs:909-938`), 비스트림 응답이 SSE 로 올 때의 폴백(`chat.rs:1006-1020`).

`chat::handle` 은 얇은 껍데기가 됩니다: 본문 읽기 → `authorize` → `ChatRequest` 파싱 →
`pipeline::prepare` → `pipeline::run(wire::OpenAiChat::new(), …)`.

**검증**: 이 단계는 동작을 1비트도 바꾸지 않아야 합니다. 기존 279개 테스트
(inline `#[cfg(test)]` + `tests/proxy_http.rs` 의 47개 `#[tokio::test]`) 가 **수정 없이**
전부 통과하는 것이 완료 조건입니다.

---

## 2단계 — 클라이언트 표면 3종

라우터(`mod.rs:92-105`)에 추가하고, `mod.rs:129` 의 `not_found` 안내 문구와
`mod.rs:173` 의 405 문구도 함께 갱신합니다(둘 다 엔드포인트 목록을 하드코딩하고 있음).
`/v1` 없는 별칭도 기존 관행대로 답니다.

### 2-1. `POST /v1/responses` — Codex CLI (`wire_api = "responses"`)

새 파일 `src-tauri/src/proxy/responses.rs`.

**요청 → 내부 `ChatRequest`**
- `instructions` → 맨 앞 system 메시지
- `input`: 문자열이면 단일 user 메시지. 배열이면 항목별로
  - `message` → `Message{role, content}` (파트 `input_text`/`output_text`/`input_image`.
    `input_image` 관용은 `openai.rs:373-380` 에 이미 있음)
  - `function_call` → assistant + `tool_calls` (`tool_call_id = call_id`)
  - `function_call_output` → `role:"tool"` 메시지
  - `reasoning` → 버림 (상위로 되먹일 수 없음)
  - `item_reference` → 400 (이 프록시는 상태를 저장하지 않음)
- 평면 `tools`(`{type:"function", name, description, parameters}`) → OpenAI 중첩 형태
- 관용하고 무시: `store`, `metadata`, `include`, `parallel_tool_calls`, `text`,
  `reasoning`. 400 으로 거절: `previous_response_id` (무상태이므로 조용히 무시하면
  Codex 가 대화가 이어진 줄 압니다 — `validate.rs:7-14` 의 "조용한 실패가 규약 위반보다
  나쁘다" 원칙 그대로).

**응답** — `wire::Responses` 구현체:
- 비스트림: `{id, object:"response", created_at, status:"completed", model,
  output:[{type:"message", content:[{type:"output_text", text}]}, {type:"function_call",
  call_id, name, arguments}], usage:{input_tokens, output_tokens, total_tokens}}`
- 스트림: `response.created` → `response.in_progress` →
  `response.output_item.added` → `response.content_part.added` →
  `response.output_text.delta`(반복) → `response.content_part.done` →
  `response.output_item.done` → `response.completed`.
  도구 호출은 `response.output_item.added`(function_call, 빈 arguments) →
  `response.function_call_arguments.delta` → `response.function_call_arguments.done` →
  `response.output_item.done`.
  모든 프레임에 `event:` 줄과 `sequence_number` 필요. `[DONE]` 은 보내지 않습니다.

**주의**: 현재 `Turn` 은 도구 호출을 **닫는 태그를 본 뒤 통째로** 내놓습니다
(`chat.rs:1340-1342`, `ToolCallDelta::whole` `openai.rs:536`). 따라서
`function_call_arguments.delta` 는 한 방에 전체 인자가 나갑니다 — 규약 위반은
아니지만 README 에 적어 둡니다.

### 2-2. `POST /v1/messages/count_tokens` — Claude Code

가장 작고 독립적이라 먼저 붙입니다. `/v1/messages` 가 아직 없어도 Claude Code 의
첫 호출 404 를 없앱니다.

- 요청을 2-3 과 같은 변환기로 `ChatRequest` 로 바꾸고, `pipeline::prepare` 가 만드는
  것과 **같은 프롬프트 문자열**(`chat.rs:570-576` 의 `prompt_text` — 주입된 도구 규약
  포함)을 만들어 `usage::approx_tokens`(`usage.rs:45`) 를 태웁니다.
- 응답: `{"input_tokens": N}`.
- **정직성**: 이 저장소는 토크나이저 크레이트를 의도적으로 거부합니다
  (`usage.rs` 모듈 주석, `README.md:670-678`). 따라서 값은 글자수 기반 **추정**입니다.
  기존 관행대로 `x-fabrix-usage: estimated` 헤더를 함께 내보내고
  (`mod.rs:114` 가 이미 CORS 로 노출), README 에 "Claude Code 는 이 값으로 컴팩션 시점을
  정하므로, 과소 추정이면 컨텍스트 초과가, 과대 추정이면 이른 컴팩션이 납니다" 라고
  명시합니다.

### 2-3. `POST /v1/messages` — Claude Code (Anthropic Messages)

새 파일 `src-tauri/src/proxy/anthropic.rs` (스키마 + 변환) 와 `wire::Anthropic`.

**인증**: Claude Code 는 `Authorization` 이 아니라 **`x-api-key`** 헤더와
`anthropic-version` 을 보냅니다. `authorize`(`mod.rs:262-287`) 가 `authorization` 만
읽으므로 `x-api-key` 폴백을 추가합니다. `inbound_auth_line`(`mod.rs:290`) 도 같이.

**요청 → `ChatRequest`**
- `system`(문자열 또는 텍스트 블록 배열) → system 메시지
- 콘텐츠 블록: `text` → 텍스트, `image` → `image_url` 파트,
  `tool_use` → assistant `tool_calls` (`arguments` 는 `input` 을 JSON 직렬화),
  `tool_result` → `role:"tool"` 메시지 (`tool_call_id = tool_use_id`; 블록 하나당 한 개),
  `thinking`/`redacted_thinking` → 버림, `document` → 400 (미지원)
- `tools`(`{name, description, input_schema}`) → OpenAI `tools` (`input_schema` →
  `parameters`)
- `tool_choice`: `auto`→`auto`, `any`→`required`, `tool`→`{type:"function",…}`, `none`→`none`
- `max_tokens` 는 Anthropic 에서 **필수** — 없으면 400
- 관용하고 무시: `metadata`, `thinking`, `stop_sequences`(→ OpenAI `stop` 로 전달,
  4개 초과는 `validate.rs:163-171` 이 이미 거절)

**모델 이름 해석** — 문서가 짚지 않은 실전 함정입니다. Claude Code 는
`claude-sonnet-4-5-…` 같은 이름을 보내는데 `find_model`(`fabrix.rs:133-143`) 은
**의도적으로 폴백하지 않습니다**(`chat.rs:454-456`: "오타가 성공처럼 보이는 조용한
실패"를 막기 위함). 그 원칙을 지키되 예외를 좁게 둡니다:

1. alias/UUID/대소문자 무시 매칭을 먼저 시도.
2. 실패하고 이름이 `claude-` 로 시작하면 **설정의 기본 모델로 폴백하고**
   `ctx.model_defaulted = true` 로 로그에 남깁니다 (`chat.rs:488-490` 과 동일한 표시).
   Claude Code 는 모델 목록을 조회하지 않고 자기 이름을 보내므로, 여기서 404 를 내면
   설정할 방법이 없습니다.
3. 그 외 미매칭은 지금처럼 404 (`models::not_found_envelope`).

응답의 `model` 필드는 `chat.rs:605-611` 과 같이 **요청받은 문자열을 그대로** 되돌립니다.

**응답** — `wire::Anthropic`:
- 비스트림: `{id:"msg_…", type:"message", role:"assistant", model,
  content:[{type:"text",…},{type:"tool_use", id, name, input}],
  stop_reason, stop_sequence, usage:{input_tokens, output_tokens}}`
- `stop_reason` 매핑: `tool_calls`→`tool_use`, `length`→`max_tokens`,
  `stop`→`end_turn`. `Turn::finish_reason()`(`turn.rs:208`) 의 결과를 여기서만 접습니다.
- 스트림: `message_start` → (블록마다) `content_block_start` /
  `content_block_delta`(`text_delta` 또는 `input_json_delta`) / `content_block_stop` →
  `message_delta`(`stop_reason`+`usage.output_tokens`) → `message_stop`.
  오류는 `event: error` 로 (`chat.rs:909-914` 의 오류 청크 자리에 대응).
- `thinking` 블록은 만들지 않고, `Piece::Reasoning` 은 버립니다 — Anthropic 의
  thinking 블록은 서명(signature)을 요구하는데 우리가 만들어 낼 수 없습니다.

### 2-4. 로그 창 (4칸) 유지

세 표면 모두 `chat.rs` 의 `Ctx`(≈`chat.rs:250-316`) 를 그대로 씁니다.
- ① 칸: **클라이언트가 보낸 원본**(Anthropic/Responses 본문). 변환 후 `ChatRequest` 가
  아닙니다 — "우리가 뭘 받았나" 가 이 칸의 뜻입니다.
- ② 칸: 지금처럼 FabriX `MessagesRequest`.
- ③/④ 칸: 변경 없음. ③ 칸의 "돌려준 응답" 은 해당 프로토콜의 응답이 됩니다.
- `Ctx` 에 `surface: &'static str`("chat"/"messages"/"responses") 한 필드를 더해
  로그 목록에서 구분되게 합니다 (`logstore.rs` 엔트리와 `src/components/log/` 표시).

---

## 3단계 — ADK 업스트림 + 네이티브 도구 + 재시도 방어

**0-2 정찰 결과에 따라 범위가 정해집니다.** 아래는 "ADK 가 도달 가능하다"는 전제의 설계.

### 3-1. 설정

`config.rs:19-58` 에 필드 추가. 구조체에 `#[serde(default)]`(`config.rs:18`) 가 있어
기존 `config.json` 은 그대로 로드됩니다.

```rust
pub upstream: Upstream,          // enum { Openapi, Adk }, rename_all="lowercase"
pub adk_base_url: String,        // 비면 fabrix_base_url 첫 호스트 라벨 + "-adk" 로 유도
pub adk_bearer_token: String,    // 사용자가 붙여넣는 액세스 토큰 (1차)
pub adk_auth_file: String,       // fadk 가 남긴 auth.json 경로 (2차)
pub models_meta: Vec<ModelMeta>, // alias, modelGuid, maxContextTokens, supportsToolChoice
```

**기본값은 `Openapi` 를 유지합니다.** 문서는 ADK 를 기본으로 고정하자고 하지만, 인증이
확인되기 전에 기본을 뒤집으면 모든 기존 설치가 한 번에 죽습니다. 온보딩
(`ConnectionForm.tsx`, `variant: 'onboarding'`) 에서 명시적으로 고르게 하고, 정찰과
실사용으로 ADK 가 안정된 뒤 별도 커밋에서 기본을 옮깁니다.

### 3-2. 모델 메타데이터

`ResolvedModel`(`fabrix.rs:44-54`) 에 `guid: Option<String>`,
`max_context_tokens: Option<u32>`, `supports_tool_choice: bool` 을 더합니다.
- ADK 가 목록을 준다면 `build_aliases`(`fabrix.rs:90-126`) 대응 함수에서 채웁니다.
- 안 준다면 `config.models_meta` 에서 alias 로 조인합니다. **이쪽을 먼저 만듭니다** —
  서버 의존이 없어 정찰 결과와 무관하게 진행 가능합니다.
- `ModelRow`(`commands.rs:60-69`) 와 모델 창(`src/components/models/ModelTable.tsx`) 에
  컬럼을 늘려 사용자가 값을 확인·입력할 수 있게 합니다.

### 3-3. 클라이언트 이음매

`state.rs:144-155` `fabrix_client()` 가 유일한 생성 지점이고 `chat.rs:584` 가 유일한
호출 지점입니다. **열거형 디스패치**를 씁니다 — 이 저장소는 구체 타입 위주라
트레이트 객체가 튑니다.

```rust
pub enum ChatUpstream { Openapi(FabrixClient), Adk(AdkClient) }
```

`AdkClient` 는 `POST {adk}/adk/llm/chat/completions` 에 OpenAI Chat 본문을 거의 그대로
보내고, 헤더에 `Authorization: Bearer …`, `X-LLM-MODEL-GUID`,
`X-REQUEST-META`(= `{request_method, request_path, service_app:"adk",
service_host:"localhost"}` 의 JSON → base64; `proxy/b64.rs:10` 재사용) 를 답니다.

### 3-4. 네이티브 도구

`chat.rs:496-566` 이 모드 조건부가 됩니다. ADK 모드에서는:
- `fold_messages`(`fabrix.rs:292`)·`tools::render_system_block`(`tools.rs:42`)·
  `render_tail_reminder`(`tools.rs:109`) 를 **전부 건너뜁니다**. OpenAI `messages` 를
  그대로 실어 보냅니다.
- `Turn::new(HashSet::new(), true)` — `tool_names` 가 비면 스캐너는 스스로 통과 모드가
  됩니다(`turn.rs:93-94`). **`<think>` 분리는 계속 켭니다**: vLLM 계열 모델은 ADK 로
  붙어도 `<think>` 를 본문에 흘리고, 그건 도구 사용 여부와 무관한 오염입니다
  (`turn.rs:96-97` 이 이미 같은 이유를 적어 둠).
- ADK 는 OpenAI 청크를 그대로 주므로 `StreamDecoder`(`fabrix.rs:694`) 가 아니라
  OpenAI 청크용 디코더가 필요합니다. `StreamEvent`(`fabrix.rs:676-683`) 에
  **`ToolCall(ScannedCall)` 변종을 추가**하고 `Turn::push`(`turn.rs:118`) 가 이를
  `self.calls` + `Piece::Call` 로 바로 흘리게 합니다. 이러면 조립기가 하나로 유지되고
  1·2단계의 `wire::*` 구현 셋이 ADK 모드에서도 그대로 동작합니다.

### 3-5. 재시도 방어

`chat.rs:584` 의 단일 호출을 루프로 감쌉니다. `MessagesRequest`/ADK 페이로드는 참조로
소비되므로(`fabrix.rs:1017`) 응답 기계를 복제하지 않고 재전송할 수 있습니다.

- 전송 **전** 정리: `supports_tool_choice == false` 면 `tools`·`tool_choice` 제거;
  `tool_choice: "auto"` 는 항상 제거 (ADK/vLLM 에서 400 유발).
- 400 본문에 `--enable-auto-tool-choice` 또는 `--tool-call-parser` → 도구를 빼고 **1회**
  재시도.
- 컨텍스트 초과 400 → 본문에서 실제 입력 토큰 수를 파싱해 `max_tokens` 를 줄여 **1회**
  재시도.
- 입력이 `max_context_tokens` 의 80% 초과 → 컴팩션 경고를 로그 요약 줄과 응답 헤더에.
- **총 시도 상한 3회.** 무한 루프가 사내 쿼터를 태우는 것이 조용한 실패보다 나쁩니다.

**로그 정직성** (문서가 다루지 않은 부분): 한 요청이 여러 번 나가면 4칸이 거짓말을 하기
쉽습니다.
- ② 칸: 시도마다 `── 재시도 N (사유: 도구 미지원 400) ──` 구분선을 넣고 이어 붙입니다.
- ④ 칸: `RawBuf` 가 이미 append 구조라(`chat.rs:589, 595`) 시도별 상태 줄+본문이
  자연히 쌓입니다. 상한(`logstore::RAW_CAP`)은 그대로.
- 로그 요약 줄에 시도 횟수를 표기.

---

## 검증

### 자동 검증

```bash
cd src-tauri && cargo test          # 기존 279개 + 신규
cargo clippy --all-targets          # 릴리스 프로필이 엄격
npm run build                       # tsc --noEmit && vite build
```

**1단계의 완료 조건은 "기존 테스트를 한 줄도 고치지 않고 전부 통과"** 입니다.
동작을 바꾸는 리팩터링이면 이음매를 잘못 그은 것입니다.

신규 테스트:
- inline `#[cfg(test)]`: `responses.rs`·`anthropic.rs` 의 요청 변환(도구 왕복,
  `function_call_output`↔`tool_result`, 이미지 파트, 400 대상 필드),
  `wire.rs` 세 구현의 프레임 순서·`event:` 줄·`stop_reason` 매핑, 모델 이름 폴백 규칙.
- `src-tauri/tests/proxy_http.rs`: 표면별 스트림/비스트림 왕복, 도구 호출 한 턴,
  잘못된 메서드/경로 봉투, `x-api-key` 인증. 기존 `Upstream`(`:29-68`)·
  `spawn_proxy`(`:298`)·`isolate_home`(`:279`) 을 그대로 재사용합니다.
- 3단계용 노브: `Upstream` 에 `adk: bool`, `adk_tool_400: bool`,
  `adk_context_400: Option<u32>` 를 추가해 재시도 경로를 강제합니다.
  `mock-fabrix/server.mjs` 에도 대응 env 노브(`MOCK_ADK_*`)를 넣어 수동 확인이 되게 합니다.

### 수동 검증 (실제 클라이언트)

```bash
npm run mock                        # FabriX 스텁 :9900
npm run tauri dev                   # 앱 실행, Base URL 을 스텁으로

curl -i http://127.0.0.1:8100/v1/models
curl -N http://127.0.0.1:8100/v1/responses -H 'content-type: application/json' \
  -d '{"model":"fabrix-chat-4","instructions":"You are terse.","input":"안녕","stream":true}'
curl -N http://127.0.0.1:8100/v1/messages -H 'content-type: application/json' \
  -H 'x-api-key: sk-test' -H 'anthropic-version: 2023-06-01' \
  -d '{"model":"claude-sonnet-4-5","max_tokens":128,"messages":[{"role":"user","content":"안녕"}],"stream":true}'
curl -s http://127.0.0.1:8100/v1/messages/count_tokens -H 'content-type: application/json' \
  -d '{"model":"claude-sonnet-4-5","messages":[{"role":"user","content":"안녕"}]}'
```

그다음 실제 클라이언트로:
- **OpenCode** — `README.md:543-551` 의 `OPENCODE_CONFIG_CONTENT` 스니펫에서 포트만
  8100 으로. 도구를 쓰는 작업을 한 번 시켜 에이전트 루프가 이어지는지 확인.
- **Codex CLI** — `wire_api = "responses"`, `base_url = http://127.0.0.1:8100/v1`.
- **Claude Code** — `ANTHROPIC_BASE_URL=http://127.0.0.1:8100`, `ANTHROPIC_API_KEY=<아무값>`.

각 경우 앱의 로그 창 4칸을 열어 ① 원본 요청 / ② FabriX 로 나간 것 / ③ 돌려준 것 /
④ 와이어 원문이 모두 채워지는지 눈으로 확인합니다. 이 창이 이 앱의 핵심 기능이므로
표면이 늘어도 비면 안 됩니다.

### 문서

`README.md` 가 이 저장소의 유일한 설계 문서입니다. 단계마다 함께 갱신합니다:
엔드포인트 목록(`:1-33`), 포트(위 0-1 목록), 변환 규칙에 Anthropic·Responses 절 추가,
`count_tokens` 가 추정치라는 경고, 클라이언트별 설정 스니펫(OpenCode/Codex/Claude Code),
ADK 모드 설정법과 정찰 스크립트 사용법.

---

## 커밋·PR 단위

이 저장소의 관행(`type(scope): <한국어 요약>`, 브랜치→PR→main)을 따릅니다.
브랜치는 `claude/proxy-improvement-plan-u93uh4` (현재 main 과 동일 SHA).

1. `chore(config): 기본 포트를 8100 으로` + `feat(probe): ADK 경로와 인증을 정찰`
2. `refactor(proxy): 표면과 파이프라인을 가르는 이음매` — 동작 변경 0
3. `feat(responses): Codex 를 위한 /v1/responses`
4. `feat(anthropic): Claude Code 를 위한 /v1/messages 와 토큰 카운트`
5. `feat(adk): OpenAI 네이티브 상위 경로와 도구 호출` (정찰 결과에 따라 범위 확정)
6. `feat(adk): 도구 미지원·컨텍스트 초과 재시도`

1·2 는 지금 바로 시작할 수 있고, 5·6 은 0-2 정찰 결과를 기다립니다.
