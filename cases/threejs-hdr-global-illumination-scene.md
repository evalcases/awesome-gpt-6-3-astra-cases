# Walkable Rain-Washed Japanese Alley in Three.js

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/threejs-hdr-global-illumination-scene

GPT-6.3 Astra (max) built a photorealistic, walkable first-person Three.js scene of a narrow Japanese residential alley after rain, with HDR global illumination and reflections on wet asphalt, in about 33 minutes.

| | |
|---|---|
| Model | [GPT-6.3 Astra](../README.md) |
| Category | [3D worlds](https://www.evalcases.com/categories/world-3d) |
| Tags | Three.js |
| Author | [@norio](https://x.com/norio) |
| Original post | 229k views · 2.9k likes · 279 reposts · 2.9k bookmarks · 45 replies (as of 2026-12-16) |

## Prompt

```text
Three.js を使用し、HDR対応のグローバルイルミネーション（間接光・バウンスライト）を用いて、ブラウザ上でリアルタイムに動作する可能な限りフォトリアリスティックで印象的な3Dシーンを完全なコードで実装してください。

【舞台・モチーフ】
舞台は雨上がりの日本の住宅街の細い路地（生活道路）にしてください。両側には瓦屋根やモルタル壁・板張りの古い2階建て日本家屋が密集して並び、ブロック塀や木製の塀、門柱と番地プレート、玄関先の植木鉢や植え込み、エアコンの室外機、雨樋、側溝（U字溝）など、日常の生活感が漂うディテールを徹底的に作り込んでください。
頭上にはコンクリートの電柱と複雑に交差する電線・引き込み線を張り巡らせ、家々の間からは大きな庭木（松や広葉樹）が路地へ張り出すように配置してください。緩やかにカーブする路地の奥には、ヘッドライトを点灯させた車が1台見える構成にしてください。
空間は均一にせず、アスファルトのひび割れや摩耗、外壁の雨だれ・汚れ、塀の苔や風化といったリアルな使用感を表現してください。特に、雨上がりの濡れたアスファルト路面と随所にできた水たまりによる強い鏡面反射と、乾きかけた舗装面・モルタル・木材などのマットな質感とのラフネス差によるコントラストを強調し、実写的な説得力を持たせてください。

【ライティングと大気表現】
時間帯は雨上がりの夕暮れ時（ゴールデンアワーからブルーアワーへ移り変わるマジックアワー）としてください。空には夕日に照らされてオレンジ・ピンク・紫から深い青へとグラデーションする立体的な積雲（入道雲）を配置し、大きな庭木や電線・屋根のシルエットを際立たせてください。
冷たく澄んだ夕暮れの空の環境光（アンビエント・スカイライト）と、路地沿いのレトロな街灯、民家の窓や玄関から漏れる暖色の室内光、奥の車のヘッドライトといった人工照明との鮮やかな色温度コントラストを作り出してください。それらの空の色と街灯・窓の明かりが、濡れた路面と水たまりに長く伸びて映り込む美しいリフレクションとバウンスライトを表現してください。

【カメラと体験設計】
リアルな一人称視点の歩行体験としてプレイできるようにしてください。ボディカメラを装着して雨上がりの路地を歩き回っているような感覚を目指し、適切なアイレベル（目線の高さ）、歩行時の微細な揺れ（ヘッドボブ）、広角レンズ特有のパース感、露出の自動調整（Auto Exposure）、わずかなレンズ歪みやフィルムグレインなど、生々しく（グリッティで）実写映像に近いカメラワークとポストプロセスを実装してください。

【開発ワークフローと品質基準】
- 必要な参考画像を積極的に取得し、視覚理解ツールを活用してください。
- コードを書くだけで終わらせず、実際にブラウザ上でシーンを起動・歩行し、複数の視点からスクリーンショットを撮影して視覚的に評価してください。スケール感の破綻、ライティングの白飛び・黒つぶれ、オブジェクトの浮き、CG特有の不自然さを検知し、リファレンスに近づくまで反復的に改善（ルックデブ）を行ってください。
- サブエージェントは好きなだけ活用し、「レンダリング基盤・HDR/GI・空と雲のシェーダー」「住宅街の建築シェル・路面と側溝」「電柱・電線・街灯・室外機・植木鉢・車両などの細部プロップ」「濡れたアスファルトや風化した壁のオリジナルテクスチャ・ラフネスマップ生成」などを適切に分業・並列化して、圧倒的な情報密度を実現してください。
```

## Output

[![Walkable Rain-Washed Japanese Alley in Three.js — watch on EvalCases](https://files.evalcases.com/cases/threejs-hdr-global-illumination-scene/x-poster-0a7fb1c77081.jpg)](https://www.evalcases.com/cases/threejs-hdr-global-illumination-scene)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/threejs-hdr-global-illumination-scene)

**Note:** Via @norio on X. GPT-6.3 Astra (max); the airplane and crow were added afterwards.

---
[Original post](https://x.com/norio/status/2132064425373016086) by @norio · added to EvalCases on 2026-12-13 · [View on evalcases.com](https://www.evalcases.com/cases/threejs-hdr-global-illumination-scene)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gpt-6-3-astra-cases/issues/new)._
