
# Living Worlds
## シリーズ構想・第1作 Safari 企画原案

**Version:** 0.1  
**Status:** Concept Draft  
**Genre:** Zero-Player Simulation / Ambient Entertainment / Virtual Nature  
**Initial Platform:** Windows PC (Steam想定)  
**Future Platforms:** macOS / PlayStation / その他  
**Development:** AI-Assisted Development (Codex / Blender / Unreal Engine)

---

# 1. Executive Summary

## 1.1 プロジェクト概要

Living Worldsは、プレイヤーの操作を必要とせず、自律的に変化し続ける高品質な仮想世界を鑑賞するためのソフトウェアシリーズである。

基本コンセプトは、次のとおり。

> **A World That Never Stops.**
>
> オフラインで垂れ流せる、終わりのない仮想現実。

従来のゲームとは異なり、プレイヤーが何かを達成することを目的としない。

世界は独立した法則に基づいて動き続け、カメラはその世界の魅力を自動的に発見し、鑑賞者へ届ける。

利用者は基本的に何も操作する必要がない。

ゲームを起動すると直ちに仮想世界の観賞が始まり、入力操作があった場合のみ設定画面が表示される。

## 1.2 製品の特徴

- Zero-Playerを標準とする完全自動体験
- 実写に近い高品質な3Dグラフィックス
- 自律的に行動する動物・人・生物
- プロシージャル生成による多様な環境
- 時間、天候、季節などによる自然な変化
- AI Directorによる自動撮影・演出
- 完全オフラインでの長時間稼働
- 操作を最小限に抑えたシンプルなUI
- ペット、リラックス、作業用背景、店舗など幅広い用途
- シリーズ共通エンジンによる継続的な作品展開

## 1.3 提供したい価値

Living Worldsが提供するのは、単なる映像コンテンツではない。

**利用者が見ていなくても、その世界が生き続けているという体験**である。

例えばSafariでは、動物たちは休み、食事をし、群れで移動する。

朝になれば鳥が活動し、日中は水場に動物が集まり、夕暮れには草原が赤く染まる。

カメラはその世界を自由に旅し、魅力的な瞬間を自動的に映し出す。

同じ作品を何度起動しても、まったく同じ映像の繰り返しにはならない。

---

# 2. Product Vision

## 2.1 製品カテゴリー

Living Worldsは、次の製品カテゴリーの中間に位置する。

- ゲーム
- スクリーンセーバー
- 環境映像
- 自然ドキュメンタリー
- 仮想世界シミュレーター
- デジタルインテリア

これらの特徴を組み合わせながら、独自の「Zero-Player Ambient World」というカテゴリーを形成する。

## 2.2 基本思想

### World First

世界は鑑賞者の操作と無関係に存在する。

すべての出来事をカメラやプレイヤー中心に発生させるのではなく、世界側のシミュレーションを優先する。

### Zero Interaction

操作は原則不要。

起動した瞬間から鑑賞が始まり、入力された場合だけConfigurationを表示する。

### Endless Discovery

世界、被写体、時間帯、構図、出来事の組み合わせによって、長時間鑑賞しても単調にならない体験を提供する。

### Offline First

ランタイムにインターネット接続を要求しない。

世界生成、行動制御、撮影、音響はすべてローカル環境で実行する。

### Visual Excellence

リアルタイム描画でありながら、自然ドキュメンタリーのような高品質な映像を目指す。

ただし、品質とパフォーマンスのバランスを重視する。

### Calm by Design

意図しない大音量、過度なカメラ移動、刺激的な演出を避ける。

鑑賞者が長時間つけっぱなしにできる体験を基本とする。

---

# 3. シリーズ構想

## 3.1 Living Worldsシリーズ

Living Worldsは共通エンジンを使用する、複数の独立作品として展開する。

| Volume | Title | 主なテーマ |
|---|---|---|
| 01 | Living Worlds: Safari | アフリカの自然、野生動物 |
| 02 | Living Worlds: Deep Sea | 海洋生物、海底、深海 |
| 03 | Living Worlds: Cities | 架空都市の日常と文化 |
| Future | Living Worlds: Forest | 森林生態系 |
| Future | Living Worlds: Arctic | 極地、雪原、氷河 |
| Future | Living Worlds: Space | 宇宙、天体、未知の風景 |

名称やリリース順は暫定とする。

## 3.2 Safari

第1作。

サバンナ、森林、水場、岩山などを舞台に、動物の生態と自然環境を鑑賞する。

シリーズ共通技術の最初の実装作品として位置づける。

## 3.3 Deep Sea

Safariで確立したEntity SimulationとAI Directorを、水中環境へ応用する。

想定環境：

- サンゴ礁
- 熱帯の浅瀬
- 外洋
- 深海
- 海底地形

魚群、海洋哺乳類、発光生物などの動きを中心とする。

## 3.4 Cities

架空の都市を自動生成するシリーズ。

都市の文化圏ごとに独立作品、またはWorld Packを用意する。

想定例：

- Southeast Asian Cities
- European Cities
- African Cities
- その他の文化圏

都市の建築様式、交通、植生、気候、人々の活動などを組み合わせる。

特定の実在都市を忠実に再現するのではなく、それぞれの文化圏から着想を得た架空都市とする。

文化的な特徴は調査に基づいて設計し、単純化されたステレオタイプにならないよう配慮する。

## 3.5 共通エンジンの原則

シリーズ間で以下を共通化する。

- World Generation
- Entity Simulation
- Atmosphere Simulation
- AI Director
- Camera System
- Audio Engine
- Configuration
- Asset Factory
- Runtime Management
- Performance Management

各作品では、それぞれの世界固有のルール、アセット、環境、演出をWorld Packとして実装する。

---

# 4. Target Users & Use Cases

## 4.1 想定ユーザー

### Ambient Entertainment

テレビやモニターで美しい映像を長時間鑑賞したい利用者。

### Relaxation

就寝前、休憩、読書、瞑想などの背景として使用する利用者。

### Desktop Background

作業中のサブモニターや背景表示として使用する利用者。

### Pet Owners

留守番しているペットのために、映像と環境音を長時間流したい飼い主。

### Commercial Spaces

カフェ、ラウンジ、オフィス、待合室などで環境映像として利用する事業者。

商用上映・施設利用に関するライセンス条件は、個人向けライセンスとは別途検討する。

## 4.2 ペット用途の位置づけ

ペット向けは重要なユースケースの一つだが、製品全体をペット専用にはしない。

犬が画面を楽しめるか、リラックスできるかには個体差がある。

そのため、特定の効果を保証するのではなく、穏やかな映像・音響の設定を用意する。

将来的には、動物の反応を観察するユーザーテストを実施する。

---

# 5. Safari — World Design

## 5.1 舞台

Safariは、アフリカの自然生態系をモチーフにした架空の自然保護区を舞台とする。

現実の自然環境に基づいた説得力を持たせながら、映像としての美しさと多様性を追求する。

最初から大規模な連続オープンワールドを実装する必要はない。

複数の観賞エリアを構成し、Directorによって自然に移動・切り替える。

## 5.2 World Regions

### Grasslands

広大な草原。

主な構成要素：

- 草原
- アカシアなどの樹木
- 遠景の丘陵
- 季節による植生変化
- 草食動物の群れ
- 鳥類

代表的な映像：

- 朝日を浴びる草原
- シマウマの群れの移動
- キリンの採食
- 風に揺れる草木

### Watering Hole

水場とその周囲。

主な構成要素：

- 池
- 泥地
- 浅瀬
- 水辺の植生
- 動物の足跡
- 水面の反射

代表的な映像：

- 水を飲むゾウ
- 水場に集まる草食動物
- 水辺を飛び立つ鳥
- 雨上がりの水面

### River & Woodland

川沿いの森林と緑地。

主な構成要素：

- 河川
- 林
- 木陰
- 茂み
- 湿地
- 川沿いの動物

代表的な映像：

- 木陰で休む動物
- 鳥の活動
- 川の流れ
- 木漏れ日

### Rocky Highlands

岩山と高地。

主な構成要素：

- 岩場
- 丘陵
- 崖
- 谷
- 遠景の山並み
- 猛禽類

代表的な映像：

- 遠くを見渡す空撮
- 岩場の動物
- 崖の上から見る草原
- 夕焼けのパノラマ

## 5.3 Region Transitions

Region間の移動方法には以下を用いる。

- 自然なカメラ移動
- 空撮による移動
- ゆっくりしたクロスフェード
- 天候や時間帯の変化を利用した切り替え
- 景観に共通性を持たせたマッチカット

世界の地理的な連続性を厳密に維持するかは、後続の技術検証で判断する。

初期段階では映像品質と安定性を優先する。

---

# 6. Safari — Wildlife Simulation

## 6.1 基本方針

野生動物は単なる背景オブジェクトではなく、自律したEntityとして扱う。

各Entityは独立した状態、行動目標、周辺環境への認識を持つ。

ただし、すべての動物に高度なシミュレーションを行う必要はない。

画面内で重要な個体には高精度な処理を使用し、遠景の個体には簡略化された処理を適用する。

## 6.2 想定する動物

初期候補：

- シマウマ
- キリン
- ゾウ
- インパラ等の草食動物
- 鳥類

将来候補：

- ライオン
- チーター
- バッファロー
- カバ
- サイ
- その他の野生動物

動物の追加順序は、アセット制作難度、自然なアニメーションの実現性、映像上の魅力によって決定する。

## 6.3 Entity Attributes

各動物は以下の属性を持つ。

- Species
- Individual ID
- Position
- Orientation
- Age / Size Variant
- Current State
- Hunger
- Thirst
- Fatigue
- Alertness
- Social Group
- Target Location
- Movement Speed
- Behavior Seed

初期版ではすべてを厳密に実装せず、必要な属性から段階的に追加する。

## 6.4 行動モデル

基本行動：

1. Idle
2. Grazing / Feeding
3. Drinking
4. Walking
5. Running
6. Resting
7. Social Interaction
8. Environmental Reaction

状態遷移は以下の要因で決定する。

- 現在の欲求
- 時間帯
- 天候
- 周囲の環境
- 群れの状態
- ランダム要素
- 種固有の行動規則

行動選択にはStateTreeなどの状態管理機構、Utility AI、ルールベース評価を組み合わせる。

## 6.5 Herd Simulation

群れを形成する動物では以下を再現する。

- 群れの移動
- 個体間距離の維持
- 緩やかな隊列
- 移動方向の共有
- 部分的な分散
- 周囲の刺激に対する反応

最初は簡略化されたBoids系の仕組みを検討する。

ただし、すべての動物が同じ動きをすると人工的に見えるため、個体ごとに行動遅延や移動速度などの差を持たせる。

## 6.6 生態系の整合性

動物が存在する地域、時間帯、植生、行動について、自然界の基本的な整合性を維持する。

単にランダムに動物を配置するだけにはしない。

例えば、動物が水を飲む場合は、水場へ移動してから飲水行動を行う。

ただし、製品の目的は科学的に完全な生態系シミュレーターではない。

映像上の自然さと計算負荷のバランスを重視する。

## 6.7 捕食行動

捕食・狩猟などの刺激的な行動は、初期版では優先しない。

将来導入する場合も、Calm Experience設定によって表示を制御する。

激しい衝突や流血表現を製品の中心にはしない。

---

# 7. World Generation

## 7.1 目的

World Generatorは、長時間鑑賞しても風景が単調にならないよう、地形や植生などを生成・配置する。

完全なランダム配置は避ける。

現実の自然環境に基づいた制約を持つ、プロシージャル生成を採用する。

## 7.2 生成対象

- Terrain
- Vegetation
- Rocks
- Water Features
- Ground Materials
- Environmental Details
- Animal Spawn Points
- Camera Points
- Paths
- Distant Landscape

## 7.3 Seed System

世界の構成にはSeedを使用する。

Seedを変更することで、異なる環境構成を再現できるようにする。

同じSeedから同じ構成を生成する、Deterministic Generationを原則とする。

ただし、動物の行動やDirectorの選択には別のSeedを使用できる。

これにより、同じ地域でも異なる鑑賞体験を生成する。

## 7.4 Endless Worldの考え方

「二度と同じ風景に出会えない」という表現は、製品の体験上の目標とする。

すべてのフレームが数学的に一意であることを保証するものではない。

世界の多様性は、以下の組み合わせで実現する。

- 地形
- 植生
- 動物の個体差
- 動物の行動
- 群れの配置
- 時間帯
- 天候
- カメラ位置
- カメラ方向
- 撮影距離
- 撮影履歴

同じ地域が再登場しても、被写体や状況、構図が変化するようにする。

## 7.5 Runtime Generation

すべての地形を常時保持するのではなく、必要なRegionやTileを読み込み、不要になったものを解放する。

実行時に一部の環境要素を生成・再配置する。

重要な条件：

- フレーム落ちを起こさない
- カメラから見える位置で不自然に生成しない
- メモリ使用量を制御する
- シーン転換時に生成処理を行える
- 生成失敗時には既存エリアへ安全に戻れる

## 7.6 生成品質

ランダム性の高さだけを評価しない。

以下を品質基準とする。

- 自然な景観
- 明確な地域性
- 生物の生息条件との整合性
- 見栄えのよい構図を作れること
- 長時間の安定性
- 繰り返し感の少なさ

---

# 8. AI Director

## 8.1 概要

AI Directorは、Living Worldsシリーズの中核機能である。

従来のゲームではプレイヤーが世界を探索する。

Living Worldsでは、Directorが自動的に世界を探索し、鑑賞者へ最適な映像を届ける。

Directorは、世界の状態を観測し、撮影候補を評価し、次のシーンやカメラを決定する。

初期版ではオンラインLLMや生成AIに依存せず、ルールベースのアルゴリズムを使用する。

## 8.2 Director Pipeline

処理の流れ：

1. Observe World
2. Generate Camera Candidates
3. Evaluate Candidates
4. Select Next Shot
5. Plan Transition
6. Execute Camera Movement
7. Record Shot History
8. Repeat

## 8.3 Observation

DirectorはWorld Simulationから以下を受け取る。

- 動物の位置
- 動物の行動状態
- 群れの状態
- 注目イベント
- 天候
- 時間帯
- 光源方向
- Camera Points
- Region Information

## 8.4 Candidate Generation

撮影候補は次のような単位で生成する。

- 被写体
- 撮影位置
- 撮影方向
- 画角
- カメラ移動方法
- 推奨撮影時間
- Region
- 撮影スタイル

候補例：

- 草原を歩くキリンの全身
- 遠方を移動する群れ
- 水を飲むゾウ
- 木陰で休む動物
- 朝日の差す草原の広角映像
- 上空から見た川の流れ

## 8.5 Scoring

候補シーンは複数の評価軸で採点する。

### Visual Quality

- 美しい構図
- 被写体の視認性
- 光の状態
- 遮蔽物の少なさ
- 奥行き感

### Interest

- 注目できる行動
- 群れの移動
- 自然なイベント
- 動物同士の交流

### Novelty

- 最近撮影していない動物
- 最近撮影していないRegion
- 新しい構図
- 新しい撮影距離

### Continuity

- 前のシーンとの自然なつながり
- 時間帯の整合性
- 世界観の一貫性

### Calmness

- 急激な移動の少なさ
- 刺激の強いイベントの回避
- 適切なカメラ速度

### Diversity

- 動物中心と風景中心のバランス
- 近景と遠景
- 地上撮影と空撮
- Regionの偏り

## 8.6 Score Example

暫定的な評価式：

Score =
  VisualQuality × W1
  + Interest × W2
  + Novelty × W3
  + Continuity × W4
  + Calmness × W5
  + Diversity × W6
  - RepetitionPenalty

重みはViewing Styleごとに変更する。

この式は概念設計であり、実装時には正規化、制約チェック、撮影可能性の判定などを追加する。

## 8.7 Shot History

Directorは最近の撮影履歴を保持する。

記録する情報：

- Region
- Species
- Subject ID
- Shot Type
- Camera Position
- Camera Angle
- Duration
- Timestamp
- Scene Fingerprint

同じ構図や動物が短時間で繰り返し登場しないよう、履歴に基づいて評価を調整する。

履歴の保存期間やサイズには上限を設ける。

## 8.8 Camera Transitions

場面切り替えは、できるだけ自然に行う。

使用候補：

- Slow Pan
- Slow Dolly
- Tracking Shot
- Orbit
- Aerial Shot
- Crossfade
- Static Shot

急激なカットや不自然なカメラ移動は避ける。

## 8.9 Directorの独立性

Directorは、特定の動物やRegionに直接依存しない。

共通の撮影対象インターフェースを使用する。

Safariでは野生動物、Deep Seaでは魚やクジラ、Citiesでは人々や交通機関などを対象とする。

この共通化がシリーズ展開の重要な技術要件となる。

---

# 9. Viewing Styles

## 9.1 Ambient

標準モード。

長時間の背景再生とリラックスを目的とする。

特徴：

- 長めのショット
- 静かな自然音
- 緩やかなカメラ移動
- 風景中心
- 控えめなシーン転換
- 過度に刺激的なイベントを避ける

想定用途：

- 作業用背景
- リラックス
- ペットの留守番
- 店舗映像

## 9.2 Documentary

自然ドキュメンタリーのような鑑賞体験。

特徴：

- 動物の行動を重視
- 興味深い場面への切り替え
- 被写体の追跡
- 適度なカメラワーク
- 動物の生活を観察

## 9.3 Journey

世界を旅するような鑑賞体験。

特徴：

- Region間の移動
- 空撮
- ダイナミックな風景
- 遠景と近景の切り替え
- 新しい地域の探索

## 9.4 モードの共通性

モードは同じWorld Simulationを使用する。

変更されるのは主にDirectorの評価重み、撮影方針、カメラ設定である。

モードを切り替えるために世界全体を再生成する必要はない。

---

# 10. Atmosphere & Audio

## 10.1 Atmosphere Simulation

世界の雰囲気を形成する要素：

- Time of Day
- Weather
- Wind
- Clouds
- Fog
- Sunlight
- Moonlight
- Vegetation Movement
- Water Surface

## 10.2 時間帯

対応候補：

- Dawn
- Morning
- Noon
- Afternoon
- Sunset
- Night

時間の進行速度はConfigで制御できる。

初期設定では、実時間とは独立したDynamic Cycleを使用する。

## 10.3 天候

想定する天候：

- Clear
- Partly Cloudy
- Cloudy
- Light Rain
- Heavy Rain
- Mist

天候の変化は段階的に行う。

急激な光量変化や大音量の雷は、Calm Experience設定中には抑制する。

## 10.4 Audio Engine

音響はLiving Worldsの重要な構成要素である。

音源を次のレイヤーに分ける。

### Ambient Sounds

- 風
- 草木
- 水
- 雨
- 昆虫
- 遠方の環境音

### Wildlife Sounds

- 鳥の鳴き声
- 動物の声
- 足音
- 水しぶき
- 採食音

### Music

任意で有効にできる環境音楽。

デフォルトでは自然音を中心とする。

## 10.5 Spatial Audio

音源の位置とカメラの距離を考慮する。

例えば、遠くの鳥の声は小さく、近くの川の音は大きくする。

ただし、音量が突然変化しないよう平滑化する。

## 10.6 Long-Term Audio

長時間再生では、音声も単純なループに感じられないことが重要となる。

環境音の組み合わせ、再生位置、発生タイミングなどに変化を持たせる。

音声アセットの繰り返しによる違和感を減らす。

---

# 11. User Experience & Configuration

## 11.1 Zero-Player UX

原則：

**起動したら、何も操作せず世界が始まる。**

一般的なゲームのようなタイトル画面、ステージ選択、開始ボタンなどは基本的に用意しない。

初回起動時に必要な設定がある場合も、できる限り初期値で動作できるようにする。

## 11.2 入力動作

ユーザー入力があった場合、Configurationを表示する。

想定：

- ゲームパッドのボタン入力
- キーボード入力
- マウスクリック

ただし、マウス移動やデバイス接続イベントで誤ってConfigが表示されないようにする。

入力直後の連続操作が誤作動しないよう、デバウンスや入力状態の管理を行う。

## 11.3 Config表示中

- 世界の描画は継続する
- 必要に応じて背景を暗くする
- Configはオーバーレイとして表示する
- 設定変更は可能な範囲で即時反映する
- Configを閉じれば自動鑑賞へ戻る

設定画面を閉じてもシミュレーションを最初からやり直さない。

## 11.4 Configuration Items

### Viewing Style

- Ambient
- Documentary
- Journey

### Region

- Auto Explore
- Grasslands
- Watering Hole
- River & Woodland
- Rocky Highlands

### Wildlife Activity

動物の出現頻度・活動量を調整する。

### Time of Day

- Dynamic Cycle
- Real Time
- Daylight Only

### Weather

- Dynamic
- Clear
- Cloudy
- Rainy

### Audio

- Nature Only
- Nature + Music
- Muted

### Calm Experience

刺激を抑える設定。

### Graphics Quality

- Low
- Medium
- High
- Ultra
- Auto

### Frame Rate

- 30 FPS
- 60 FPS
- Auto

### Display

- Fullscreen
- Borderless Window
- Windowed

## 11.5 デフォルト設定

初回起動時は次の設定を推奨する。

- Viewing Style: Ambient
- Region: Auto Explore
- Time: Dynamic Cycle
- Weather: Dynamic
- Audio: Nature Only
- Calm Experience: ON
- Graphics Quality: Auto
- Frame Rate: 30 FPS

これにより、何も設定しなくても長時間観賞に適した状態で動作する。

## 11.6 Config Persistence

設定はローカルファイルに保存する。

次回起動時には前回の設定を復元する。

クラウドアカウントやオンライン認証には依存しない。

---

# 12. Asset Factory — Codex × Blender

## 12.1 基本方針

Living Worldsのアセット制作は、AI-Assisted Procedural Asset Generationを第一方針とする。

原則として、CodexとBlenderを組み合わせて独自アセットを生成する。

外部アセットの購入は例外的な補助手段とする。

この制作基盤を**Asset Factory**と呼ぶ。

## 12.2 採用理由

シリーズ展開を想定すると、すべての3Dアセットを手動制作する方式は、時間と費用の両面で負担が大きい。

一方、制作処理そのものをコード化できれば、アセットの生成、変更、バリエーション作成、最適化、再利用が容易になる。

特に、地形、岩石、植物、建築物などの手続き的に生成しやすいアセットに適している。

## 12.3 Codexの役割

Codexは直接3Dモデルを出力する専用生成モデルではない。

主に以下を担当する。

- Blender Pythonスクリプトの生成
- モデリング処理の自動化
- Geometry Nodesの構築支援
- Material / Shader設定
- リギング支援
- アニメーション生成支援
- LOD作成
- アセットの検査
- ファイル変換
- Unreal Engineへのインポート処理
- アセット制作コードの改善
- 生成結果のテスト

CodexがBlenderを実行できる環境を整え、コードから3Dアセットを構築する。

## 12.4 Blenderの役割

BlenderをAsset Factoryの中心に配置する。

使用する主な機能：

- Python API (`bpy`)
- Geometry Nodes
- Mesh Generation
- Procedural Materials
- Rigging
- Animation
- Rendering
- Export

可能な限りGUI操作を減らし、CLIやスクリプトによるバッチ処理を基本とする。

## 12.5 Asset Generation Pipeline

基本的な制作パイプライン：

1. Asset Specification
2. Script Generation
3. Blender Execution
4. Geometry Generation
5. Material Generation
6. Rigging / Animation
7. Validation
8. Preview Rendering
9. Quality Review
10. Export
11. Unreal Import
12. Runtime Verification

すべての工程を一度に完全自動化する必要はない。

初期段階では、人間のレビューを含む半自動パイプラインから始める。

## 12.6 Asset Specification

アセットの仕様は、JSONやYAMLなどの構造化データで管理する。

例：

    asset:
      name: acacia_tree
      type: vegetation
      biome: savanna
      variants: 20
      height_range: [5.0, 12.0]
      material: procedural
      lod: true
      collision: simple
      export: gltf

この仕様をもとにCodexが生成スクリプトを作成し、Blenderでアセットを生成する。

## 12.7 Environment Assets

自動生成の優先度が高いもの：

- 岩
- 小石
- 地形
- 草
- 低木
- 樹木
- 倒木
- 土壌
- 水場
- 遠景地形

これらは、比較的プロシージャル生成との相性がよい。

## 12.8 Animal Assets

最も技術的に難しい領域。

動物には以下が必要となる。

- 自然な体型
- 正確な骨格
- 高品質な表面素材
- 種ごとの特徴
- リギング
- 自然な歩行
- 採食や休息などの行動アニメーション
- LOD
- シーン内での自然な動作

Codex＋Blenderで可能な部分は積極的に自動化する。

ただし、写実的な動物をゼロから完全自動生成することについては、事前検証が必要である。

## 12.9 Animal Asset Strategy

以下の順番で進める。

### Strategy A — Fully Procedural

Codex＋Blenderによる完全自動生成。

動物の基本形状、マテリアル、リグ、アニメーションをコードから生成する。

品質が十分であれば採用する。

### Strategy B — AI-Assisted 3D Generation

専用3D生成AIなどでベースモデルを作り、Blenderで自動修正・最適化する。

生成したモデルの品質、ライセンス、商用利用条件を確認する。

### Strategy C — Hybrid

商用利用可能な高品質なベースメッシュやリグを利用し、バリエーションや動作をCodex＋Blenderで生成する。

### Strategy D — Purchased Assets

上記の方式では品質要件を満たせない場合のみ、外部アセットを購入する。

購入アセットについても、可能な限り独自の制作パイプラインに組み込む。

## 12.10 Animation Factory

動物のアニメーションもAsset Factoryで管理する。

基本アニメーション：

- Idle
- Walk
- Run
- Turn
- Feed
- Drink
- Rest
- Look Around

既存モーションの再利用、パラメータ調整、モーションブレンド、IKなどを活用する。

自然な接地、歩行速度と移動量の整合性、足滑りの抑制を重要な品質項目とする。

## 12.11 Variation Generation

同じ動物や植物が大量に複製されたように見えないよう、個体差を生成する。

変更例：

- 大きさ
- 体格
- 色調
- 模様
- 姿勢
- 行動速度
- アニメーション開始タイミング

種固有の特徴を維持するため、変化させる範囲には制約を設ける。

## 12.12 Asset Validation

生成したアセットを自動検査する。

検査項目：

- Geometry Integrity
- Polygon Count
- UV
- Material Assignment
- Texture Resolution
- Rig Integrity
- Animation Integrity
- Export Compatibility
- Naming Convention
- Bounding Box
- LOD Availability

可能なものはスクリプトで検証する。

## 12.13 Asset Quality Review

自動生成されたアセットは、プレビューレンダリングによる品質検査を行う。

最終的には人間が映像上の自然さを確認する。

AIによる画像評価や異常検出も導入候補とする。

ただし、機械的なスコアのみで高品質を保証しない。

## 12.14 Series Reuse

Asset FactoryはSafari専用にしない。

Deep Seaでは魚やサンゴ、Citiesでは建物、街路、家具、交通機関などへ応用する。

シリーズごとにAsset Generatorの追加モジュールを作成する。

## 12.15 ライセンス

自作アセット、生成AIアセット、購入アセットを区別して管理する。

各アセットには以下を記録する。

- 制作元
- 使用ツール
- ライセンス
- 商用利用可否
- 再配布条件
- 生成日時
- バージョン
- 元データ
- 生成スクリプト

この管理を自動化し、将来の商用リリースで権利上の問題を発生させない。

---

# 13. Technical Architecture

## 13.1 Engine Selection

第一候補はUnreal Engine 5とする。

採用理由：

- 高品質なリアルタイム3D描画
- 自然環境の表現
- PCG
- 物理シミュレーション
- Animation System
- StateTree
- MassEntity
- Camera System
- C++による拡張性

ただし、Unreal Engineの採用は最初のTechnical Spikeで検証する。

高画質と引き換えに必要なGPU性能、開発負荷、配布サイズが大きくなる可能性がある。

## 13.2 Architecture Overview

    Living Worlds Application
    |
    +-- Living Worlds Core
    |   |
    |   +-- World Manager
    |   +-- World Generator
    |   +-- Entity Simulation
    |   +-- Atmosphere System
    |   +-- AI Director
    |   +-- Camera System
    |   +-- Audio Engine
    |   +-- Configuration Manager
    |   +-- Runtime Manager
    |   +-- Performance Manager
    |
    +-- World Pack
    |   |
    |   +-- Safari
    |   +-- Deep Sea
    |   +-- Cities
    |
    +-- Asset Factory
        |
        +-- Specifications
        +-- Codex Automation
        +-- Blender Generators
        +-- Validation
        +-- Export Pipeline

## 13.3 World Manager

担当：

- Region管理
- World State管理
- Regionのロード・アンロード
- Seed管理
- World Packの切り替え
- Simulation Tickの制御

## 13.4 Entity Simulation

担当：

- Entity Lifecycle
- State Management
- Behavior Selection
- Movement
- Group Behavior
- Environmental Interaction

大量のEntityについてはLODに相当するシミュレーション精度の切り替えを検討する。

## 13.5 AI Director

World Stateを読み取り、撮影を制御する。

Simulation本体とは疎結合にする。

Directorから動物の行動を直接強制する設計は、原則として避ける。

ただし、撮影品質を確保するために必要な軽微な演出制御については、将来検討する。

## 13.6 Camera System

担当：

- Camera Positioning
- Framing
- Focus
- Movement
- Transition
- Camera Collision
- Shot Execution

## 13.7 Runtime Manager

担当：

- 起動
- 停止
- 設定復元
- エラー検出
- 安全な再初期化
- 長時間稼働管理
- ローカルログ

## 13.8 開発言語

想定：

- C++：コアロジック
- Unreal Blueprint：演出・調整
- Python：Asset Factory、検査、バッチ処理
- JSON / YAML：設定・仕様データ

## 13.9 Runtime AI Policy

製品実行時にオンラインLLMを使用しない。

AI Directorは、名前にAIを含むが、初期実装ではローカルのルールベースシステムである。

開発時にはCodexなどのAIを積極的に使用する。

これにより、ランタイムでのAPI費用や通信依存をなくす。

---

# 14. Performance, Offline & Reliability

## 14.1 Offline First

ゲーム本体と必要なアセットをインストールした後は、ネットワーク接続なしで動作する。

実行中に必要な通信を発生させない。

独自アカウント、クラウド設定、オンラインAI、遠隔認証などを必須としない。

ただし、販売プラットフォーム側の初回認証やライセンス要件については別途検証する。

## 14.2 長時間稼働

本製品では、長時間の無操作運転を主要要件とする。

段階的な目標：

| Stage | Target |
|---|---|
| Prototype | 3時間 |
| Core Alpha | 12時間 |
| Beta | 24時間 |
| Release Candidate | 72時間 |

72時間は品質確認のための耐久試験目標であり、無制限稼働を保証するものではない。

## 14.3 Performance Target

初期目標：

- 1080p / 30fps安定
- 高性能GPUでは4K対応を検討
- 60fpsモードは追加の品質目標
- 自動品質調整
- フレーム時間の監視
- メモリ使用量の監視

対応GPUの最低要件は、実際のプロトタイプで測定して決定する。

## 14.4 Long-Term Stability

特に以下を重点検証する。

- Memory Leak
- Resource Leak
- Asset Streaming
- Shader Compilation
- Scene Transition
- Simulation Accumulation
- Floating Point Precision
- Entity Cleanup
- Audio Continuity

## 14.5 Recovery

異常を検知した場合：

1. 軽微な処理の再試行
2. 不正なEntityの再初期化
3. Region単位の再読み込み
4. 必要に応じた安全なシーン復帰
5. エラーログの保存

致命的な障害から必ず復帰できるとは限らないため、障害を発生させない設計を優先する。

## 14.6 Unattended Mode

長時間の無人運転を想定したモード。

機能候補：

- 安定性重視のグラフィック設定
- FPS上限
- 非必須エフェクトの抑制
- 定期的なリソース監視
- 自動復帰処理
- 不要UIの非表示
- 設定の自動保存

テレビやOSの電源管理をアプリ単体で完全に制御できるわけではない。

必要な場合は、ユーザーに設定方法を案内する。

## 14.7 Display Safety

長時間の固定表示による焼き付きリスクに配慮する。

- 固定UIを常時表示しない
- 同一構図の過度な継続を避ける
- 必要に応じて表示輝度を抑える
- OLEDなどのディスプレイ特性に注意する

---

# 15. Product Quality & Testing

## 15.1 品質の評価軸

Living Worldsの品質は、単純なFPSや描画品質だけでは評価できない。

以下の複数の観点で評価する。

### Visual Quality

自然で美しい映像になっているか。

### Behavioral Quality

動物の動きに不自然さがないか。

### Director Quality

自動カメラが適切なシーンを選択しているか。

### Diversity

長時間鑑賞しても単調にならないか。

### Calmness

背景映像として不快な刺激がないか。

### Technical Stability

長時間動作で問題が発生しないか。

## 15.2 自動テスト

検討するテスト：

- World Generation Test
- Entity Behavior Test
- Camera Collision Test
- Scene Transition Test
- Asset Validation Test
- Long Running Test
- Memory Usage Test
- Offline Launch Test

## 15.3 Director Metrics

Directorの品質指標候補：

- Region Distribution
- Species Distribution
- Shot Type Distribution
- Average Shot Duration
- Repetition Frequency
- Camera Movement Smoothness
- Invalid Shot Rate

これらをローカルログに記録できるようにする。

## 15.4 Human Review

自動テストだけでは映像の美しさを十分に評価できない。

開発中は一定時間の録画を行い、実際に鑑賞して評価する。

評価項目：

- 不自然な動物の動き
- 不自然なカメラ移動
- 景色の偏り
- 単調な演出
- 過度な音量
- 視覚的な違和感

## 15.5 User Testing

ペット所有者だけでなく、一般の利用者にもテストを行う。

想定評価：

- どの程度長く起動するか
- どのViewing Styleを選ぶか
- 背景映像として快適か
- 映像に飽きるか
- 有料でも購入したいか

ペットについては、興奮、吠え、休息、画面への注目などを観察する。

視聴による健康効果や心理的効果は、検証なしに保証しない。

---

# 16. MVP Scope & Development Roadmap

## 16.1 開発方針

最初からフルスケールのSafariを実装しない。

まず、シリーズ共通技術の実現性を検証する。

特に重要なのは次の3要素。

1. World Generation
2. Wildlife Simulation
3. AI Director

これらを統合した小規模なPoCを制作する。

## 16.2 Phase 0 — Technical Spike

### 目的

技術的な成立可能性を確認する。

### 開発範囲

- Unreal Engine環境構築
- Codex＋Blender連携
- 小規模なサバンナ環境
- 動物1〜2種類
- 基本アニメーション
- 自動カメラ
- オフライン実行

### 完了条件

- 動物が自然に移動する
- カメラが自動的に被写体を撮影する
- 3時間程度の無操作再生が可能
- 許容できる描画品質を実現する
- Asset Factoryから実際にアセットを出力できる

## 16.3 Phase 1 — Zero-Player Core

### 開発範囲

- World Manager
- Entity Simulation
- AI Director
- Camera System
- Config
- Offline Runtime
- Basic Audio
- Runtime Monitoring

### 完了条件

- 12時間の無操作再生
- 複数の被写体を自動撮影
- シーンの切り替え
- Configから設定変更可能
- オフラインで再起動できる

## 16.4 Phase 2 — Safari Alpha

### 開発範囲

- 4つのRegion
- 動物の追加
- Herd Simulation
- Time of Day
- Weather
- Region Transitions
- Viewing Styles
- Advanced Director Scoring
- Audio Improvements

### 完了条件

- Safariの基本体験が成立する
- 長時間鑑賞しても変化がある
- 動物の不自然な行動が少ない
- 主要なConfigが動作する

## 16.5 Phase 3 — Quality Beta

### 開発範囲

- 画質調整
- GPU最適化
- LOD
- メモリ管理
- 安定性改善
- AI Director調整
- アセット品質改善
- ユーザーテスト

### 完了条件

- 24時間以上の耐久試験
- 過度なメモリ増加がない
- 主要な映像上の問題が解消
- 一般ユーザーが操作なしで使用できる

## 16.6 Phase 4 — Release Candidate

### 開発範囲

- 72時間耐久試験
- 最終品質調整
- 配布パッケージ
- オフライン動作確認
- ライセンス確認
- ストア素材
- ストア審査
- 価格検証

### 完了条件

- 商用品質の安定性
- 再現性のあるビルド
- 権利関係の整理
- 明確な製品説明
- インストールから鑑賞までの簡単なUX

## 16.7 MVPで作らないもの

初期段階では以下を対象外とする。

- マルチプレイヤー
- ユーザーによる自由なキャラクター操作
- クエスト
- スコア
- 成長・レベルシステム
- オンラインワールド
- リアルタイム生成AI
- クラウドアカウント
- ソーシャル機能
- 動物の完全な生態系再現
- すべての動物の高度なAI
- 大規模な連続オープンワールド

製品の本質と関係の薄いゲーム機能は追加しない。

---

# 17. Business Model & Distribution

## 17.1 基本方針

Living Worldsは、作品単位の買い切り型を基本とする。

原則としてサブスクリプションを必須にしない。

インストール後は、継続的なサーバー費用を必要としない設計を目指す。

## 17.2 Initial Platform

最初の販売先としてSteamを想定する。

理由：

- Windows PCで開発・配布しやすい
- インディーゲームとして販売しやすい
- ユーザーレビューを収集できる
- 将来のシリーズ展開に対応できる

ただし、初回認証・オフライン起動・DRM条件などは検証する。

## 17.3 Future Platforms

検討対象：

- macOS
- PlayStation
- その他のゲーム機
- TV向けアプリ
- Digital Signage

プラットフォームによっては開発者登録、専用SDK、審査、最適化などが必要になる。

初期段階ではWindowsを優先する。

## 17.4 Pricing Hypothesis

初期価格仮説：

**¥1,500〜¥2,500 / 作品**

ただし、これは市場調査前の仮説である。

実際の価格は、制作費、競合、品質、ユーザー評価などをもとに決定する。

## 17.5 Series Business

想定する販売形態：

- 作品単体
- シリーズバンドル
- 追加World Pack
- 将来的な商用利用ライセンス

共通エンジンの開発費は第1作に集中するが、第2作以降では再利用による効率化を期待する。

ただし、新しい世界のアセットや生物の動作制作には、引き続き相応の費用が発生する。

## 17.6 Competitive Positioning

比較対象：

- Everything
- DOGTV
- YouTubeの自然環境映像
- Wallpaper Engine
- Lively Wallpaper
- その他の環境シミュレーター

Living Worldsの差別化要素：

1. Zero-Playerを前提とした設計
2. 自律的な仮想世界
3. AI Directorによる撮影
4. 高品質なリアルタイム3D
5. 完全オフライン
6. 長時間の安定稼働
7. シリーズ展開

単なる高画質動画ではなく、**自分のコンピューター内で世界が生き続ける**ことを中心価値とする。

## 17.7 市場検証

リリース前に、以下を検証する。

- 無料の長時間動画と比較して購入したいか
- どのテーマに需要があるか
- どの程度の画質が必要か
- 本当に長時間再生するか
- ペット向け機能への需要
- スクリーンセーバー需要
- 作品ごとの購入意欲

初期段階では、大きな売上予測より実際の購入意向を重視する。

---

# 18. Risks, Decisions & Next Steps

## 18.1 主な技術リスク

### R1 — Asset Quality

Codex＋Blenderのみで写実的な動物を制作できない可能性。

対策：

- 最初に動物1種類で品質検証
- 動物と環境アセットを別々に評価
- 必要に応じて専用3D生成AIを利用
- 高品質なベースアセットの使用を例外的に許可

### R2 — Natural Animation

動物の歩行や採食が不自然になる可能性。

対策：

- アニメーション品質を初期段階から評価
- 接地と移動速度の整合性を検証
- ブレンド、IKなどを活用
- 動作種類を段階的に増やす

### R3 — Director Quality

自動撮影が単調になる可能性。

対策：

- 複数の評価軸を用意
- 撮影履歴を保存
- 被写体・構図の偏りを測定
- 長時間録画をレビューする

### R4 — Runtime Performance

高品質な描画と大量の動物によってGPU負荷が高くなる可能性。

対策：

- 描画LOD
- Simulation LOD
- Asset Streaming
- フレームレート上限
- Graphics Presets
- カメラ外の処理削減

### R5 — Long-Term Stability

長時間稼働によってメモリリークや描画エラーが発生する可能性。

対策：

- 早期から耐久テスト
- リソース監視
- Region単位の再読み込み
- 自動テスト
- ローカルログ

### R6 — Commercial Viability

無料動画や他の環境映像サービスと比較して、購入する理由が弱い可能性。

対策：

- 自律的な世界とDirectorを差別化の中心にする
- 早い段階で実際のユーザーへテスト
- デモによる需要検証
- 価格仮説を検証する

### R7 — Scope Expansion

シリーズ構想が大きくなり、最初の作品が完成しない可能性。

対策：

- Safariに集中
- MVP範囲を固定
- 共通エンジンを過度に抽象化しない
- Deep SeaやCitiesは将来展開として扱う

## 18.2 確定した設計方針

現時点での基本方針：

- Living Worldsは独立したシリーズ製品とする
- 第1作はSafari
- Zero-Playerが基本
- 起動後すぐ鑑賞を開始する
- 入力操作でConfigを表示する
- Runtimeはオフラインを前提とする
- 自律的な世界を構築する
- AI Directorを中核とする
- 写実的な映像を目指す
- シリーズ共通エンジンを構築する
- Asset FactoryはCodex＋Blenderを基本とする
- 外部アセットは例外的な補助手段とする
- 初期プラットフォームはWindows PCを想定
- 買い切り型を基本とする
- ゲーム的な目標や操作要素を追加しない

## 18.3 未決事項

今後詳細設計が必要な項目：

### World Generation

- Region間の地理的な連続性
- Tile Generation
- Runtime Generationの範囲
- Seedの管理
- 長時間稼働時の環境再生成

### Wildlife Simulation

- 動物ごとの属性
- Behavior State
- 群れの制御
- Entity LOD
- 動物間の相互作用
- 行動の自然さの評価

### AI Director

- Candidate Generationのアルゴリズム
- Scoreの重み
- Shot Historyの管理
- Camera Transition
- Event Detection
- Directorのテスト方法

### Asset Factory

- CodexとBlenderの実行環境
- アセット仕様フォーマット
- 生成スクリプトの管理
- 自動品質検査
- 動物制作の実現性
- Unreal Engineへのインポート
- アセットのバージョン管理

### Runtime

- メモリ管理
- エラー復帰
- Config Persistence
- 画質調整
- プラットフォーム別対応
- オフライン配布

## 18.4 推奨する次の作業

最初から大量の実装を開始するのではなく、以下の順番で詳細仕様をまとめる。

### Step 1 — Core Architecture Specification

シリーズ共通エンジンの責務とインターフェースを定義する。

### Step 2 — Asset Factory Specification

Codex＋Blenderでどのようにアセットを自動生成するか、詳細なパイプラインを設計する。

最初の検証対象：

- 草
- 岩
- アカシアの木
- シマウマ

特にシマウマについては、モデル、リグ、歩行アニメーション、マテリアルまで制作し、AIによる制作可能範囲を確認する。

### Step 3 — World Generation Specification

Safariの環境生成、Region構成、Seed、地形・植生配置について設計する。

### Step 4 — Wildlife Simulation Specification

動物の行動状態、状態遷移、群れの制御、環境との相互作用を定義する。

### Step 5 — AI Director Specification

撮影候補の生成、評価、選択、カメラ制御、履歴管理を詳細化する。

### Step 6 — Technical PoC

次の最小構成で動作するプロトタイプを作成する。

- 1つの小規模サバンナ
- シマウマ数頭
- 樹木と草
- 簡単な時間変化
- 基本的な環境音
- 自動撮影Director
- 3時間のオフライン連続稼働

このPoCで、製品の成立可能性を確認する。

---

# Final Product Principle

Living Worldsの目的は、ユーザーに何かを操作させることではない。

ユーザーが何もしなくても、美しい世界が存在し続けること。

動物が生き、自然が変化し、都市が活動する。

そして、Directorがその世界の魅力を発見し続ける。

同じ世界を何度訪れても、新しい瞬間が生まれる。

プレイヤーが存在しないゲームではなく、

**プレイヤーを必要としない、生きた仮想世界。**

それがLiving Worldsである。

---

**End of Concept Draft — Version 0.1**
