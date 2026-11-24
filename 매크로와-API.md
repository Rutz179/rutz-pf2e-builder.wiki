# 매크로와 API

월드가 준비되면 `game.rutzBuilder`로 쓸 수 있습니다.

| 호출 | 하는 일 |
|---|---|
| `game.rutzBuilder.open(actor)` | 그 캐릭터의 빌더를 엽니다. `open(null)`은 새 캐릭터. |
| `game.rutzBuilder.familiar(actor)` | 사역마 빌더를 엽니다. |
| `game.rutzBuilder.compare(actor)` | 그 캐릭터의 계획 비교를 엽니다. |
| `game.rutzBuilder.quickApply(actor)` | 주 계획을 캐릭터의 지금 레벨까지 적용합니다(레벨업 카드 버튼과 같음). |
| `game.rutzBuilder.reloadIndex()` | 컴펜디움을 다시 읽습니다(팩을 바꾼 뒤). |

예시 매크로 — 선택한 토큰, 없으면 내 캐릭터의 빌더 열기:
```js
const actor = canvas.tokens.controlled[0]?.actor ?? game.user.character;
game.rutzBuilder.open(actor ?? null);
```
