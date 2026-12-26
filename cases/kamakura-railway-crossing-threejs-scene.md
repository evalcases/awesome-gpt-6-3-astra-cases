# Kamakura railway crossing and Enoden train by the sea in a Three.js scene

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/kamakura-railway-crossing-threejs-scene

A photorealistic Three.js scene of the railway crossing near Kamakura-Kokomae station at sunset: a green and cream Enoden train passes the crossing, the sea and Enoshima behind, later a large flying ship over the waves and clouds. The author says GPT-6.3 Astra responds properly to unreasonable requests, and the quoted post gives the prompt and says it took 38 minutes at max.

| | |
|---|---|
| Model | [GPT-6.3 Astra](../README.md) |
| Category | [3D worlds](https://www.evalcases.com/categories/world-3d) |
| Tags | Three.js |
| Author | [@norio](https://x.com/norio) |
| Original post | 19k views · 205 likes · 20 reposts · 125 bookmarks · 4 replies (as of 2026-12-26) |

## Prompt

```text
最新の Three.js を使用し、HDR対応のグローバルイルミネーション（間接光・バウンスライト）を用いて、ブラウザ上でリアルタイムに動作する可能な限りフォトリアリスティックで印象的な3Dシーンを完全なコードで実装してください。添付写真も参照してください。

【舞台・モチーフ】
舞台は神奈川県鎌倉市の鎌倉高校前駅近くにある踏切（鎌倉高校前1号踏切）周辺にしてください。海に向かって下る坂道の先に江ノ島電鉄（江ノ電）の単線線路と踏切があり、そのすぐ奥を国道134号線が走り、さらに向こう側には七里ヶ浜の海岸と相模湾、遠くに江の島を望む象徴的なロケーションを再現してください。
黄色と黒の遮断機、赤く点滅する踏切警報機と方向指示器、バラスト（砕石）の敷かれた線路と架線柱・架線、坂道沿いのコンクリート擁壁やガードレール、カーブミラー、道路標識、電柱と電線、路面の「止まれ」や横断歩道の白線、そして踏切を通過するレトロな緑とクリーム色の江ノ電車両など、現地特有のディテールを徹底的に作り込んでください。
空間は均一にせず、海沿いならではの潮風による金属部の錆や塩害の白化、アスファルトの摩耗やひび割れ、白線の塗装剥がれ、コンクリートの雨だれや苔など、日常的な使用感と経年変化をリアルに表現してください。乾いたアスファルトや砕石・コンクリートといったマットな素材と、西日を強く反射する相模湾の波打つ水面、江ノ電の塗装ボディやガラス窓、金属レールやガードレールといった光沢のある素材のラフネス差によるコントラストを強調し、実写的な説得力を持たせてください。

【ライティングと大気表現】
外は晴れたゴールデンアワー（夕暮れ時）とし、相模湾と江の島方面から低い角度で差し込む強い西日（逆光〜半逆光）によって、海面の眩いスペキュラー反射（きらめき）と、踏切や電柱・江ノ電のシルエット、路面に長く伸びる影による劇的な明暗のコントラストを作り出してください。海沿い特有のわずかな潮霧（ボリューメトリックな空気感・大気散乱）と、赤く光る踏切警報機や江ノ電のヘッドライト・室内灯との色温度の対比も取り入れてください。

【カメラと体験設計】
リアルな一人称視点の歩行体験としてプレイできるようにしてください。ボディカメラを装着して坂道の上から踏切周辺・海沿いを歩き回っているような感覚を目指し、適切なアイレベル（目線の高さ）、歩行時の微細な揺れ（ヘッドボブ）、広角レンズ特有のパース感、露出の自動調整（Auto Exposure）、わずかなレンズ歪みやフィルムグレインなど、生々しく（グリッティで）実写映像に近いカメラワークとポストプロセスを実装してください。

【開発ワークフローと品質基準】
- 必要な参考画像を積極的に取得し、視覚理解ツールを活用してください。
- コードを書くだけで終わらせず、実際にブラウザ上でシーンを起動・歩行し、複数の視点（坂道の上からの定番アングル、踏切の至近距離、海側など）からスクリーンショットを撮影して視覚的に評価してください。スケール感の破綻、ライティングの白飛び・黒つぶれ、オブジェクトの浮き、CG特有の不自然さを検知し、リファレンスに近づくまで反復的に改善（ルックデブ）を行ってください。
- サブエージェントは好きなだけ活用し、「レンダリング基盤・HDR/GI・海面と大気シェーダー」「坂道・線路・国道134号線・海岸線の空間構造」「踏切設備・江ノ電車両・架線・ガードレール・標識などの細部プロップ」「潮風で風化した金属・摩耗したアスファルト・バラストのオリジナルテクスチャ生成」などを適切に分業・並列化して、圧倒的な情報密度を実現してください。
```

## Output

[![Kamakura railway crossing and Enoden train by the sea in a Three.js scene — watch on EvalCases](https://files.evalcases.com/cases/kamakura-railway-crossing-threejs-scene/x-poster-f16fdc0d4bdd.jpg)](https://www.evalcases.com/cases/kamakura-railway-crossing-threejs-scene)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/kamakura-railway-crossing-threejs-scene)

**Note:** Kamakura railway crossing and Enoden train by the sea in a Three.js scene. Via @norio on X.

---
[Original post](https://x.com/norio/status/2132530014067609654) by @norio · added to EvalCases on 2026-12-15 · [View on evalcases.com](https://www.evalcases.com/cases/kamakura-railway-crossing-threejs-scene)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gpt-6-3-astra-cases/issues/new)._
