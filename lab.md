# 부록. 모델 없이 두 턴을 실행하기

같은 질문에 모델이 매번 다른 답을 내놓으면 반복문의 어느 조건을 바꿨는지 알기 어렵습니다. 여기서는 첫 응답을 도구 호출로 고정합니다. 두 번째 응답은 실제 도구 결과를 돌려받은 뒤에만 만들 수 있습니다. 외부 모델에 요청하지 않습니다.

Node.js 24.11.1과 npm이 있는 환경에서 새 폴더를 하나 열고 다음 네 패키지를 설치하세요. 설치에는 인터넷이 필요합니다. 실행할 때는 키도 인터넷도 필요 없습니다.

```sh
npm install --ignore-scripts --save-exact @earendil-works/pi-ai@1.12.0 @earendil-works/pi-agent-core@1.12.0 @earendil-works/pi-coding-agent@1.12.0 typebox@1.3.27
```

## 1. 조회 도구

아래 내용을 `quote.ts`로 저장합니다. `defineTool`로 만든 정의를 내보내 두면 같은 계산을 확장과 실험에서 공유할 수 있습니다.

```ts
import { Type } from "typebox";
import { defineTool, type ExtensionAPI } from "@earendil-works/pi-coding-agent";

export const quote = defineTool({
  name: "quote",
  label: "책값 조회",
  description: "서점 품번 한 개의 가격을 원 단위로 조회합니다.",
  parameters: Type.Object({ sku: Type.String() }),
  async execute(_id, { sku }) {
    if (sku !== "B17") throw new Error("미등록 품번");
    const won = 12000;
    return { content: [{ type: "text", text: String(won) }], details: { sku, won } };
  },
});

export default function register(pi: ExtensionAPI) {
  pi.registerTool(quote);
}
```

## 2. 두 번만 응답하는 대역

같은 폴더에 `run.mjs`를 만듭니다. `model`은 이 실험의 대역이 식별에 쓰는 최소 정보입니다. 실제 공급자에 넘길 모델 설정이 아닙니다. 대역은 중간 조각을 생략하고 완성된 응답만 보냅니다.

```js
import assert from "node:assert/strict";
import { runAgentLoop } from "@earendil-works/pi-agent-core";
import { createAssistantMessageEventStream } from "@earendil-works/pi-ai";
import { quote } from "./quote.ts";

const sku = process.argv[2] ?? "B17";
const model = { id: "book", api: "local", provider: "lab" };
let calls = 0;
function reply(_, context) {
  calls += 1;
  assert.ok(calls <= 2, "예상 밖의 추가 요청");
  const first = calls === 1;
  const last = context.messages.at(-1);
  if (!first) {
    assert.equal(last.role, "toolResult");
    assert.equal(last.toolCallId, "q1");
    assert.equal(last.isError, sku !== "B17");
  }
  const block = first
    ? { type: "toolCall", id: "q1", name: "quote", arguments: { sku } }
    : { type: "text", text: last.isError ? "확인 불가" : last.content[0].text };
  const reason = first ? "toolUse" : "stop";
  const stream = createAssistantMessageEventStream();
  const cost = { input: 0, output: 0, cacheRead: 0, cacheWrite: 0, total: 0 };
  const message = {
    role: "assistant", content: [block], stopReason: reason, timestamp: Date.now(),
    api: model.api, provider: model.provider, model: model.id,
    usage: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0, totalTokens: 0, cost },
  };
  stream.push({ type: "done", reason, message });
  stream.end(message);
  return stream;
}

const events = [];
const history = await runAgentLoop(
  [{ role: "user", content: `${sku} 한 권은 얼마인가요?`, timestamp: Date.now() }],
  { messages: [], tools: [quote] },
  { model, convertToLlm: messages => messages },
  event => { events.push(event.type); },
  undefined,
  reply,
);
const answer = history.at(-1).content[0].text;
console.log(events.join(" → "));
console.log(answer);
assert.equal(calls, 2);
assert.equal(events.filter(type => type === "tool_execution_start").length, 1);
assert.equal(answer, sku === "B17" ? "12000" : "확인 불가");
```

`runAgentLoop`에 도구를 직접 건넸기 때문에 확장 자동 탐색, CLI 화면, 세션 저장은 이 실험에 들어오지 않습니다. 대역이 `sku`를 이미 알고 있으므로 자연어에서 품번을 잘 뽑는지도 측정할 수 없습니다.

## 3. 두 경우를 비교하기

```sh
node run.mjs B17
node run.mjs B99
```

각 실행에서 `turn_start`가 두 번, `tool_execution_start`가 한 번 보입니다. 마지막 줄은 차례로 `12000`, `확인 불가`입니다. 둘 다 정상 종료해야 합니다. 도구가 던진 예외를 루프가 오류 결과로 바꿔 줬기 때문에 두 번째 실행도 끝까지 갑니다.

`ERR_MODULE_NOT_FOUND`가 보이면 두 파일과 `node_modules`가 같은 폴더에 있는지 확인하세요. 타입을 읽지 못하면 `node --version`부터 확인합니다. 가격만 바꿨을 때 마지막 단언이 실패하면 실험이 의도대로 차이를 잡은 것입니다.

[목차](README.md) · [도구를 만드는 5장](book/05.md) · [루프를 읽는 6장](book/06.md)
