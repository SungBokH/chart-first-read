# Chart First-Read Predictor · 차트 첫 읽기 예측기

Vega-Lite 스펙을 넣으면, 차트를 처음 본 사람이 어디부터 어떤 순서로 읽고 어떤 메시지를 얻을지 예측해 보여 주는 도구입니다.
Paste a Vega-Lite spec to predict where a first-time viewer looks, in what order, and what message they take away.

- English (default): [chart-first-read-en.html](https://sungbokh.github.io/chart-first-read/chart-first-read-en.html)
- 한국어: [chart-first-read.html](https://sungbokh.github.io/chart-first-read/chart-first-read.html)

설치 없이 브라우저에서 바로 실행됩니다(Vega / Vega-Lite / vega-embed는 jsDelivr CDN에서 불러옵니다).
Runs entirely in the browser; Vega, Vega-Lite and vega-embed load from the jsDelivr CDN.

## 필터 랙 · Filter rack

근거 논문 33편을 각각 켜고 끌 수 있는 **필터**로 만들었습니다. 논문을 끼우거나 빼면 예측이 바로 다시 계산되고, 그 논문이 이 차트에서 무엇을 바꾸는지(시작점, 주의 몫, 대표 경로, 첫 메시지)를 보여 줍니다. "맞혀 보기 게임"은 필터를 끼우기 전에 효과를 먼저 묻습니다.
Each of the 33 source papers is a switchable **filter**. Plugging a paper in or out recomputes the prediction and shows what that paper changes on the current chart. The guessing game asks you to predict the effect before a filter goes in.
