### 2026-12-08 UE 5.8 全 UI モーダル実描画 QA・破壊的操作 2 段階確認・Win64 配布パッケージ `.exe` 単体起動検証を完了（dev 434）

- **決定**: タイトル画面および全 7 モーダル（地図・商店・装備・能力・設定・工房・実績）の 1280×720 実描画 QA を実施し、Azure UI 基準に基づく改修と、UE 5.8 Win64 スタンドアロン配布パッケージ（`BigBonusBlitz.exe`）のクック・生成・実機起動検証まで貫通させた。
  1. **UI 改修（`AZURE_UI_QUALITY_STANDARD.md` 準拠）**：ステータス強化モーダル（`05_stats`）の 1 文字折り返し解消（パネル幅 `700px` 化）、設定モーダル（`06_settings`）の「セーブを消す」への 2 段階確認手順（「本当に消す」＋「やめる」）実装、装備モーダルからの武器別斬撃カラー即時連動を追加。
  2. **クック＆パッケージング整備（`DefaultGame.ini` / `DefaultEngine.ini`）**：C++ `LoadObject` による動的ロード資産（`/Game/BigBonusBlitz/{VFX,Art,Audio,UI}` および `L_MainStage`）を `DirectoriesToAlwaysCook` / `MapsToCook` へ登録。またライセンス切れ IncrediBuild（`XGEController`）による 900s クックタイムアウトを検知し、`r.XGEShaderCompile=0` 設定でローカル並列コンパイル化（26 分失敗 → **62 秒完全成功**）。
- **確認（2026-12-08・この PC・UE 5.8 Win64 配布パッケージ `BigBonusBlitz.exe` 単体）**:
  - `RunUAT BuildCookRun` Win64 Development：`BUILD SUCCESSFUL`（全 1,178 パッケージ / 494.93 MiB Oodle IoStore）。
  - 配布 `.exe` 単体をエディタなしで直接実機起動し、タイトル画面および代表 VFX 3 種（`door_gold`, `slash_crit`, `bigwin_logo`）の全コマが 1 ピクセルの欠損・シェーダー落ち・JSON ロード失敗なく描画されることを目視確認（`tools/vfx-qa/2026-12-07/final/vfx_phase6_packaged_showcase.png`、`tools/modal-qa/2026-12-08/v1..v2/`）。
  - 自動テスト `BigBonusBlitz.Core` 6/6 成功。

### 2026-12-08 UE 5.8 Phase 5 VFX（大当たり煌めきロゴ 16方向太金縁＋斜め虹面・装備武器別斬撃カラー連動）を構築・実描画検証（dev 433）

- **決定**: `FX_KNOWHOW.md` §4.15 および `LabLogo.shader` の正本知見を UE 5.8 へ完全移植し、大当たり煌めきロゴ演出と装備武器ファミリ別の斬撃バリエーションを実装・接続した。
  1. **新規マスターマテリアル `M_BBB_VFX_LogoGlitter` 追加（全 17 種）**：`T_VFX_Text_Logo_Sg` / `T_VFX_Text_Logo_Sg_Face` に対し、16 方向アルファ拡張（`0.0075 uv`）の太金縁取り・斜め多帯虹面・0.72s 周期の斜め白光帯掃き・背後周回光連動の金縁脈動を実装。
  2. **大当たりロゴ層構造（`PlayBigWinLogo`）**：背後虹楕円周回（`Prio=61`）→ 太金縁＆斜め虹面ロゴ（`Prio=65`）→ 前面宝石 4 芒星＆15Hz 瞬き（`Prio=67`）の 3 層で BIG BONUS 確定コンボを完成。
  3. **装備武器別斬撃カラー自動連動（`SetWeaponStyle`）**：`PlayCore->Equip->WornOf(EquipSlot::Weapon)->icon`（`sword` / `holysword` / `dagger` / `bow` / `hammer` / `staff`）に応じて通常斬撃の色パレットを自動切替（TV-235 白ベース多層展開）。
- **失敗と修正（p5_v1 → p5_v3）**:
  - `p5_v1/v2`: ロゴ下端の「RUSH」がリール上端の紺枠にわずかに掛かっていた → 配置高さを `HH * 0.24 → HH * 0.36`、スケールを `HH * 0.50` へ微調整し、ステージ中央の青空と虹楕円のど真ん中へクリアに収めた（`p5_v3` 目視合格）。
- **確認（2026-12-08・この PC・UE 5.8 `-game` 1280×720 および 1600×738 [2.168:1]）**: `bigwin_logo`（720p & ウルトラワイド）・`weapon_holysword`・`weapon_dagger` の原寸コマと一覧（`tools/vfx-qa/2026-12-07/final/vfx_phase5_showcase.png`）を目視合格。ビルド 0 error / 0 warning、自動テスト `BigBonusBlitz.Core` 6/6 成功。

### 2026-12-08 UE 5.8 Phase 4 VFX（3D リール入賞ライン光・魔物召喚・実バイオーム天候・2.17:1 ウルトラワイド対応）を構築・実描画検証（dev 432）

- **決定**: Phase 1〜3 に続き、スロット 3D ドラム上のフィードバック・魔物出現演出・実バイオーム背景と天候の統合・ウルトラワイド比率対応を実装・検証した。
  1. **3D リール連動 VFX**（`RegisterReelLocations` / `PlayReelStopSpark` / `PlayWinLineFlash`）：`BindStageActors` で取得した 3 本の 3D ドラム実座標前面へ、停止時の繊細な金フラッシュ（目押し成功時は蒼白＋金リング＆4芒星＆16粒スパーク）と、小役・ボーナス入賞時の横走査ライン光＋3連4芒星を接続。
  2. **魔物出現召喚演出**（`PlayEnemySpawnVfx`）：エンゲージ突入時に敵足元から紫紅回転魔法陣＋不透明召喚スモーク＋紫渦＋稲妻スパークを発生。
  3. **動的アスペクト比対応**：`M_BBB_VFX_FrameFire`, `M_BBB_VFX_LightRush`, `M_BBB_VFX_WinGlitter` へ `AspectRatio` パラメータを追加し、`GetViewportAspectRatio()` で `CameraComponent::bConstrainAspectRatio` 優先＋非制約時ビューポート動的追従を実装。`run_vfx_qa.ps1` に `-ResX` / `-ResY` を追加。
- **失敗と修正（ウルトラワイド実測検証）**:
  - `p4_wide_v1`: Windows ウィンドウ上限で `-ResX=2556 -ResY=1179` が `1600×900 (16:9)` にクランプされていたことを実 PNG 寸法計測で検知 → 同一 2.168:1 比率の `1600×738` で再撮影。
  - `p4_ultrawide`: `Camera_MainStage` が `bConstrainAspectRatio=true`（16:9 制約）のため、ウィンドウ比率 2.168 を使うと扉・枠炎の上下に隙間が生じた → `bConstrainAspectRatio` 優先ロジックへ修正し、`p4_ultrawide_v2` で 4 辺 0px 密着を確認。
- **確認（2026-12-08・この PC・UE 5.8 `-game` 1280×720 および 1600×738 [2.168:1]）**: `reel_win`, `enemy_spawn`, 実バイオーム切替 3 種（`biome_rain` C-1 霧の森 / `biome_snow` D-1 廃坑 / `biome_embers` E-1 地下水路）、および 2.168:1 ウルトラワイド 3 種（`door_gold`, `stepup_rainbow`, `cutin_rainbow`）の原寸コマと一覧（`tools/vfx-qa/2026-12-07/final/vfx_phase4_showcase.png`）を目視合格。ビルド 0 error / 0 warning、自動テスト `BigBonusBlitz.Core` 6/6 成功。

### 2026-12-08 UE 5.8 Phase 3 VFX（敵遠隔飛翔 3 属性・シールド弾き返し・サリア被弾フラッシュ・聖光柱・大当たり 15Hz 煌めき）を構築・実描画検証（dev 431）

- **決定**: Phase 1・2 に続き、敵反撃と祝福演出をカバーする 3 系統を UE 5.8 本編（`ABBBVfxDirector` / `ABBBMainStageController`）へ実装した。
  1. **新規マスターマテリアル 2 種追加（計 16 種）**：`M_BBB_VFX_WinGlitter`（`FX_KNOWHOW.md` §4.15 準拠：傾いた虹楕円軌道＋周回光の頭＋RGB 7% ずれ色収差＋横アナモルフィック＋15Hz セル瞬き）および `M_BBB_VFX_HolyPillar`（片面縦光条カーテン＋逆流黄金星屑）。
  2. **敵の遠隔魔法＆ブレス飛翔 3 属性＋シールド掛け合い**（`PlayEnemyProjectile`）：火球（`Fireball`）・闇魔弾（`DarkBolt`）・氷晶槍（`IceShard`）の 3 種。敵手元の詠唱溜め → 曲線飛翔＋火花トレイル＆動的ライト追従 → 被弾時は属性別フリップブック爆発（`Firering`/`Elecring`/`StarExp`）＋サリア `HeroMID` 2F 白→2F 赤フラッシュ＆後方へのけぞり。リプレイ時は着弾直前に黄金パーフェクトシールドが展開してドーム前面で弾き返す。
  3. **レベルアップ聖光祝福（`PlayLevelUp`）＆大当たり煌めき（`PlayWinGlitter`）**：足元回転魔法陣＋背景が透ける黄金縦光条の天降り聖光柱＋上昇 4 芒星をレベルアップ時に接続。BIG BONUS 確定時は扉開放・虹カットインに重ねて 15Hz 煌めきオーバーレイを連動。
- **失敗と修正（p3_v1 → p3_v2 の実描画目視反復）**:
  - `p3_v1`: `HolyPillar` が両面二重加算＋強ベース光で白い筒に潰れていた → 片面描画 (`two_sided=False`)＋`pow(3.1..3.5)` 縦光条へ変更し、青空が透ける繊細な黄金光カーテンへ改善。敵火球の `Fb_Flame` が四角い白塊に見えていた → 円形渦 `Fb_Vortex`＋炎温度グラデへ変更。`WinGlitter` の 4 芒星が大きすぎてぼやけていた → 宝石サイズ（`0.075..0.165`）へ引き締め。
- **確認（2026-12-08・この PC・UE 5.8 `-game` 1280×720 60fps 固定刻み）**: Phase 3 全 5 プリセット（`enemy_fireball`, `enemy_ice_guard`, `enemy_darkbolt`, `levelup`, `win_glitter`）の原寸ピークフレームと一覧（`tools/vfx-qa/2026-12-07/final/vfx_phase3_showcase.png`）を目視合格。ビルド 0 error / 0 warning、自動テスト `BigBonusBlitz.Core` 6/6 成功。

### 2026-12-08 UE 5.8 Phase 2 VFX（扉ステップアップ・サリアカットイン帯・環境天候・スロット熱さ連動）を構築・実描画検証（dev 430）

- **決定**: Phase 1 のバトル＆スロット VFX 基盤に続き、以下 4 系統を UE 5.8 本編（`ABBBVfxDirector` / `ABBBMainStageController`）へ実装・統合した。
  1. **扉ステップアップ＆光の奔流開放**（`M_BBB_VFX_DoorPanel` + `PlayDoorSequence`）：黄金レリーフ扉（BIG）/ 鉄門（REG）/ 金庫扉の 3 種。奥（`SortPriority=52`）に `LightRush` を配置し、閉鎖激突（「ドン！」）→ 震え＆ 5.5% 隙間白熱リム光漏れ → 0.62s 観音開き＆奔流開放（「キラーン」/「ゴ」）を実装。
  2. **サリアカットイン帯演出**（`M_BBB_VFX_CutBand` + `M_BBB_VFX_CutChar` + `PlayCutIn`）：青流線 / 金電撃（会心）/ 紅蓮 4 段アニメ炎（とどめ・REG）/ 虹流線（BIG）の 4 モード。カメラは水平（`Roll=0`）のまま帯だけ `-5°` 傾け、サリア立ち絵の上 56% を 12 方向太輪郭＋下端 18% ソフトフェード＋2F 白フラッシュで配置し、左側に擬音（「ズバッ」「バリバリ」「キラーン」）をポップさせた。
  3. **環境天候パーティクル**（`SetWeather`）：36 粒プールで草原光粒（A/B）・斜め雨筋（C）・雪片（D）・上昇火の粉（E）をステージバイオームに自動連動。
  4. **スロット熱さ自動連動強化**：TV-9 コントラスト（通常回転は静かに保つ）を守りつつ、ベルナビ＝黄・目押しチャンス＝青・討伐リーチ＝赤の枠炎、会心/とどめ時のカットイン、BIG/REG 確定時の扉→虹/赤カットイン→覚醒オーラ連携を接続。
- **失敗と修正（p2_v1 → p2_v3 の実描画目視反復）**:
  - `p2_v1`: `SM_VFX_Quad` の UE 座標変換による U 反転で擬音テキストが鏡文字になり、扉の白熱リム光も左右外側に光っていた。また鉄門激突時の `Flash = 0.75` が全面白飛びしていた → `M_BBB_VFX_DoorPanel` の `1.0 - UV.x` 正立補正＆金属ハイライト反射化、`M_BBB_VFX_CutChar` の `FlipX` パラメータ導入、中央スリット幅シャープ化（`0.035..0.13`）、天候雨の 36 粒増設で全件解消。
  - `p2_v2 → p2_v3`: シェーダーキャッシュ温存状態で `door_gold` / `cutin_flame` を再撮影し、全 7 フレームの原寸 1280×720 を目視合格。
- **確認（2026-12-08・この PC・UE 5.8 `-game` 1280×720 60fps 固定刻み）**: 全 8 プリセット（`door_gold`, `door_gate`, `cutin_flame`, `cutin_gold`, `cutin_rainbow`, `weather_rain`, `weather_snow`, `weather_embers`）の原寸コマと一覧（`tools/vfx-qa/2026-12-07/final/vfx_phase2_showcase.png`）を目視合格。UHT Deprecation 0 件・ビルド 0 error / 0 warning、自動テスト `BigBonusBlitz.Core` 6/6 成功。

### 2026-12-07 UE 5.8 本番 VFX 基盤と全 10 演出を構築・実描画検証（dev 429）

- **決定**: TipVault（TV-230 / TV-235 / TV-241 / TV-9 / TV-237）および無料 UE Niagara VFX アセットパック（`filliperomero/NiagaraVFX`、`InfinityBladeEffects`、`seiko-dev/LeafVFX`）を UE 5.8 で実解析した構造に基づき、Blender パスカーブ由来の 3D VFX メッシュ 5 種（`SM_VFX_SlashArc`, `SM_VFX_ShieldDome`, `SM_VFX_CylinderAura`, `SM_VFX_Quad`, `SM_VFX_GroundPlane`）、実素材テクスチャ土台のマスターマテリアル 11 種、および C++ 統合ディレクター（`ABBBVfxDirector`）を実装して `ABBBMainStageController` へ接続した。
- **失敗と修正（v1 → v7 の実描画目視反復）**:
  - v1: `M_BBB_VFX_Slash` / `M_BBB_VFX_GroundMark` が `VectorParameter`（`float3`）の `.a` 参照でシェーダーコンパイル失敗 → `.a` 除去で解決。PointLight 半径 620cm がリール筐体へ届いていた → 235cm に制限。
  - v2 → v3: 紅の斬撃が ACES Filmic トーンマップでサーモンピンク寄りになっていた → 本体色・暗縁を `< 1.0` へ締め、細い白芯と削り前線のみ HDR 発光へ分離。ヒットストップ開始をフル三日月完成（+3F）へ同期。
  - v4 → v5: 防御ドームの表裏二重加算による白濁 → 前面片面描画＋鋭い外周フレネルへ変更。光の奔流の中心白玉を縮小し筋コントラストを強化。
  - v5 → v7: 上昇オーラ円柱の左右直線エッジとキャラ被り → `ndv` 最外縁フェード＋サリア背後 `X+26cm` 扁平配置で 2 層分離を完成。
- **確認（2026-12-07・この PC・UE 5.8 `-game` 1280×720 60fps 固定刻み）**: 全 10 演出（弱・強・会心・とどめ・敵撃破ディゾルブ・防御シールド・上昇オーラ・枠赤・枠虹・光の奔流）の原寸コマ＆コンタクトシートを目視確認（`tools/vfx-qa/2026-12-07/final/vfx_showcase_all.png`）。旧白丸が出ていた `NS_StageAmbientSparks` も素材ベースの環境粒へ置換。

### 2026-11-28 UE版の窓は「名前＋小さな説明」の行と、金で選択を示す形にそろえる（dev 428）

- 一覧の行は、左に名前と小さな説明、右に操作の 2 段にする。状態（装備中・いまの地点・達成）は言葉ではなく金の帯・金のボタン・星の濃さで示す（11 節 22）。
- 地図は 30 地点を 5 列のボタンに並べ、スクロールをなくす。名前が切れないよう 1 つ 168px にした。
- 呪いの効果は Core では効果コードなので、画面には出さず名前だけにした。日本語の説明文が用意できたら足す。
- 描き出し: 2026-11-28、UE 5.8 -game、1280×720 と 2556×1179。`tools/modal-qa/2026-11-28/`。
- 描き出し後に終われず固まることがあったので、撮影フックの終了は強制終了にした（検証用のみ）。

### 2026-11-27 UE版のボタンは画像ではなく紺と金の二重線で組む（dev 427）

- 決定: UE の HUD のボタンは、Unity の `button-gold/navy.png` を貼らず、Slate の線（外の金線・内の細い金線・紺または金の面）で組む。主操作（LEVER）だけ金、ほかは紺。状態（AUTO の ON）は金で表し、項目名に言葉を足さない。
- 理由: 画像は上下に透明の余白が大きく、Slate の Box 描画では切り出しても枠が文字幅に縮んだり描かれなかったりした。カード・計器と同じ線で組めば崩れない。Taste Skill（余白の強弱・主操作の差）と Azure 基準に合わせた（本人「Taste Skill を用いて UI デザインも改良」2026-11-26）。
- 確認（2026-11-27・この PC・-game 1280×720 と 2556×1179）: `tools/hud-qa/2026-11-27/v5`。タイトルの窓と各画面（地図・店・装備など）は旧デザインのまま。

### 2026-11-25 UE版の仕組みは C# を 1 対 1 で C++ へ移し、1G ずつ照合する（dev 422）

- 決定: Unity の BBB.Core（27 ファイル）を `UE5Project/Source/BigBonusBlitz/*/BBBCore` へ同じ名前・同じ計算順で移す。正しさは `tools/verify/trace`（C#）と `BigBonusBlitz.Port.Trace`（UE の Automation）の書き出しが 1 行も違わないことで決める。決まりは `UE5Project/Source/BigBonusBlitz/PORTING.md`。
- 理由: 本人「UE5でUnityと変わらなくプレイできるように」「仕組みから」（2026-11-25）。作り直しでは差が見えないので、同じ乱数で結果が一致することを基準にした。
- 確認（2026-11-25・この PC・設定1・押し方4通り×10万G）: 400,006 行が完全一致。トレースは SlotMachine の 1G の流れだけで、商人・工房・装備の売買・物語・実績の画面から呼ぶ関数はまだ照合していない。
- 次: UE の画面（BBBMainStageController / HUD）を簡易版の FBBBSlotMachine から BBBCore::SlotMachine へ付け替え、その後に画面を移す。

### 2026-11-25 UE 5.8 版は別リポジトリ・LFS 本体は MaoFM の Google ドライブ

- 決定: `UE5Project/` を別リポジトリ `MaoFrashMeat/BigBonusBlitz-UE5`（非公開）に分ける。テキストは GitHub、`.uasset` / `.umap` の LFS 本体は `H:/マイドライブ/BigBonusBlitz-UE5/lfs.git`（git-lfs 標準のファイル転送）。BBB 本体の `.gitignore` は `UE5Project/` を外す。
- 理由: 本人「容量が多いので 5TB の Google ドライブを使いたい」（2026-11-25）。GitHub LFS の無料枠は 1GB で、取り込み時点で 557MB。本体の LFS（Unity 1,222 件）は GitHub のままなので、同じリポジトリでは保管先を分けられない。
- 確認（2026-11-25・この PC）: GitHub から新しく clone し、481 件すべてが Drive から取れて中身が一致。
- 注意: どの PC でも MaoFM の Drive が `H:` に付いている必要がある。

### 2026-11-25 UE 5.8 版プロジェクト立ち上げとアセット整理方針

- 決定: UE 5.8 プロジェクトを `UE5Project/` に作成する。C++ 移植は後段とし、まずは全アセットを UE5 規約（Active / Legacy 分離、`T_` / `SW_` / `FF_` 命名）で整理・取り込み、3D / Niagara 刷新の受け皿を整える。
- 理由: 本人方針（2026-11-25）。先にアセット構造と 3D / Niagara 向けの土台を揃えることで、後続の刷新作業と C++ 化の見通しを良くする。

### 2026-11-23 接地・遠隔攻撃・全30地点の路面（dev 420）

歩行16枚の支持足と大槌の低姿勢6枚、魔導書・熾火トカゲの着弾を本編に接続した。全30地点を4時間帯×9天候の1,080条件で実描画し、路面の濃淡・スクロール・540境界を検査した。[制作・失敗・実描画と検証結果](./art/2026-11-22/PRESENTATION_RELEASE.md)。

### 2026-11-18 動作・光影の統合検証を確定（dev 417）

11月17日出力を回収し、最新リモート5bc6206を含む隔離UnityでEditMode **148/148成功**、7武器・20敵・24光影条件、被弾/ガード14ケース、背景192条件・288周期・30地点読込・2解像度を確認。Core/Runtime/Tests compile、100万G、配置検査成功。検証用296ファイルのSHA256一致。E-2/H-1の本編画像と槍の復帰を目視した。共有作業のindexと本番セーブを保持して反映する。背景14地点、支持足・低い敵への接触原画、敵の遠隔飛翔、道路の馴染み、最終美術/実機/配布buildは残件。[結果](art/2026-11-06/MOTION_LIGHTING_VALIDATION.json) / [修正と再開手順](art/2026-11-06/MOTION_LIGHTING_REVIEW.md)。

### 2026-11-17 動作と光影を先行（dev 417）

近接攻撃の退き際を逆順の歩行コマへ接続し、サリアと敵に時間・天候に応じた環境色と足元影を適用。結晶の間と竜の巣には地形と一緒に動く局所光を追加した。背景原画の残りは14地点。検証条件、画像、残る支持足・低い敵との接触の課題は[動作・光影レビュー](art/2026-11-06/MOTION_LIGHTING_REVIEW.md)を参照。

### 2026-11-09 見せる前の検査表を、作業の入口に置く

- 決定: `CLAUDE.md` と `AGENTS.md` に 3 つ足した。見せる前にその分野の検査表を通す（演出・動き / UI / 背景）、エフェクトの絵は素材を土台にする、当て推量で直さない。対象は全分野（本人「全部」）。
- 理由: 本人「なかなかクオリティが上がらない」。記録はあるのに同じ指摘が繰り返された（テクスチャは 4 回、書いた原則を直後に破るのは 2 回）。記録は作る瞬間に読まれていなかった。10 月以降に BBB を進めている別の AI は、検査表も外部知能の失敗記録も読んでいなかった。
- 記録の正本は外部知能の E-054・E-055・E-056・O-016。

### 2026-11-09 負けたときもリザルトを出す（dev 416）

- 逃げられたときも討伐と同じ場所・同じ G 数でリザルトを出す（本人 2026-11-09）。負けでは得たものより「何が足りなかったか」（敵の残り HP・減ったライフ）を右の列の先頭に置く。

### 2026-11-09 技術介入は図柄が見える位置だけ・リザルトは呪いとセリフの間（dev 415）

- 技術介入は、BAR・白7・赤7 が常に見える位置で揃えられる役でだけ出す（本人 2026-11-09）。枠のすぐ上下（見えない位置）は成功にしない（覆した: 2026-09-24 の「枠のすぐ上下も可」）。
- 討伐リザルトは呪いの枠とセリフ枠に隠れていた。少し小さくして、その間（右の中段）に置く（本人 案B）。一番前に出してセリフを待たせる案（A）は採らなかった。

### 2026-11-09 討伐リザルトを次の 2G 出す（dev 414。置き場所は dev 415 で右の中段へ）

- 敵を倒した次のゲームで、何を得たかを 1〜2G 見せる（本人: テンポが早すぎる）。置き場所は敵が立っていた側（案A）、大きさは画面いっぱい寄り（本人「もっと画面いっぱいでいい」）。上端の帯にまとめる案（B）は採らなかった。
- G 数は `engage.resultGames`（既定 2、0 で出さない）。出している間もレバーは止めない。

### 2026-11-09 ハズレで食らうのは敵がいるときだけ（dev 413）

- 戦闘中でもないのにハズレのたびに主人公が食らうのはおかしい（本人 2026-11-09）。敵がいないハズレでは何もしない。

### 2026-11-09 不具合を調べる記録はファイルに残す（dev 412）

- 本人の言う「ログ」は、エラーのときに判別するための記録だった（2026-11-09）。ゲーム画面のログ枠には足さない。
- 記録はファイル（`persistentDataPath/diagnostics`）。押したのに受け付けなかったときは、理由と状態を1行で残す。

### 2026-11-09 ログは常にいまの状況を出す（dev 411。覆した: ゲーム画面の「いま」の行は dev 412 で戻した）

- ログ枠の1行目は「いま」: 何を待っているか、なぜ押せないか、何を押せばよいか（本人 2026-11-09「どういう状況かわかるように常にlogは確認できるように」）。枠や行は増やさず、ログ枠の中に置く。
- 起きたことは吹き出しが出ないとき（会話中・4行目以降）もログに全部残す。
- 入力の鍵には理由を付ける。演出の待ち（PUSH の受付・ボーナス開始）には期限を付け、過ぎたら外してログに書く。本人の選択待ち（呪いの申し出）と物語の場面は期限なし。

### 2026-11-09 敵の体力は上端のバー・狙え！は本物の配列・絵は圧縮（dev 410）

- 敵の体力は表示域の上端に横長のバーで出す（本人 案A。2026-11-08）。頭上の箱は大きい中ボスの顔を隠していた。左の「敵:」の枠にまとめる案（C）と足元の名札（B）は採らなかった。
- 技術介入の「狙え！」の柱は、狙う図柄を3つ縦に並べない。そんな配列はリールに存在しない（本人 2026-11-08）。成功する止め位置の実際の上・中・下を出し、狙う図柄のコマだけ明るくする。
- 主人公・武器・敵の絵は高品質圧縮にする（本人「圧縮で」2026-11-08）。試作の間は無圧縮だった。測定: 1枚 12.6MB→3.1MB（2026-11-08、隔離コピー・iOS・Unityエディタ）。

### 2026-11-07 使い終わった絵は手放す（dev 409）

1シーンで遊び続けるゲームなので、`Resources.Load`した絵は明示して手放さない限り残る。背景と敵は通り過ぎたら手放し、再訪時に読み直す。解放の走査はひっかかり得るので、回転の合間だけ・最短20秒間隔にする。主人公と武器の絵は常に使うので対象外。測定: 15地点・10種の移動後 300MB→24MB（2026-11-07、Unityエディタ。実機は未計測）。

### 2026-11-06 他AI向けUnity統合・引き継ぎ（dev 408）

- 最新指示により追加制作を区切り、生成済み9背景（C-3/C-4/D-1〜D-6/E-1）をResourcesと本編背景設定へ接続。新画風は16/30地点（実アルファ15＋既存C-1）。原本・プロンプトを保存。
- D-3の樹冠切れをv2で修正。原画の透明余白から中景の下端位置を揃えた。水平な地形下端と道路の馴染みは美術調整を残す。
- 先行20敵・7武器は90bef83でpush済み。今回の検証結果・クリーンな再開場所・残り14背景と動作/光影・再実行コマンドは[引き継ぎ正本](art/2026-11-06/AGENT_HANDOFF.md)。[最終検証](art/2026-11-06/BACKGROUND_HANDOFF_VALIDATION.json)を参照。
- 共有作業場のindex/既存変更と本番セーブを保持。隔離Unity検証のみ。機械合格と最終美術承認は別。端末実機/配布build/URP/性能/聴感は未検証。計画全体の完了ではない。

# BigBonusBlitz 制作ログ

### 2026-11-03 未登録敵アートの暗黙フォールバックを止める（dev 404）

20種敵を本編へ展開する前に、`ArtLoader.EnemySprite` のdefaultが未知IDをゴブリンへ流用する挙動を除いた。既存3種だけを明示解決し、未登録IDはnullとして素材未整備を露出させる。Coreの遭遇・抽選・HP/報酬・セーブ・接触判定は変更しない。確認は現行共有ソースを同期した専用cloneの `tools/verify/run.py --tests` で実施。初回clone不足/LogAssert参照失敗を修正し、compile/harness/EditMode 131/137・失敗0・Ignored6で通過。結果は[dev404レビュー](art/2026-11-03/ENEMY_UNMAPPED_ART_FALLBACK_REVIEW.md)。

画像生成CLI/APIの利用は本人が許可したが、`OPENAI_API_KEY`は未設定。環境変数をチャットへ出さずに設定できるまで新規原画は作成しない。既存画像のID流用で20種完成とは扱わない。

### 2026-10-19 敵HPカードを3段表示へ整える（dev 399）

敵名/HP/SET・残りGを一行へ詰める表示から3段へ分けた。230×70不透明紺面に拡張し、HPゲージを下段へ移動。11pxラベルを横折り返し/縦truncateにし、表示値は変更しない。

attempt04のshop-qa隔離Unityで7状態×2解像度14枚、3行非空/実際の敵名・HP/SETまたはJUDGE値/推奨寸法、帯との前後、実BET regression 1 scenarioをPassed。実敵リール17 sample・2解像度も描き、敵HP65/100と緑ゲージが一致した。接近158枚/剣槍攻撃系列/source manifest一致、py verifyの100万G harness112.2%、docs/check_layout、diff-checkもPassed。セーブは隔離で未コピー・`saveDataTouched=false`。

attempt03はJUDGE画面にもSET文字を期待する回帰assertの誤りで失敗。JUDGE状態だけはJUDGEを期待する分岐に修正しattempt04で通した。製品ロジックの失敗ではない。実機/聴感/配布build、長い全敵名、最終美術は未確認。抽選/HP/報酬/遭遇/セーブ/原画不変。詳細は[dev399レビュー](art/2026-10-19/COMBAT_HP_CARD_TEXT_FIT_REVIEW.md)。

### 2026-10-18 戦闘帯の半透明面を不透明な紺へ（dev 397）

目視で半透明の状態色が森の細部を透かし、HP/札にも重なるため、濃紺面・細い金線・左端色アクセントへ。スクロール/色/文/タイミング/戦闘ロジックは保持した。

attempt11の専用画像は描けたが、実BET回帰は古いテストがBgを色状態と想定して失敗。これはfixtureの設計追従漏れで、StateAccent参照へ修正し、attempt12で隔離Unity全工程をPass。check_layout、Core/Runtime/Tests compile、100万G 112.2%、diff checkもPass。`saveDataTouched=false`。

全体画面の重なり/実機/聴感/配布build/最終美術は未承認。P2の歩行・攻撃handoff/支持足/槍二段目姿勢も未完。新規画像なし、抽選/HP/報酬/遭遇/saveに変更なし。詳細は[dev397レビュー](art/2026-10-18/COMBAT_BAND_OPAQUE_SURFACE_REVIEW.md)。

### 2026-10-18 戦闘ピークの下段マーキーを退避（dev 396）

dev386では文字・札・HPの機械可読性を直しつつ、上下帯を全状態に残していた。隔離7状態の再実描画で、下段が英雄の足元を横切るのはsetup以外では不要と判断し、build-upは上下、敵攻撃/確定攻撃/Potion/Judgeは上段のみとする候補を入れた。確率/HP/報酬/攻撃時間は不変。

attempt09ではC#の参照を見たassertionはPassedしたが、同期レンダリング時に`Destroy`がframe-endまで遅延し、前状態の帯が重なる画像を撮ってしまった。失敗を隠さず保持し、`HideEngageBanners`の旧帯を非表示にしてから破棄するよう修正。QA側もactive `MarqueeBand`の実数を1/2本とassertするよう変更した。attempt10で7状態/14静止画、2解像度、色/文、active帯数、source hash一致がPassed。実BET1 scenario、接近158枚、17-state timeline、`py -3 tools/verify/run.py` compile/1M harnessもPassed。`docs/check_layout.py`は重なり・はみ出しなし。

Hero/enemy attack captureでは下段が消えたが、上段は長い文字列が画面内容を横切る。今回の局所候補は全体レイアウト/最終美術承認ではない。attempt09を視覚テスト不合格として残す。実機/タッチ/聴感/URP配布buildは未確認。本番セーブ/抽選/HP/報酬/遭遇/原画不変、画像生成素材なし。[レビュー](art/2026-10-18/COMBAT_INTENSITY_PEAK_STRIP_REVIEW.md)

### 2026-10-18 BETの停止区間を全sample検査（dev 395）

通常攻撃の隔離120Hzテストを更新し、BETのf1と第一停止後のf2が、それぞれ次の停止要求まで毎sample保持されることを確認する。各停止終端だけを見ると途中で状態が抜ける回帰を拾えないため。anticipation cueはf1、swing/contactは第二停止後のf3/4から出ることを剣/槍で確認し、各1回の件数もJSONに保存する。

attempt07はassert追加後にPassedしたが、未使用ローカルの除去後にsource hashが変わったのでattempt08をやり直した。attempt08は攻撃135枚/接近158枚、EditMode実BET1 scenario、source/isolated manifest一致をPassed。`py -3 tools/verify/run.py`もCore/Runtime/Tests compileと100万G/20万G harness Passed（112.2%、不変条件違反なし）。補助JSON確認では標準 `json.tool` がnoticesのUTF-8 BOMを扱えず停止したが、utf-8-sig parser/PowerShell parserとUnity importはPassed。これはツールの文字コード条件で、JSONの構文やゲームの失敗ではない。機械検査であり槍f1/f2同pose32の原画判断/最終美術/実入力/実機/聴感/配布buildを承認しない。抽選/HP/報酬/セーブ/原画/本編動作は変更なし。[レビュー](art/2026-10-18/HERO_ATTACK_SEQUENCE_PHASE_GUARD_REVIEW.md)

### 2026-10-18 通常BET攻撃3段を連番計測（dev 394）

隔離Unity QAへ120HzのBET→f1/第一停止→f2/第二停止→f3-4→contact→walk復帰の全段トレースを追加し、剣/槍の原画全姿勢、cue一度、復帰先をassertした。attempt06でcapture135枚、approach再実行158枚、実BET EditMode 1 test Passed、source/isolation manifest一致。contact-sheetを目視し、槍のf1終端とf2が同じpose32で第一停止の見た目が変わらないことを記録。Attempt04のfixtureだけ剣のf1 pose24を両武器に期待して失敗したため、槍pose32へ修正しattempt06 Passed。ゲーム本編/美術素材/抽選/HP/報酬/セーブは変更せず、アートの修正判断もしていない。[レビュー](art/2026-10-18/HERO_ATTACK_SEQUENCE_REVIEW.md)

### 2026-10-18 接近→攻撃切替の時間窓を測る（dev 393）

`AdventureHeroValidation.RunApproachComparison`へ120Hzのhandoff traceを追加し、剣/槍各16枚の実描画を保存。0.36秒接近の末尾0.3583秒は歩行pose18、次の0.3667秒で剣pose26/槍pose33へ移り、攻撃NormalizedTimeは0.026/0.039。advance位置はその間ほぼ不変。contactは攻撃原画の予定時刻から一回発火し、BET/照準/復帰/通常ハーネスもPassed。最初のQAは「lead+70ms全体でcontactなし」の誤assertで失敗したため、原画イベント時刻より前だけ抑止確認するよう修正。これは計測/機械ゲートで、一段のpose切替・支持足/中割り/最終美術を承認しない。実入力/実機/配布ビルドは未確認。抽選/戦闘数値/HP/報酬/セーブ不変。[レビュー](art/2026-10-18/HERO_APPROACH_WALK_CADENCE_REVIEW.md)

### 2026-10-18 接近中の歩行テンポを原画へ合わせる（dev 392）

接近は0.36秒で終わる一方、歩行原画は8コマ×0.11秒。以前は `leadElapsed/leadSeconds` をフレーム数へ均等割りしていたため、接近中だけ0.36秒で1周期を再生する。コマの `seconds` を累積して該当poseを選ぶ方式に変更し、攻撃前の歩行が約2.44倍になる圧縮を解消した。接近の移動量、時間、combat clock/contact gateはそのまま。

attempt22は隔離Unityで126枚の姿勢比較とEditMode実BET1 scenarioをPassed。本編/隔離SHA256一致、fixture 17spin summaryも生成成功。固定時間ゲートで剣/槍とも0.06秒でpose15、0.12秒で16、0.24秒で17、0.35秒で18を実描画確認。接近中のcontactは抑止し、実BET contact1回、照準横誤差0px、recover後に元の位置へ戻る。代表連番の目視では歩行中のコマ送り速度は整った。walk→attackの最終移行、支持足/足滑り、実時間/実機/聴感/配布ビルド/最終美術は未確認。今回の変更を機能確認とし、最終美術承認にしない。抽選/戦闘数値/HP/報酬/セーブは不変。[レビュー](art/2026-10-18/HERO_APPROACH_WALK_CADENCE_REVIEW.md)

### 2026-10-16 結果表示の前で戦闘帯を片づける（dev 391）

隔離実BET画像で報酬/結果へ移った後も戦闘マーキーが重なる状態を確認した。各`r.engage`のBET結果は、action/contactを見せる間だけ帯を表示し、`EngageStepRoutine`が終わると隠す。次のBET結果で帯をその場の文/色で作り直す。`StartCoroutine`が初回yieldまで同期実行するため、帯の生成をcoroutine開始より先に行う。さらに敵表示世代だけでは同じ敵の旧結果が次BETの帯を隠せるため、結果coroutine用の独立世代番号を追加し、最新BETの結果だけが帯を片づけるようにした。

attempt16でactive strike中に帯が欠ける問題を捕捉。修正中attempt17〜20は、テスト末尾のtimelineを伴わない単独`EngageStepRoutine`キャンセル試験にも実BET帯assertionが走って失敗した。失敗の原因を切り分け、BET timeline scenarioが存在する場合のみassertするようにしたattempt21で、隔離実BET回帰1 scenario、126接近画像、17spin summary、本編/隔離manifestをPassed。`py -3 tools/verify/run.py`はcompileと100万GハーネスPassed（投入448,164/払い出し502,697/機械割112.2%/不変条件違反なし）。

`attack-resolved-1280.png`ではマーキー帯がなく、`combat-reward-resumed-1280.png`で報酬表示が続くことを確認した。見えるGETと結果/説明文の重なりは残るため、画面全体の読みやすさ/最終美術の合格にはしていない。実マウス/タッチ、聴感、実機、配布ビルドも未確認。抽選/HP/敵/報酬/セーブ形式は変更せず、`saveDataTouched=false`。P2/P3/P4/P5は未完了であり、全体完了前のpushはしない。[レビュー](art/2026-10-16/COMBAT_BAND_RESULT_HANDOFF_REVIEW.md)

### 2026-10-16 実BETの状態遷移をspinごとに記録（dev 390）

P3へ進む前段として、実BETの回帰試験を状態/時刻の測定元にできるよう改修した。`AdventureEnemyReelTests`は各スピンを一意IDにし、BET/3停止/Evaluate後も次の敵へ切り替わるまで、主人公・敵の状態、contact、HP/払い出し、時刻をCSVへ記録する。最初の試行ではタイムライン保存をUnityTearDownへ置いたため、Enter/ExitPlayModeのドメイン切替後にファイルが残らなかった。試験本体の終わりで保存するよう直し、さらにSpin終了時に記録を止めてcontact/recoverを落としたため、次の敵初期化まで計測区間を維持するよう修正した。

`summarize_battle_timing.py`で17spinのCSVを集計、isolated `shop-qa`のEditMode 1件、126枚の接近比較、本編/隔離6対象SHA256をattempt15で確認。runnerにも集計JSONの生成検査を入れた。ゲーム本編/設定、抽選、HP/報酬、セーブ形式は変更なし。StopReelはfixtureが直接呼び、複数例でcaptureFramerate固定のため実入力のペーシングや聴感の評価値ではない。P3の完成ではなく、測定形式の検証段階。失敗版attempt11〜13を保持。[レビュー](art/2026-10-16/COMBAT_TIMING_REEL_REVIEW.md)

### 2026-10-16 剣攻撃の踏み込み照準を実BETで確認（dev 389）

剣のみ機能検証が不足していたため、隔離 `AdventureEnemyReelTests` に剣のとどめを通す実BET検査を追加。敵の準備/攻撃/Stop/Evaluateから攻撃前に正の距離を進み、contactコマンド時の先端Xが敵表示Rect中心Xへ2px以内に来ることを測る。剣と槍はともに0px。contactは武器ごとに1回で、剣敵撃破はcontactより後。各recover後のAdvance=0も確認。仕様/戦闘処理は変更せず検査だけを追加した。

`run_runtime_approach_qa.ps1` は本編と隔離コピーの対象ソース6ファイルSHA256一覧を保存し、不一致時は停止する。attempt10で126枚source-pose描画のゲートとEditMode 1シナリオがPassed。`py -3 tools/verify/run.py` はCore/Runtime/Testsコンパイル、100万GハーネスPassed。隔離専用productName=shop-qa、saveDataTouched=false。計測は横方向だけで、縦の命中/食い込み/最終美術/実機/聴感/配布ビルドを承認しない。画像原本、敵表、抽選/報酬/保存は変更なし。[レビュー](art/2026-10-16/HERO_SWORD_APPROACH_REEL_REVIEW.md)

### 2026-10-16 攻撃前の踏み込みを本編で有効化（dev 388）

本編 `hero_presentation_prototype.json` の接近設定を有効化し、最大600px/0.36秒を指定した。GameControllerは既に現在の敵Transformを渡していたため、接続コード/敵の高さ/敵配置は変更なし。候補ポーズ由来の高さ補正をsource poseに適用すると接点が崩れるため採用しなかった。

`py -3 tools/verify/run.py --compile` Passed。本番を使わない隔離Unityで126枚の比較を行い、水平接触、足元、低FPS単一contact、取消/割込みをPassed。実敵リールの槍攻撃前接近を含むEditModeシナリオ1件Passed。本編境界ガードも実施し、`saveDataTouched=false`。詳細と未承認事項は[レビュー](art/2026-10-16/HERO_ATTACK_APPROACH_INTEGRATION_REVIEW.md)。

これは限定した動作接続で、20敵/全7武器/最終美術の実装完了ではない。slime/goblinのみruntime、森狼preview-only、`productionIntegrated=false`。槍でスライムへcontactする絵が頭上寄りのため未承認。ダメージ/乱数/遭遇/報酬/セーブに変更なし。実機/URP/配布ビルド/音の聴感は未検証。コミット/push/公開なし。

### 2026-10-16 森狼の槍接触後復帰を低姿勢/標準姿勢で比較（dev 387）

`run_height_rule_comparison.py`を同じ候補・隔離Unityで2回実行し、`HERO_WOLF_RECOVERY=low/standard`を比較。各126枚、接触/foot-plane/低FPS/取消・割込み/アンカーのvalidationはPassed、敵別高さルールは同一だった。接触後の低姿勢画像は四足の胸帯へ向く槍の軸を保ち、標準画像は直立へ早く戻るため、QAの視覚候補は低姿勢を優先する。静止画像は歩行復帰の足滑りや支持足連続性を証明しない。fallbackのArt not found警告があったが、validation失敗はない。本編候補・接近・敵表・遭遇/抽選/報酬/セーブは変更せず、`approach.enabled=false`と`finalArtApproved=false`を維持。[比較レビュー](art/2026-10-16/WOLF_RECOVERY_STANDARD_LOW_COMPARE_REVIEW.md)

### 2026-10-14 戦闘強弱帯の可読性調整（dev 386）

dev 368の機械検査は通っていたが、隔離画像では長い反復文字が上のステージ札・敵HP表示と重なり、帯の主張が強かった。`ShowEngageBanners`を高さ28/文字13/幅0.98倍/傾き2度/速度36に調整し、上段をステージ内へ90px入れた。敵HPカードの下地alphaを0.85から0.97へ変更。下段の帯はキャラクターの背面を通し、元の流れる表現を維持した。

隔離コピーは本編`GameController.cs`とSHA256一致。`run_combat_intensity.py`が7状態・14枚・2解像度でPassed。上段のステージ札干渉とHPラベルの透過を目視修正したが、下段帯が足元を横切る演出は残す。コピー/色/上下一致、`saveDataTouched=false`。戦闘ロジック/抽選/報酬/保存は変更せず、最終美術/実機/聴感/配布ビルドも未承認。[レビュー](art/2026-10-14/COMBAT_INTENSITY_READABILITY_REVIEW.md)

### 2026-10-14 敵20種ロスター再検査（dev 385）

`run_catalog_guard.py`を読み取り専用で再実行。20一意ID、通常16/ボス4、既存6遭遇ID、`enemy_tables.json`整合SHA256、ランタイム遭遇表不変を確認した。artStatusはexisting 3 / preview-only 1 / planned 16で、`allTwentyPlayable=false`、`finalArtApproved=false`。これはロスター境界の検査で、敵の制作/本編遭遇接続ではない。セーブ/抽選/報酬/遭遇は不変。[レビュー](art/2026-10-14/ENEMY_ROSTER_REVALIDATION_REVIEW.md)

### 2026-10-14 敵3種・剣槍動作見本の隔離再描画（dev 384）

隔離`shop-qa`で`HeroPrototypeValidation.Run`を再実行。85静止画、主人公補助192/リール144/敵288フレーム、敵24ポーズ/12クリップ、主人公43ポーズ/20クリップ、剣槍と敵見本3を確認。低FPS接触、割込み取消、決着保持、停止、槍両手軸、武器別復帰、歩行位相をPassed。`productionIntegrated=false`、`audioListeningVerified=false`、`finalArtApproved=false`。森狼はpreview-only。本編遭遇/抽選/報酬/セーブ、実BET/実機/URP/配布ビルド/聴感は未確認。[レビュー](art/2026-10-14/ENEMY_THREE_MOTION_REFRESH_REVIEW.md)

### 2026-10-14 P2本編境界の再確認（dev 383）

`run_guard.py`の読み取り専用ゲートを再実行。主人公接近無効、runtime敵slime/goblinのみ、forest_wolf preview-only、既存6遭遇ID、20敵（通常16/ボス4）、剣/槍既存・他5武器planned、カタログruntime参照なしを再確認した。全11チェックPassed、`saveDataTouched=false`。本編データ/原画/runtimeは変更していない。本編統合・20敵/7武器の実装完了・最終美術の承認ではない。[レビュー](art/2026-10-14/PRODUCTION_BOUNDARY_REFRESH_REVIEW.md)

### 2026-10-10 P2本編境界再監査（dev 382）

`run_guard.py`を読み取り専用で再実行し、主人公接近無効、敵runtimeはslime/goblinのみ、森狼preview-only、武器7系統のexisting/planned境界、20敵normal16/boss4、既存6遭遇ID、武器カタログruntime参照なしを再確認。`saveDataTouched=false`、`productionIntegrated=false`、`allTwentyPlayable=false`、`allSevenPlayable=false`、`finalArtApproved=false`。本編データ・原画・runtimeは変更していない。[レビュー](art/2026-10-10/PRODUCTION_BOUNDARY_RERUN_REVIEW.md)

### 2026-10-10 EditMode隔離再検証（dev 381）

`tools/environment-qa/run.ps1 -Tests`を本番とは別の`%TEMP%/bbb-environment-c1-qa`で完走。EditModeは129件中123件Passed、失敗0、保留6（既知のIgnore）、`result="Skipped:Ignored"`。`editmode.xml`/`tests.log`を`tools/environment-qa/2026-10-11/v10-editmode-refresh/`へ保存した。回帰検証であり、`productionIntegrated=false`、`finalArtApproved=false`、実機/URP/配布ビルド/聴感/本編統合は未承認。セーブ/抽選/報酬/遭遇は不変。[レビュー](art/2026-10-10/EDITMODE_REFRESH_REVIEW.md)

### 2026-10-10 背景ソース・光影の隔離再実描画（dev 380）

本番Unityと分離した`%TEMP%/bbb-environment-c1-qa`で`AdventureEnvironmentValidation.Run`を再実行し、30地点/各3層、時間帯4、天候9、森12条件、両解像度、屋内天候ガードをPassed。森昼晴れ/夜雨、C-1ゲーム画面、継ぎ目前後を新しい出力へ保存し、夜雨の青い逆光と雨線、遺跡アーチ、手前植生の奥行きを目視した。ホスト日付跨ぎのため`tools/environment-qa/2026-10-11/v9-background-refresh/`に保存。これはソース/実描画の再確認で、`productionIntegrated=false`、`finalArtApproved=false`、URP/実機/配布ビルド/負荷/サウンド/原画承認は未完了。本編セーブ/抽選/報酬/遭遇は不変。[レビュー](art/2026-10-10/BACKGROUND_REFRESH_REVIEW.md)

### 2026-10-10 P2本編境界ガード（dev 379）

読み取り専用ガードで、主人公の本編接近無効、敵runtimeはslime/goblinのみ、森狼preview-only、武器7系統のexisting/planned境界、20敵のnormal16/boss4とartStatus、既存6遭遇ID、武器カタログのC#参照なしを再照合。`productionIntegrated=false`、`allTwentyPlayable=false`、`allSevenPlayable=false`、`finalArtApproved=false`を維持し、セーブ/抽選/報酬/遭遇は不変。原画やruntimeを追加していない。[レビュー](art/2026-10-10/PRODUCTION_BOUNDARY_GUARD_REVIEW.md)

### 2026-10-10 敵3種動作見本・剣槍の隔離再実描画（dev 378）

現行 `shop-qa` を隔離Unityで再実行し、85静止画、サリア補助192、リール144、敵288、24敵ポーズ/12クリップをPassed。低FPS接触、割込み取消、決着保持、槍両手軸、武器別復帰、歩行位相を再確認した。森狼接触とスライムへの槍攻撃を1280×720で目視し、C-1背景と紺金UIの可読性を確認。ホスト日付が翌日に跨いだため出力は`2026-10-11/v9-enemy-motion-refresh`へ保存した。見本の再描画であり、本編統合/聴感/URP/実機/配布ビルド/最終美術は未承認。[レビュー](art/2026-10-10/ENEMY_THREE_MOTION_REFRESH_REVIEW.md)

### 2026-10-10 敵・背景同場面証拠マトリクスガード（dev 377）

既存の隔離Unity結果だけを読み取り、敵3種×剣/槍の接触候補126枚、敵3種動作85枚、C-1背景30地点/森12条件、昼晴れ/夜雨の光影プローブを同じ証拠行列へ揃えた。両ゲーム解像度と1280×426の背景レイヤー源画像も検査し、各validation/接触/天候/セーブ不変をPassed。`productionIntegrated=false`、`finalArtApproved=false`の境界は維持し、原画・遭遇・本編設定は変更していない。コンパイル/配置/差分検査はPassed。`tools/verify/run.py --tests` は今回の再試行で結果を返さず停止したため、EditModeの正本は先行dev373の123/129を維持する。[レビュー](art/2026-10-10/SCENE_MATRIX_GUARD_REVIEW.md)

### 2026-10-10 背景・光影プローブ差分ガード（dev 376）

dev371の隔離Unity実画像からC-1/森昼晴れ/夜雨を読み取り、30地点・森12条件・屋内天候・セーブ不変を再照合。平均RGB差56.128で光影退化なしを確認した。これは機械差分ゲートで、URP/端末/GPU/配布ビルド/最終美術は未承認。[レビュー](art/2026-10-10/BACKGROUND_LIGHT_SHADOW_GUARD_REVIEW.md)。

### 2026-10-10 敵3種ソース/本編境界ガード（dev 375）

`enemy_presentation_prototype.json` のスライム/ゴブリン/森狼に各6モーションが揃うことを機械照合し、ランタイムは既存slime/goblinのみ、森狼preview-onlyを維持した。全3体の専用美術と本編統合は未承認。遭遇表・抽選・セーブは不変。[レビュー](art/2026-10-10/ENEMY_THREE_SOURCE_GUARD_REVIEW.md)。

### 2026-10-10 敵3種動作見本・剣槍接続再検証（dev 374）

現行隔離Unityを再実行し、リーフスライム/森のゴブリン/森狼の予兆・攻撃・被弾・決着を288連番・24ポーズ・12クリップで確認。接触1回、割込み取消、決着保持、停止、低FPS、槍両手軸、装備変更後の歩行位相をPassedとした。本編遭遇/抽選/セーブと最終美術は未承認。[レビュー](art/2026-10-10/ENEMY_THREE_MOTION_RERUN_REVIEW.md)。

### 2026-10-10 森狼・剣槍同一identity支持足/握りゲート（dev 373）

既存v1低槍候補を編集せず、重要ポーズと意図したループ重複、槍支持アンカー、接地値29〜36、握り座標、剣/槍カタログを読み取り専用で検査した。機械Passedだが、見た目のidentity/肩手接続、実機/URP/配布ビルド、最終美術は未承認。[レビュー](art/2026-10-10/WOLF_IDENTITY_SUPPORT_GUARD_REVIEW.md)。

### 2026-10-10 森狼・背景・剣槍同場面比較ゲート（dev 372）

本編JSONを直接候補にしたv9はQA専用アトラス不足で停止したため、失敗ログを残し、既存v1低槍候補でv10を再実行した。C-1背景上で森狼の剣ベースラインと槍の低い接近/接触/復帰を126枚・2解像度描画し、接触/復帰/キャンセル/割り込み/支持足/セーブ不変を機械Passedとした。本編接近は無効、最終美術は未承認。[レビュー](art/2026-10-10/WOLF_BACKGROUND_WEAPON_REVIEW.md)。

### 2026-10-10 背景30地点・光影ソース境界ゲート（dev 371）

`run.ps1`のUnityパスを現行Hubへ解決できるようにし、隔離Unityで30地点、C-1遠/中/近3層、森12条件（時間4/天候9）を再描画。屋内天候/継ぎ目/セーブ不変がPassedだった。光影のソースと統合境界を固定したが、URP/端末/GPU/配布ビルド/最終美術は未承認。背景アセット・セーブは不変。[レビュー](art/2026-10-10/BACKGROUND_SOURCE_GUARD_REVIEW.md)。

### 2026-10-10 装備外見7系統の設計ゲート（dev 370）

`weapon_visuals.json` を追加し、`game_config.json` の武器7種と主人公見本の剣/槍外見を対応づけた。既存剣/槍はアトラス範囲・握り座標・高さ一致、plannedの大槌/短剣/弓/杖/聖剣は専用美術未承認。`run_weapon_visual_guard.py`のC#参照0件、`allSevenPlayable=false`、`finalArtApproved=false`を確認。装備効果、抽選、セーブ、途中切替、本編表示は不変。[レビュー](art/2026-10-10/WEAPON_VISUAL_CATALOG_GUARD_REVIEW.md)。

### 2026-10-10 20敵カタログ/遭遇表の境界ゲート（dev 369）

`enemy_roster_p2.json` を企画の通常16/ボス4、既存6遭遇ID、順序とともに再検査し、`enemy_tables.json` のSHA256が整合記録から変わっていないことを確認した。`run_catalog_guard.py` は設計カタログの境界を固定する機械ゲートで、20体の描画・動作・遭遇・美術承認ではない。artStatusはexisting3 / preview-only1 / planned16、`allTwentyPlayable=false`を維持。本編抽選、報酬、セーブ、敵表示は不変。[レビュー](art/2026-10-10/ENEMY_ROSTER_CATALOG_GUARD_REVIEW.md)。

検証の初回EditModeは結果XMLが生成されない一時失敗だったが、起動したUnityプロセスを整理して再実行し、`123/129`でPassed。失敗を完了扱いにせず、最終結果のみ正本へ記録した。

### 2026-10-10 戦闘の強弱を帯の色と文で隔離検証（dev 368）

`EngageBandText` と `EngageBandColor` の既存対応を、抽選を回さない隔離UnityのPresentation QAで固定した。turn1、敵の攻撃、力を貯める、攻撃確定、次は大攻撃、ポーション、JUDGEの7状態を、同じ敵表示・同じseed・2解像度で14枚描画。`intensity.csv` にコピーとRGBAを、`validation.json` に7色一意・上下帯一致・セーブ不変を保存し、すべてPassed。スクリーンショットは戦闘の波が読める候補であり、敵/主人公の新原画や最終美術の承認ではない。実機の更新率・聴感・配布ビルド・20敵は未確認。本編の抽選/ダメージ/報酬/接近無効/セーブは変更なし。[レビュー](art/2026-10-10/COMBAT_INTENSITY_REVIEW.md)。

### 2026-10-10 森狼の透明復帰原画候補を却下（dev 367）

透明背景で復帰姿勢を再生成し、低姿勢・両手軸・支持足は得た。しかしbody-v2の長いツインテール/白リボンと画風からずれたためidentity不一致として却下。原本・全文プロンプト・SHA256・理由を保存しQAへは未配置。単発生成を重ねず、v4〜v7の機械候補を正本として保持し、次は既存アトラスの足運び比較と戦闘強弱へ進む。本編43ポーズ・接近無効・セーブ不変。

### 2026-10-10 森狼復帰候補の支持足アルファ計測（dev 366）

低い戻り候補と標準戻りの透明境界を読み取り専用で計測し、最下位アルファ行1166/1172（差6px）を保存した。画像境界はUnityの足接地や足滑りを直接証明しないため、美術採用と本編接続は保留。v6/v7の126描画検査、本編43ポーズ・接近無効・セーブは維持する。[計測](art/2026-10-08/WOLF_FOOTPLANE_MEASUREMENT.md)。

### 2026-10-10 森狼の標準/低い復帰を同画面比較（dev 365）

`HERO_WOLF_RECOVERY=low/standard` を同じQA候補・同じ場面で切替し、v7標準復帰も126描画の機械検査を通した。低い復帰は四足の高さ帯に連続し、標準は立ち上がりが強いという暫定目視判断を保存。RGB差分平均・アルファ同一性は読み取り専用測定で、画像編集なし。本編43ポーズ・接近無効・セーブは不変、支持足と最終美術は未合格。次は低い復帰の支持足を別原画化する。

### 2026-10-10 森狼の歩行復帰静止画を連番化（dev 364）

接触後0.18秒の復帰静止画をQA連番へ追加し、森狼の槍先が胸から外れて戻る場面を目視確認した。v6の126描画で横/縦接触・足元・低FPS・取消/割込み/contact1回passed。既存の低い戻り候補による比較で、支持足・実機/聴感・最終美術は未合格。本編43ポーズ・接近無効・セーブは不変。次は標準復帰と低い復帰を同画面で比較する。本番セーブ保持、コミット/push/公開なし。

### 2026-10-08 森狼の低い予備原画候補を却下（dev 363）

pose33用の新規透明スプライトを生成したが、低い構えと支持足は使える一方、両手が二手槍軸にならずbody-v2との画風もずれたため採用しなかった。原本・全文プロンプト・SHA256・理由を保存し、QAへは未配置。生成枚数を進捗に数えず、v4/v5の機械候補と本編43ポーズを維持する。次は既存body-v2縦帯の足運び比較か、両手軸を明示した別原画を再制作する。本番セーブ保持、コミット/push/公開なし。

### 2026-10-08 森狼の低い復帰ルートをQA比較（dev 362）

新原画を増やさず、既存の低い戻り候補を `HERO_WOLF_RECOVERY=low` で森狼へ割り当てるQA-only分岐を追加した。v5の隔離Unityで3敵×剣/槍114描画、接触/足元/低FPS/取消・割込み/contact1回を確認。環境変数を含むsource-manifestと連番を保存。本編43ポーズ・接近無効・セーブは不変。既存候補の機械接続であり、森狼の実画像歩行復帰・支持足・最終美術は未合格。次はpose33/34/35の実画像縦帯を別制作する。本番セーブ保持、コミット/push/公開なし。

### 2026-10-08 森狼の歩行復帰原画編集を却下（dev 361）

森狼の低い接触候補を基準に腕だけを戻す内蔵 image_gen 編集を試したが、胴体と脚まで立ち姿へ変わり低い復帰シルエットを保持できなかった。原本・全文プロンプト・却下理由を保存し、QA Resourceへは未コピー。v4接触候補と本編43ポーズ・接近無効は維持する。次はpose33/34/35の実画像縦帯を別々に制作し、支持足と歩行復帰が連続する候補だけを比較する。本番セーブ保持、コミット/push/公開なし。

### 2026-10-08 森狼専用の低い槍接触原画候補（dev 360）

森狼の上胸/肩へ向く低い槍接触原画を内蔵 image_gen で制作し、透明背景・足位置・髪と胴体を保持して候補化した。v4の隔離Unityで3敵×剣/槍の114描画へ接続し、横差/縦差0、足元、低FPS、取消・割込み、contact1回を確認。原本、全文プロンプト、台帳、候補設定、source-manifest、連番を保存。本編43ポーズ・接近無効は維持し、支持足・歩行復帰・最終美術は未合格。次は実画像の縦帯と歩行復帰を比較する。本番セーブ保持、コミット/push/公開なし。

### 2026-10-08 敵の高さ別姿勢ルールを隔離比較（dev 359）

低い槍の前後キーを敵の見かけ高さへ割り当てる候補を作った。スライムは低い3キー、ゴブリンは標準3キー、森狼は低い接触から標準復帰へ切り替え、隔離Unityで114描画とcontact1回・低FPS・取消/割込みを確認した。中心点の生値（スライム+42.552、ゴブリン-26.070、森狼+75.031）を保存し、下胴/胸/中心の接触アンカー後は3敵とも縦差0。アンカーはQA測定であり標準仕様ではない。Editorメモリ上のみの候補で、本編43ポーズ・接近無効を維持。生成原画、ルール台帳、連番、失敗、判断を[高さ別ルールレビュー](art/2026-10-08/ENEMY_HEIGHT_RULE_REVIEW.md)へ保存した。次は実画像の縦帯と歩行へ戻す足を調整する。本番セーブ保持、コミット/push/公開なし。

### 2026-10-08 攻防の後にGETを表示（dev 357、実装/Unity検証10-07）

- `IMPLEMENTED`: 報酬表示を攻撃・被弾・復帰中は待機し、終了後に再開。本編のrewardWaitForCombat=true。表示済み帯の時計も止め、BETの記憶と報酬計算を維持。
- `VERIFIED`: 隔離Unityで候補3件、本編設定2件Passed。各58 PNG、接触時のGET非表示と復帰後の8 GETを目視。4件の同時表示/停止/再開、非表示中BET、二重加算なし。コンパイル・配置・差分・FX構文成功。初回テスト引数不足を修正し失敗ログ保存。
- `ART NOT APPROVED`: 本編43ポーズ・接近無効を保持。新原画44ポーズ/低い槍は見本。支持足・低い突きの前後姿勢・敵別の選択・後退速度・画面全体の美術は未完了。[表示順の検証正本](art/2026-10-07/COMBAT_REWARD_ORDER_REVIEW.md)。本番セーブ保持、コミット/push/公開なし。次は低い槍の予備/戻りと敵別選択を進める。

### 2026-10-07 接近時間と低い槍突きの候補（dev 356）

- `CANDIDATE`: 0.36秒の予備移動中は歩行キーを表示し攻撃時計を停止、その後f3-4を再生。内蔵画像生成で低い接触原画1枚を追加し、槍がスライム本体へ届く描画を確認。本編はapproach無効、44ポーズ候補/低い接触とも未採用。
- `VERIFIED`: v4/v5各114描画、各1.5秒動画2本。接近中のcontact抑制/歩行キー/装備予約/動く敵/低FPS刻み/取消・復帰passed。v6実BET2件Passed、隔離設定復元/本編不変。コンパイル・配置・差分・FX構文検査成功。
- `ART NOT APPROVED`: 低い突きの前後姿勢、支持足、敵別の選択、戻り速度が未完成。実BETではGETと接触が重なる場面も残り、演出時間の調整が必要。原本/プロンプト/判断/再現は[予備移動と低い槍突き](art/2026-10-07/TIMED_APPROACH_LOW_THRUST_REVIEW.md)。本番セーブ保持、コミット/push/公開なし。

### 2026-10-07 剣・槍と敵3種の横方向の接触を検証（dev 355）

- `CANDIDATE`: 武器先端と敵の現在位置から踏み込み量を計算し、recover/取消/割込み/敵交替で戻す処理を追加。本編は `approach.enabled=false`。新原画44ポーズと森狼はQA見本のまま。抽選/ダメージ/報酬は変更なし。
- `VERIFIED`: v2で3敵×2武器の既存/候補を2解像度24枚。横差は剣362.641→0、槍350.684→0。足元y、動く標的、60/15/5fps刻み、contact1回、取消/復帰passed。v3実BET2件Passed、隔離設定復元/本編不変。コンパイル・配置・差分・FX viewer構文検査成功。
- `ART NOT APPROVED`: スライムに対して槍が高く、接触まで0.075秒の長距離移動も自然な足運びとは未判定。本編有効化は保留。v1の敵ID/透明度ミスと修正を含む正本は[接触距離レビュー](art/2026-10-07/APPROACH_REVIEW.md)。次は低い敵向け接触姿勢と予備移動、表示の優先度を調整。本番セーブ保持、コミット/push/公開なし。

### 2026-10-04 歩行と槍の体格・両手接続を整える（dev 354）

- `CANDIDATE`: 内蔵画像生成6原本を保存し、槍7姿勢へ。最新候補は44ポーズ/20クリップ、本編は43のまま。突きに中割りを追加し、contact時刻を変えず最大隣接握り距離59.789→39.340。本編未採用、支持足の美術は未合格。[槍レビューと再現手順](art/2026-10-04/SPEAR_CYCLE_REVIEW.md)。
- `VERIFIED`: 修正版v11で200描画・2.4秒動画2本、柄の範囲内の両手接続/固定長/歩行位相/接触後の装備変更passed。v12の実BET回帰2件Passed、候補設定を復元し本編SHA256不変。Core/Runtime/Testsコンパイル・配置検算成功。
- 次は剣/槍と敵3種を同場面で比較し、支持足・予兆・接触・決着をまとめて調整。低FPS/全武器/実機/聴感/最終美術/全20敵は未完了。本番セーブ保持、コミット/push/公開なし。全体の継続設定は維持。

### 2026-10-04 剣の復帰と敵20種の制作台帳を整備（dev 353）

- `CANDIDATE`: 剣の戻り原画1枚を修正し、28→29の握り移動85.264→66.239。次区間は17.967→26.988へ分散。前回候補との直接比較200描画・2秒動画2本、8姿勢/contact1回/復帰passed。本編未採用、支持足と槍接続は未完了。[戻りレビュー](art/2026-10-04/SWORD_RETURN_REVIEW.md)。
- `DESIGN`: 敵台帳を企画の通常16＋ボス4・既存6遭遇IDへ整合。旧案保存、共有ボス画像と専用美術を区別。ID/区分/企画対応検査passed。遭遇表SHA256不変、20敵完成ではない。[台帳整合](art/2026-10-04/ENEMY_ROSTER_RECONCILIATION.md)。
- Core/Runtime/Testsコンパイル・配置検算成功。実BET再試験は今回未実施（前回v2は2件Passed）。実機/聴感/最終美術未確認。本番セーブ保持、コミット/push/公開なし。次は剣の支持足、歩行→槍構えと敵3体見本をまとめて確認する。

### 2026-10-04 剣の構えから斬撃・復帰まで8姿勢を同系列へ（dev 352）

- `CANDIDATE`: 新規7原本＋前回readyで剣8姿勢を統一。原本・プロンプト・SHA256保存。入口/出口だけでは残る中盤の体格差へ対応し、振り抜きの剣先見切れも角度修正。本編未採用。
- `VERIFIED`: v6-sword-clearanceで200描画、旧/新各2秒無音動画、8姿勢通過・contact1回・idle復帰・握り/Texture/剣の下端を検査。候補を隔離へ一時設置した実BET回帰2件Passed、終了後設定復元。Core/Runtime/Testsコンパイル・配置検算成功。
- 正本: [剣8姿勢レビュー](art/2026-10-04/SWORD_CYCLE_REVIEW.md)。28→29の握り移動と足位置のずれが残り、最終美術は未合格。次は戻りの中間姿勢を改善し、歩行/槍接続とまとめて本編採用判断。本番セーブ保持、コミット/push/公開なし。

### 2026-10-04 歩行と剣の構えの体格・握りを合わせる候補（dev 351）

- `CANDIDATE`: 歩行原画から構え1枚を内蔵画像生成で制作。pose23だけの隔離差替えで、歩行→構えの握り移動が10.87→2.58（View単位）へ減少。本編未採用、振り上げ/復帰との体格差は残る。
- `VERIFIED`: v3-ready-matchで218枚、剣/槍各3秒無音動画。実Texture一致・8姿勢・武器接続・攻撃復帰passed。Core/Runtime/Testsコンパイル、配置検算成功。初回v2は描画キャッシュで比較静止画が更新されず無効、検品側を修正して再撮影。
- 正本: [構え接続レビュー](art/2026-10-04/WALK_READY_MATCH_REVIEW.md)。次は同体格の振り上げ入口/復帰端と歩行重心。実BET再試験・実機・聴感・動画リアルタイム視聴は未実施。本番セーブ保持、コミット/push/公開なし。

### 2026-10-04 歩行の接地と大股を局所修正（dev 350）

- `CANDIDATE`: 内蔵画像生成でキー5の後ろ足とキー7の前脚を修正。後ろ靴の下端は28px下がり、前靴の張り出しは138px縮小（固定画像領域の測定）。原本2枚・プロンプト・SHA256保存。本編未採用。
- `VERIFIED`: v1-foot-refinementで剣/槍の8姿勢→攻撃→復帰を216枚と各3秒無音動画へ保存。機械passed、変更姿勢/構えの抜粋目視、Core/Runtime/Testsコンパイル・配置検算成功。新規コードなし。
- 正本: [接地と歩幅のレビュー](art/2026-10-04/WALK_FOOT_REFINEMENT_REVIEW.md)。重心の上下差と構えとの体格差は未解決。次は骨盤/支持足の位置を揃える。実BET再試験・実機・聴感・動画リアルタイム視聴は未実施。本番セーブ保持、コミット/push/公開なし。

### 2026-10-04 歩行8姿勢の仮接続を剣・槍で検品（dev 349）

- `CANDIDATE`: 10月3日開始のdown/up単体制作6原本とプロンプトを保存。初稿2枚を除外し、4候補＋既存接地/通過を8姿勢へ。本編未採用。生成名と実際の支持脚が違う案は、検品順と理由を明記。
- `VERIFIED`: v8-eight-key-blockingで216枚、剣/槍各3秒無音動画。全8姿勢・握り座標・手レイヤー・攻撃後復帰の機械検査passed。Core/Runtime/Testsコンパイル、配置検算成功。原本/QAとコード7件のSHA256一致。
- `ART NOT APPROVED`: 後ろ足の浮き、左右歩幅、down/up上下差、構えとの体格差が残る。実BET再試験・実機・聴感・動画のリアルタイム視聴は未実施。正本: [8姿勢レビュー](art/2026-10-03/WALK_EIGHT_KEY_REVIEW.md)。次はキー5の接地とキー7の歩幅を修正。本番セーブ保持、コミット/push/公開なし。

### 2026-10-03 通過姿勢を片側ずつ制作し4キー接続を検品（dev 348）

- `CANDIDATE`: 内蔵画像生成で手前脚支持の単体通過姿勢を制作し、下半身だけの編集で奥脚支持へ変更。接地ペアと合わせた4キーを隔離で再生。本編歩行には未採用。
- `VERIFIED`: v7-walk-blockingは110枚（主要姿勢2解像度）、3秒無音動画。4キー全通過→構え→攻撃→idle復帰がpassed。原画/Unityで支持脚と浮く脚を目視。Core/Runtime/Testsコンパイル、配置検算成功。原本・プロンプト・SHA256保存。
- 正本: [通過姿勢と4キーのレビュー](art/2026-10-03/WALK_BLOCKING_REVIEW.md)。次はdown/upを1枚ずつ追加し、8姿勢の接地と連続動作を検品する。粗い4キー見本は最終美術合格ではない。本番セーブ保持、コミット/push/公開なし。

### 2026-10-03 歩行の左右接地を個別キーで検品（dev 347）

- `CANDIDATE`: 内蔵画像生成で接地ペア初稿→下半身修正→8コマ展開→passing試作の4原本を保存。下半身だけの修正で接地の左右脚を区別できたが、8コマ展開とpassingの支持脚は未合格。全て本編未採用。
- `VERIFIED`: 隔離Unityに個別キーの静止検品入口を追加。4キー×剣/槍＋構え参考を2解像度20枚で描画しpassed。前景の握り、脚の違い、足元を目視。Core/Runtime/Testsコンパイル・配置検算成功。ランタイムと本編ポーズJSONはdev346から変更なし。
- 正本: [左右接地の原本・失敗・次の手順](art/2026-10-03/WALK_KEYS_REVIEW.md)。次はpassingを片側1枚ずつ確定し、4キーが読めてからdown/upを追加する。本編歩行・最終美術・計画全体は未完了。本番セーブ保持、コミット/push/公開なし。

### 2026-10-03 剣の構え・復帰で刀身と握りを見せる（dev 346）

- `IMPLEMENTED`: 剣の待機/構え入口と復帰2コマに前景の手を追加。元PNGの小矩形を同じ座標で重ね、体→剣→手の描画順と-55度の角度で、頭から刀身だけが出る状態を修正。他ポーズと槍は従来順へ戻す。
- `VERIFIED`: 隔離Unityで既存/修正184枚、無音動画2本。手と柄の位置・描画順・切替時の非表示を検査。実BETの主人公/敵2シナリオPassed。Core/Runtime/Testsコンパイル、配置検算成功。正本: [握りの描画レビュー](art/2026-10-03/GRIP_LAYER_REVIEW.md)。
- `UNVERIFIED`: 歩行の左右脚/頭身差、動作全体の最終美術、全武器、20敵、光影、実機/聴感は未完了。歩行候補3案は未採用のまま。新規生成やPNG加工なし。本番セーブ保持、コミット/push/公開なし。

### 2026-10-03 歩行原画3案の比較と採用保留（dev 345）

- `CANDIDATE`: 内蔵画像生成で歩行3案を制作。原本・プロンプトを保存。v5は構えに近い体格と握り位置だが、左右の脚運びと刀身が頭へ重なる問題が残るため全案未採用。本編walk-v3を維持。
- `VERIFIED`: 隔離Unityの既存/候補、剣/槍、歩行→構え→接触→復帰を比較。208枚（主要姿勢は2解像度）、無音動画2本、握り座標を保存。Unity exit0、Core/Runtime/Testsコンパイル成功。比較の機械成功と美術合格を分離。
- 正本: [歩行レビューと次の手順](art/2026-10-03/WALK_REVIEW.md)。次は左右支持脚2枚の対を確定し、武器の携行角度と前後関係を詰める。本番セーブ保持、コミット/push/公開なし。計画全体は未完了。

### 2026-10-03 攻撃中の復帰予約と接触の保持（dev 344）

- `IMPLEMENTED`: 歩行/待機の復帰予約が実行中の攻撃の世代/contactを消さないよう修正。明示的な割込みは従来どおり取消する。
- `VERIFIED`: 隔離shop-qaで実BET/装備切替/接触保持のPlay Mode1件と敵の実BET回帰1件がPassed、2解像度54静止画の描画passed。Core/Runtime/Testsコンパイル、配置検算、fx同期成功。詳細は[本編サリア接続](HERO_GAMEPLAY_P2.md)と`tools/hero-gameplay-qa/2026-10-03/v1-contact-resume/`。
- `UNVERIFIED`: 連続動作の最終美術、20敵本編、全武器、光影、実機/聴感。生成は行わず既存原本を使用。本番セーブを保持し、この作業からのコミット/push/公開なし。

## 2026-09-29 20敵を仮絵で水増ししないためのロスター固定

本人の「エネミーの種類が少ない。とりあえず20種類欲しい」を、遭遇表の件数だけ増やす作業へ短絡させず、20体の役割と予兆を先に固定した。`enemy_roster_p2.json`はslime/goblin/batの既存素材、forest_wolfの見本、アート待ち16体を別状態で持つ。役割、バイオーム、強度、telegraph/contact/defeatの3拍子を揃えてから各敵の原画へ進む。

20体コンセプトシートの内蔵画像生成を試したが、HTTP 429 `usage_limit_reached`で画像が返らなかった。生成できなかったものを原本や本番スプライトと呼ばず、使用プロンプトと失敗を`docs/art/2026-09-29/enemy-roster-concept-prompt.txt`へ保存。JSONの20件/20一意IDを検査し、`enemy_tables.json`や本編の遭遇抽選は変更していない。次は利用可能になった時点で5体ずつ透明アトラスを生成し、各体を個別Unity QAへ通す。

## 2026-09-29 エンゲージの強弱を帯で読めるようにする

動作順とポーション分岐を実BETで通した後、エンゲージ帯が常に同じ青で流れるため、構えと危険度の差が画面から読み取りにくい点を直した。準備は青、敵攻撃は赤、主人公の構えは青金、ポーションは紫、次の大攻撃は暖色、Judgeは赤紫へ切り替え、PotionLargeの予約文も次のBETまで残す。キャラクター原画へ色を乗せず、Coreの抽選/HP/報酬は触っていない。

`tools/enemy-gameplay-qa/2026-09-29/v10-wave/`で実BET回帰を再通過し、PotionLarge直後の帯色と「次は大攻撃！」文を機械検査。1件Passed、2解像度静止画を保存。帯の段階は見えるようになったが、敵20種の固有演出、BGMの波、全武器、実機/聴感、最終美術は未確認。

## 2026-09-29 ポーションを3つの結果として検品する

Judgeのcontact順を固定した後、ポーション回転を同じ実BET経路で確認した。LoseはLIFEだけを回復、Smallは次の攻撃を大攻撃へ予約、Rareはルーレット後に討伐確定とする既存Core契約を、本編表示と同期させた。Smallの予約攻撃はサリアのcontactを1回受けてから敵hitへ進み、Rareの討伐確定は攻撃contactを出さずに決着することを確認した。

隔離Unity `tools/enemy-gameplay-qa/2026-09-29/v8-potion/`で、既存のHit/Guard/Dodge/Counter/Attack、剣/槍、剣のとどめ、Judge、Potion3分岐、説明枠の停止/再開/取消、敵交替を再通過。1件Passed。traceは大攻撃`pose=27 contacts=1 enemy=hit`、Rareポーション`hero=walk enemy=idle hp=0`を残した。fixtureは既に開いたTier2と敵HPを指定するが、抽選率・報酬・本番セーブは変更していない。実機/実入力/聴感/全20敵/最終美術は未確認。

## 2026-09-29 ジャッジの第一停止を「前触れ」に戻す

実BETのJudge勝利を追加すると、第一停止の`JudgeStopFx`が`EnemyHit`を先に呼び、サリアのcontactより前に敵だけが被弾状態へ進む失敗を再現した。第一停止は熱さの表示であって決着ではないため、敵を`ready`に保持し、第三停止後の`EngageStepRoutine`が武器別contactを受けてから勝利演出・決着を出す順に修正した。ジャッジの状態を次のBETへ残すため、試験fixtureでは`PendingTier2`消費済みを明示した。

隔離Unity `tools/enemy-gameplay-qa/2026-09-29/v6-judge/`で、既存の実BET5分岐、剣/槍、剣のとどめ、Judge勝利、説明枠の停止/再開/取消、敵交替を1シナリオで再通過。結果はPassed。traceはJudge第一停止の`enemy=ready`、接触後の`hero=attack-f3-4 pose=27 contacts=1 enemy=defeat`を残し、Judge/剣/槍の接触画像を2解像度で保存。`validation.json`の`heroContactBeforeEnemyHit`等はtrue。試験fixtureの抽選/役/HP注入、実機/実入力/聴感/全20敵/最終美術は未確認。本番セーブは使用していない。

## 2026-09-28 リールの第2停止で斬撃を出す順序を保持

GameControllerを再読すると、ベル時の斬撃は第3停止ではなく第2停止だった。既存順序を変えず、BET/第1停止ではポーズを保持する専用クリップとHeroReelPreviewを追加。長時間待機で勝手に攻撃が終わらず、武器予約は復帰まで保持する。重複停止/第3停止で二重攻撃しない、非ベルは歩行、取消後に遅いcontactを出さないことを検査。通常見本へ切り替えた際に保持が残らない処理も追加した。正本: [HERO_REEL_BRIDGE_P2.md](HERO_REEL_BRIDGE_P2.md)。本編未接続。focus/cast/guard等と装備再読込の全対応を埋めてから接続する。

## 2026-09-28 敵の予兆と、届いてからの被弾

9月27日の継続依頼に基づく定期作業。3敵×8ポーズを画像生成し、表示専用の敵時計と検品操作を追加。軽いスライム、長く構えるゴブリン、短く溜める森狼へ分けた。ゴブリン初稿は棍棒や耳がセルをまたいだので再生成で余白を確保。森狼は個別矩形で尾の切断を避け、PNG原本を保持した。

最初の実描画では、敵の踏み込み始めにサリアが反応し、しかも距離が遠かった。v2で接触をコマ内85%へ遅らせ、v3で移動距離を調整。プログラムの状態遷移が合格しても攻撃が届いて見えるとは限らない。攻撃の割込み後にcontactを出さない、決着後に勝手に復帰しない、停止を敵にも適用する検査を追加。正本: [ENEMY_PRESENTATION_P2.md](ENEMY_PRESENTATION_P2.md)。本編の抽選/命中/報酬には未接続。

## 2026-09-27 武器専用の構えと、しゃがみを拡大しない描画

本人「続きをお願い／何も言わなくてもずっと作業してください」。同一タスクの1時間ごとの継続実行を設定し、P2の歩行8/剣8/槍6コマを内蔵画像生成で制作。槍は後ろの握りと前の支えを別に記録して剛体の軸を合わせる。片手の剣ポーズへ槍を置くだけでは両手構えにならない。初稿は両手が重なり、修正版で離した。剣はセルをまたいだ初稿を修正し、原本と理由を残した。

姿勢ごとに不透明な高さで拡大率を変えると、しゃがみが巨大化する。続行版はアトラス単位で倍率を固定し、足元の補正と分離した。武器ごとのidle/attack/recoverも導入し、変更予約を復帰素材の選択より先に反映する。v7は自動検査成功でも槍の攻撃画像が復帰中だった。v8でcontactコマから撮影時刻を求め、撮影状態も検証するよう直してpassed。25静止画と144連番を保存。歩行位相と旧被弾原画との接続はまだ美術調整が必要。本編へは未接続。正本: [HERO_PRESENTATION_P2.md](HERO_PRESENTATION_P2.md)。

AI と作った過程の記録。**何を決めたか**と**なぜそう決めたか**を残す。
コードの変更内容は `git log` に入っているので、ここには書かない。

書く単位は「決定」。実装しただけのことは書かない。
決定が後で覆ったら、消さずに「覆した」と追記する。判断の経緯そのものが資料になる。

---

## 2026-09-27 新しいサリアを本編交換前の見本で検品する

後続の2026-09-27: 「つづきをおねがi」を受けP2へ進めた。詳細は [HERO_PRESENTATION_P2.md](HERO_PRESENTATION_P2.md)。新規4アトラスと専用Unity見本を作り、25静止画と144連番/12秒動画で検品。顔と衣装は既存サリアを参照し、武器を体から分ける。基準9ポーズ初稿はセル境界へ足/手がまたがったため画像生成で余白を修正。敵3体は生成結果の幅が不均等なので、等分せずJSONの個体矩形で読む。背景の色にじみに見えた部分はalpha=0のRGBだったため、画像の見かけだけで透過失敗と断定しない。PNGをPythonで修正せず原本を保持した。

時計の自動検査は通ったが、6枚の歩行の脚位相と中割り、槍の両手持ちは制作途中。そこで本編の素材を置換せず、BBBメニューから比較できる見本として残す。v1の敵名/動作名は背景へ直描きで読みにくかったためv2で紺金の札へ修正。データ検査合格と美術合格を分け、他AIが「本編実装済み」と誤認しないよう記録する。

同日「続きをお願い」で検品を再開。v5の再表示検査によりDontSaveオブジェクトがFindFirstObjectByTypeで見つからず二重生成される問題を検出。v6はResources.FindObjectsOfTypeAllから有効なシーン上の見本を探す方式へ修正。検品用EventSystemは専用ルートに所有させ、既存のものは保持する。保存を避けるフラグと検索APIの組合せも検査対象に含める。

## 2026-09-23〜27 冒険の「情報が読める土台」を先に仕上げる

継続依頼に沿いP1を実装。OP/冒険共通の紺金の会話、顔、文字送りSE、GETの描画階層、呪い4種の常設表示を先に整えた。大量の敵/スプライトを生成する前に、誰の発言・どの報酬・どの効果かが読める構造を作る。[ADVENTURE_PRESENTATION_P1.md](ADVENTURE_PRESENTATION_P1.md)がコード/素材/再制作仕様/次工程の正本。

生成PNGの最小metaがCubemap扱いになりTexture2Dをロードできなかった。Importerだけでなく既存metaも明示して修正。UiSkin.ButtonのImageはrootにないためtargetGraphicを使う。EditModeではAwakeが自動で呼ばれず白い主人公が出たので検証側を初期化した。共有作業でCoreの型が増えた際は、QAコピーのRuntimeだけ同期してコンパイルに失敗し、Core/Dataも同時に揃えた。

実動作テスト初期版の「GETが1件」「数字が入場途中」は、EditModeランナー内で実時間/実フレームが十分進む前の判定だった。固定yield回数からTime.time/Time.frameCountと組生成を待つ方式へ変更し、製品のグループ処理を誤って直すことを避けた。別途、呪い説明を閉じる際にhoverIdも消し、Esc/レバーのCloseModalsへ接続。OPの有無を毎フレームFindする処理も参照保持へ変更した。

2026-09-26に32枚のUnity実描画とPlay Mode連続シナリオが成功。コンパイル/配置検算も通過。2026-09-27に生成4アトラスのSHA256、再制作プロンプト、実装と未確認の境界を整理。実機・聴感・配布ビルド・OP全再開経路は未検証。20敵・新サリア・武器外見まで実装したとは扱わず、次は森/3敵/2武器の見本へ進む。

9月27日の最終確認では、通常の帰還だけでなくセーブリセットでマシン自体を交換する経路にも着目。HUDが古いマシンを保持しないようBindMachineを追加し、再作成後の空表示もPlay Mode検査へ追加して成功。お知らせdev 327。再利用オブジェクトは「値が空になる」と「参照先が交換される」の両方を確認する。

## 2026-09-23 冒険の改良を、他AIが実装できる企画へ

本人は戦闘の波、敵20種、顔付き会話、GETの重なり、主人公のスプライトと接続、武器外見、光と影、呪いの常設表示を企画するよう依頼。続けて、他のAIも「どう行えばかっこよく改善できるか」分かる形を指定した。企画の正本を [ADVENTURE_REDESIGN_PLAN_2026-09-23.md](ADVENTURE_REDESIGN_PLAN_2026-09-23.md) とし、要望R01〜R12、変更先、20体台帳、素材契約、工程P0〜P5、検証、担当AIへの指示テンプレートをまとめた。ゲーム機能は未実装。

現状は敵テーブル6件でも描画typeが3系統、OPの全文表示と冒険の文字送りが別実装、GETは会話との高さ回避があるものの描画ルートが異なると確認。原因は実行再現前なので断定しない。20体は既存を含む通常16＋ボス4の提案とし、ボスも専用シルエットと動作を持たせる。戦闘演出の強弱と確率・遭遇分布の変更を分け、派手な演出で勝敗を変えない方針を明記した。

先に共通会話/通知と呪いHUDを整え、森・3敵・2武器の見本でスプライトの基準点や武器の握り位置、描画方式を固めてから量産する案。現背景はRawImageなので、Light2Dを置くだけの改良にせず、専用2D描画をRenderTextureへ合成する方式と低負荷案を比較する。OPは本人が説明を削った29行を維持し、長い初稿へ戻さない。原文はMEMO、現在地はPROJECT_STATE、経緯はAI_HANDOFF_HISTORYへ記録。今回は文書と企画のお知らせdev 317のみで、画像生成・Unity動作/性能/聴感検証は行っていない。

文書検算では20敵（通常16/ボス4）、既存6IDの一致、12要望、6工程、7武器、4呪い、OP8場面29行、正本へのリンク、お知らせJSONと番号重複、差分空白を確認。初回に `BACKGROUND_ART_DIRECTION.md` の不在を検出したため、存在するdevlog/PROJECT_STATEへ参照を修正し、古い案内にも不在と再確認事項を明記した。静的検算は再実行して成功。文書検証をゲームの動作検証とは扱わない。

## 2026-09-23 設定画面と、言われる前に揃えるUI品質

本人は設定画面の紫色・縦長のつまみ・単色の大きな面に対して、白い城塞と紺/金の参考画像へ改善するよう指定。「今後他の箇所のUIでもこのように言わなくても２枚目の質になるよう」と継続要件も明示した。共通基準を `AZURE_UI_QUALITY_STANDARD.md` にし、AGENTS.md/CLAUDE.mdから必読として案内。既存画面を無差別に変えるのではなく、今後作成・改修する対象へ採用済み画風と完成検証を適用する。

背景と白い面は採用済み城塞/カードを再利用し、紋章入りの縦ナビだけ内蔵画像生成で制作。設定値と操作は生UIで維持。ON/OFFは文字・色・位置、スライダーは44pxの操作領域と固定寸法の宝石を分けた。つまみの縦伸びはSlider.UpdateVisualsによるアンカー再設定が原因で、子自身ではなく親HandleAreaの高さを固定すると解消した。

v1は独自GraphicのCanvasRenderer不足で描画に失敗。v2でタイトルの削除説明の行高不足、150%字幕の閉じかぎ括弧だけの折返しを発見。説明領域を広げ、字幕は意味の切れ目で改行。タイトル960幅から設定1170幅を開く点もSafeRoot基準の縮小で対応した。v3の隔離EditModeではTime.timeと確認期限の初期値がともに0のため、既存の削除処理へ進んで失敗。本番には触れていない。正の確認期限を必要にするガードをタイトルと冒険へ追加し、最終検査は第1確認までとした。

v4は操作検査に合格したが、冒険側AUTO条件が古いフラット緑ボタンに戻り、文字が暗いと実描画で判明。3行の共通スイッチへ統一し、状態更新元も共通RefreshSwitchへ変更。入口を模倣した見本だけでなく、実TitleScreen/GameControllerを構築する必要があった。仕様・全プロンプト・版別QAの読み方は `AZURE_SETTINGS_DESIGN.md`。実機タッチ・配布ビルド・聴感は未検証。

最終v5-finalは12状態×2解像度=24枚、passed=true。Core/Runtime/Testsコンパイルと配置検算、差分空白検査も成功。AUTO条件のビット保存、タイトル/冒険の第1削除確認、設定中のBET遮断を検証した。お知らせdev 315。OS実キー送信・実機タッチ・配布ビルド・聴感は未検証。

## 2026-09-22 元気なサリアと装備画面

本人は添付の紺・金の装備UIを希望し、既存フォルダの「元気な子」の立ち絵を複数使いたいと指定。笑顔で手を差し出す姿、ピース、肩に剣、飛び出す姿、手を上げる姿の5種類を目視で選定。原PNGのアルファと縦横比を保持して内蔵し、左右ボタンで循環する。装備選択やページが姿の変更でリセットされないよう、表示更新を独立させた。

生成を担当するのは月夜の城塞背景と金の翼剣パネル。画面の数値、ボタン、一覧と効果比較は既存コードへ接続。見本に描かれた未実装のスキル/覚醒は追加しない。街の装備画面からもステータスへ行って戻れるようにし、冒険側のコールバックも維持した。

v1の検証は装備・解除・売却・まとめ売り・所持上限・工房品保護・5姿・ステータス復帰が通った。実描画で、手を上げる姿と肩の剣が見出し付近にかかり、詳細の単色面が金枠を覆うと判明。姿ごとの位置/倍率を調整し、詳細用の空きパネルを別生成して装飾を保つ。多数効果にはスクロールの案内も追加。正本・全プロンプト・素材対応表: `AZURE_EQUIP_DESIGN.md`。端末タッチ・配布ビルド・聴感は未検証。

v2の長い装備名と多数効果を目視し、唐草に文字が近づく問題を発見。名前の幅204、比較・効果の幅210へ調整した。v3-finalは14状態×2解像度=28枚でpassed=true。Core/Runtime/Testsコンパイルと配置検算も成功。実セーブは書かず、隔離コピーの仮データで検査した。お知らせdev 314に登録。

## 2026-09-22 宇宙のステータス強化

本人は参考画像の三列カードを希望し、背景だけは宇宙と指定。金枠・白い中央面・ライフ/テクニック/ラックの構造を採用し、星雲・惑星・金の星座線を新規生成した。金枠と3紋章も別PNGで生成。効果・ポイント・上限・費用は既存の StatsDirector / JSON を使用。画像内の例示値をセーブへ書き込まない。

ショップと冒険中で同じ StatsScreen を使用するため、戻る文言は「冒険へ」ではなく「戻る」。振り直しに費用確認を追加し、確定時の残高・割当・費用の再確認を行う。キャンセルで消費しない。確認状態を画面デザインの一部として扱った。

最初のUnity実描画では、日本語明朝の行高が30pxの聖域見出しに収まらず文字が出なかった。また見出し領域同士の3px重複を機械検査で発見。行高と間隔を再配分して再描画する手順を残した。詳細・全生成プロンプト・QA条件は `CELESTIAL_STATS_DESIGN.md`。検証結果は版別 validation.json を参照。端末タッチ・配布ビルドは未検証。

最終版 v8-final: 3能力加算、ポイント不足、上限、6桁残高、有料/無料の振り直し、キャンセル、確認時残高変更、ショップ入口と復帰、閉じるを検証し passed=true。1280×720と2556×1179で18枚を保存。Core/Runtime/Testsコンパイル成功、配置検算も通過。目視で項目名と数値を分け、金枠にかからない余白と要約の意味に沿う改行へ修正した。

## 2026-09-22 制作履歴を他のAIとnoteへ引き継ぐ

### 決定: 会話の要約ではなく、事実の種類を分けた正本を残す

本人から「過去の内容も全部」「日付も内容も色んな情報を残して」「他のAIエージェントでもわかるように」と依頼された。会話に正確な日時が残っていない依頼は推測で日付を付けず、「会話上の順序（日時不明）」と記録する。ユーザー要望、実装済み、検証済み、未検証、添付画像の参照をラベルで分けた。

正本は `docs/AI_HANDOFF_HISTORY.md`。noteへ編集しやすい整理版は `docs/note/AI_CHANGELOG_FOR_NOTE.md`。本人の原文は `docs/note/MEMO.md`、記事へ入れる前の材料は `docs/note/MATERIAL.md`。既存のnote第3稿は壊さず、次稿で統合する。

### 決定: 添付画像は視線・面・雰囲気の参考にし、ゲームの数値や文言を仕様にしない

マップとショップの添付画像には、画面の目的、色、余白、三列構造、装飾、視線の流れがある。一方、画像内の残高、商品数、地点名、ボタン文言はデザイン例であり、`game_config.json` と実際のウォレットへ接続する。生成画像へ文字やUIを焼き込まず、Unity uGUIで重ねる。

### 検証: 2026-09-21〜22のショップ一覧

大きな2列カード → 1列縦スクロール → 32px行のコンパクト一覧という順に変更した。本人の「みずらいもっと１０行くらい見れるようにしたい」を受け、9点は全件、19点の隔離データは10行を表示する設計へ変更。`AzureShopValidation.Run` の `tools/azure-shop-qa/2026-09-21/v8-compact/validation.json` は、購入、キャンセル、確認時再判定、補給、10行、19点、ホイール、ドラッグ、キーボード追従、カテゴリ、上限、6桁、長い名前、ステータス、閉じるを `passed:true` で記録。`docs/check_layout.py` は重なり・はみ出しなし。

### 失敗から学んだこと: 画像だけでは再現できない

ショップの生成素材は、外側に背景色が残った金枠を一度不採用にした。採用素材でも、2列カードは美しくても一覧性が低かった。画像生成、uGUIの状態管理、操作検証、実描画を別々の証拠として残す必要がある。

---

## 2026-09-07 ブラウザ版から Unity へ移す

### 決定: コードは捨て、データと仕様だけ引き継ぐ
ブラウザ版は JS 5,766 行。うち移植価値があるのは抽選・滑り制御・エンゲージの約 1,000 行。
DOM 描画と Web Audio の合成音は Unity では別の手段があるので捨てた。
確率テーブルとリール配列は JSON に変換して持ち込んだ（`tools/convert_to_json.js`）。

### 決定: Unity 6.3 LTS + Universal 2D（URP）
2D 標準で、後から Light2D やポストプロセスを足せる。Built-in だと後で移行が要る。

### 決定: 主人公はまおちではなく別キャラ
まおちは広告塔（X アカウント）に専念させる。ゲームの主人公は別に立てる。

### 決定: エンジン部分を Unity 非依存の C# にする
`BBB.Core` は MonoBehaviour を使わない。理由は、確率と制御を単体テストと
シミュレーションで検証したいから。実際この判断が後で効いた（下記の検証はすべて Core を直接回している）。

---

## 2026-09-08 リール制御を作り直す

### 決定: 先読み制御にする
当初はブラウザ版と同じ「スコア最大の停止位置を選ぶ」方式だった。
1,104,000 パターン（23フラグ × 押し順6通り × 押し位置20³）を総当たりしたところ、
ハズレなのに役が揃うケースが 340 件見つかった。

そこで「残りリールがどこで押されても・どの順で押されても詰まない候補だけ選ぶ」方式に変えた。
状態を「各リールの上段コマ番号」で表してフラグごとにメモ化（21³ 状態）。
最初の実装は総当たりで 10 分以上かかったが、メモ化で 6 秒になった。

### 決定: ベル・リプレイは任意ライン、2ライン同時成立は禁止
サブフラグ A/B/C ごとに成立ラインを限定していると、配列の制約が厳しくなりすぎて
変則押しで取りこぼしが出る。A/B/C は抽選の重みだけに使い、どのラインで揃ってもよいことにした。
代わりに 2 ライン同時に揃う停止形は制御で避ける（払い出しが 2 倍になるのを防ぐ）。

### 決定: 左リール [14]CHERRY ↔ [15]REPLAY を入れ替え
上記の変更でも、変則押しでベル・リプレイが 5% 取りこぼれた。原因は左リールの
チェリー配置。非チェリー時は左枠内にチェリーを置けないため、左の選択肢が減る。

1 リール内の 2 コマ入れ替えを全探索したところ、全役・全押し順で 100% になる配列が
2 つ見つかった。うち「[14]↔[15]」を採用。

### 決定: CHANCE_D（中段 RP/RP/★ のチャンス目）を廃止
配列を変えても取りこぼしが残った一因。停止形を持たせず、リーチ目扱いにした。

### 決定: ライン番号は「0=上段, 1=中段, 2=下段」
ブラウザ版はコメントとコードが食い違っていた（コメントは中段、コードは上段）。
コメント側を正とした。

### 決定: 始動ウェイトは 2.05 秒。リールは即回転
実機は 4.1 秒だが、遊んでいて長い。半分にした。
**当初はウェイト中リールを止めていたが、本人の指摘で「回転はさせて停止だけ禁止」に変えた。**
実機と同じ挙動で、待たされている感じが減る。

### 決定: エンゲージは案B「潜伏当否型」
4 案（HP削り / 潜伏当否 / 継続ゾーン / ボス・レア敵）から選んだ。
1G目=敵の色、2G目=セリフ、3G目=停止音で段階的に示唆する。
案A（HP削り）はボーナス中に回す予定。

### 決定: 1〜2G 目は敵が死なない
ベルが揃っても敵を消さない。決着は 3G 目終了時の判定だけ。
「揃ったのに死なない」ではなく「まだ判定していない」と見せるため、
ヒットと砂煙だけにして、潰れる演出は 3G 目に取っておく。

### 決定: 敵は前兆 3G を経てから出る
唐突に出るのをやめた。当選G から 3G かけて、画面が暗くなり、
右端から影が近づき、キャラが足を止める。

---

## 2026-09-09 AT・冒険・ショップ（別 PC で実装）

### 決定: AT は候補5「ゾーン型」
AT 当選 → 洞窟を見つける → 洞窟内で AT。番長（押し順ベルで枚数）と
モンハン（HP を削って討伐）の融合。討伐で G 数上乗せ。

### 決定: すべての確率はテーブル（game_config.json）で持つ
コードに確率を直書きしない。新しい演出を足すときは必ず対応するテーブルを作る。
本人の指示。後から調整するときにコードを触らずに済む。

### 決定: 持ち越しボーナスの引き込みを 20 コマにする
「成立中なのに揃えられない」という指摘が起点。4 コマ引き込みで実測したら
BB_A が 2%/G しか揃わなかった。`bonusPullInSlip` で実機どおりに戻せる。

---

## 2026-09-10 技術介入・通貨・スプライト

### 決定: Lv / ソウル / エンバーの役割を分ける
- Lv … ベースステータス
- ソウル … スキル・バフ・装備の改造
- エンバー … ライフ・松明・満腹度・装備の購入（自分の状態を整える）

**この整理は本人が最初から持っていたが、実装が追いついていなかった。**
Lv は貯まるだけで何にも効いておらず、エンバーは存在すらしていなかった。
「なぜ分からないのか」と言われたのは、記録だけ見て実装を見ていなかったため。

### 決定: 技術介入は 3 種すべて入れる
ビタ押し・2コマ目押し・ミッションフラグ。対象は実機経験者も初心者も。
オート中は出さない。失敗してもマイナスは無く、難易度で報酬が変わる。

### 決定: 制御の滑りで取れないゲームは課題を出さない
最初の実装では、狙って押しても成功率が 75% しかなかった。
残り 25% は「制御が滑らせたせい」で、腕の問題ではない。

そこでレバーオン時に「その狙い位置で押したら成功するか」を先に確かめ、
無理なら課題自体を出さないことにした。結果は 100%（狙って押した場合）と
50%（適当に押した場合）。失敗の理由が腕だけになった。

### 決定: 補給（松明・路銀）の支払いをソウルからエンバーへ
役割分担に合わせた。あわせてエンバーの入手経路を作った
（討伐・逃走・AT バトル・章クリア・初訪問・ボーナス終了・宝箱）。
それまでエンバーは技術介入でしか手に入らず、初期値も 0 だった。

### 決定: 主人公のドット絵は 192x192
表示が 206px なので、これ以上ドットを増やしても画面で潰れる。ここが効く上限。
当初 96x72 で作ったが粗すぎた。

### 決定: 生成は ComfyUI、ドット化は Python
ComfyUI 単体では「一貫したキャラの多ポーズスプライトシート」は作れない。
コマ間で髪の房や剣の形が変わり、ドット絵指定してもピクセル格子に乗らない。

そこで役割を分けた。ComfyUI は 1 枚ずつ高品質な絵を出す係。
背景除去・身長合わせ・減色・ドット化・シート化は Python でやる。
ポーズは OpenPose 骨格（自前生成）で固定し、キャラは IPAdapter で設定画に寄せる。

### 未決
- 生成スプライトを採用するか、手描きドット絵で行くか

**覆した**: 「Lv が上げるベースステータスの中身」は 09-10 中に決着していた。
ライフ / テクニック / ラックの 3 系統で、ショップ画面から振る。未決欄の書き漏らし。

---

## 2026-09-10 主人公の HP

### 決定: 案A（HP削り）はやめ、ボーナス中は HP が回復する場にする
当初は「ボーナス中に敵の HP を削る」つもりだった（09-08 に案A として保留していたもの）。
本人の判断で逆にした。ボーナスは削る場ではなく、通常時に減ったぶんを取り返す場にする。
ベルが揃ったときに一定確率で回復する。

### 決定: HP が松明を置き換える。資源は 1 本にまとめる
松明（本数）と HP（バー）を別々に持つと、通常時に管理するものが 3 つ（エンバー・松明・HP）になる。
HP を「あと何G歩けるか」そのものにして、松明は廃止した。
ショップで買うのは回復薬で、1 個買うと HP が 1 個ぶん回復する。

内部は松明の持ち方（個数 + 使いかけの残り）をそのまま使っている。
見た目は 1 本のバーだが、ショップで買う単位が要るため。
1G で 1 減るので、合計値がそのまま残りG数になる。**この対応があるので過去の収支検証は生きている。**

### 決定: HP0 は「力尽きた」扱い。章の最初へ戻る
それまで松明切れは進行を残して帰還、エンバー切れだけが力尽き、と罰が 2 段階だった。
HP にした以上 0 は死。エンバー切れと同じ扱いに寄せた。

### 決定: UI の枠とアイコンを画像にする。板は紺、文字は白のまま
本人が ChatGPT で出した UI シート（白×金×紺）を使う。タイトルが空と城の世界になったのに、
本編だけ黒鉄のままで遷移すると世界が変わって見えていた。

シートには白（クリーム）の板もあるが、採用したのは紺の板だけ。
白い板にすると全画面の文字色を黒へ反転する必要があり、変更が UI 全体に広がる。
紺なら既存の白文字がそのまま読めるので、`UiSkin` の中だけで差し替えが済む。
白い板は切り出して置いてあるので、画面ごとに文字色を面倒みられるようになったら使う。

縁の幅は `.meta` ではなくコード（`UiSkin.FrameBorders`）に持たせた。
別 PC で pull したとき Unity の取り込み設定に左右されず、同じ見え方になるため。

### 決定: 画面の配置はコードの定数ではなく JSON（ui_layout.json）に持つ
枠を絵に替えたら配置の粗が一気に見えた（金縁が 15 個並ぶ、飾りが小さいボタンを食う）。
直すたびに Unity を開いて Play するのは重いので、ブラウザの配置エディタで動かして保存し、
Unity は次の Play で JSON を読む形にした。ファイルが無ければコードの既定値なので、消せば元に戻る。
枠の絵の選択（絵 / 手続き / どの絵か）も同じ JSON に持たせ、要素ごとに切り替えられるようにした。

**残している制約**: リール窓の大きさは図柄に合わせた固定値、表示域（背景）はステージ札に付いて動く。
どちらもコードの定数が他の計算に使われているため。

### 決定: 力尽きたら HP は初期値まで戻す
戻さないと HP0 のまま街に着き、回復薬を買うエンバーが無いと二度と出られない。
死亡処理の中で戻すようにした。**罰を厳しくしたときは、詰む経路が無いかを併せて見る。**

---

## 2026-09-10〜11 販売 note（制作過程の記事）

記事本体は `docs/note/`。案件の現在地とタスクは外部知能 `projects/note-bbb.md`。ここには決定だけ。

### 決定: 構造は「仕組み」+「失敗の全開示」。読者は非エンジニア。980〜1,500円
5案（時系列ドキュメンタリー / 運用マニュアル / 失敗カタログ / 連載 / 混合）から本人が選択。
「AIでゲーム作ってみた」は飽和しているので、実物（指示書・記憶ファイル・失敗記録）を主役にする。
公開はゲーム完成と同時。それまで材料を貯める。

### 決定: 記録は devlog に一本化。note 側は割り当て表と本人メモだけ持つ
`docs/note/MATERIAL.md` に決定や数字を書き写さない。記事がどの材料をどこで使ったかの対応表に留める。
本人の言葉は `docs/note/MEMO.md` に原文のまま置き、AI は言い換えない。

### 決定: 数字は「いつ・どの条件で測ったか」つきでしか記事に出さない
機械割 163.7% と 129.7% の食い違いは条件差ではなく測った時点の差だった（あいだに AT 調整）。
記事には 2026-09-09 の 200万G 実測（設定1・ナビ従 132.6% / 順押し 107.7%）を日付つきで採用。
20万G だと 128.8〜134.1% に揺れた件は、そのまま「何回まわせば足りるのか」として本文に使った。

### 決定: 作業時間は本人の実感値で書く。今から計測はしない
平日は仕事の合間の1日2時間ほど。105日のうち約2ヶ月止まっていたので、実際に触ったのは約50日。
費用は記録が無いので「測っていない」と本文に明記。

### 覆した: 「使っている AI のモデルは5月から変えていない」
AI が推測で断定して書いた。本人のメモ「ちょくちょくアップデートが入るので、最新モデルで
やりたいことができるのがいい」で覆った。「同じ更新を受けながら3ヶ月止まっていた」に書き換え、
仕組みは AI の改善を受け取るためのもの、という位置づけにした。

---

## 2026-09-11 タイトルの窓とお知らせ

### 決定: 設定・お知らせの窓はクリーム地（panel_cream_sm）+ 紺のタブ（pill_navy_sm）
紺の板（panel_navy）は隅の飾りが大きく、題が隠れて読めなかった。frames_V2 の
panel_cream_tab と同じ組みを、伸びる板とピルで組んで作る。クリーム地なので文字は紺（#2b2f45）。

### 決定: お知らせには「直した内容」を出す。修正のたびに news.txt を更新する
`Resources/Data/news.txt` を日付ごとに追記する。プレイヤー向けの言葉で書き、コミット名は写さない。
更新を忘れると窓が古いままになるので、タイトルに触る修正は news.txt もセットで直す。

### 決定: 街の画面は GPT-6 が組んだ版を採用。Claude 版は捨てる
Claude 版は枠を全部に付け、文字を全部中央揃えにし、数値を 1 行の文章に埋めていた。GPT-6 版は
枠を押せる場所と主役の板だけにし、数値を「アイコン + 小見出し + 太い値」の札にし、主ボタンを桃 1 つにした。
決め手は確かめ方の差: Claude は HTML の近似とコンパイルで「反映した」と言い、GPT-6 は実際の uGUI を
batchmode で PNG に描いてから納めた。差分表は `game-design` スキル §8.2、プロジェクト側は `docs/ui_rules.md` 9・10。

### 決定: 画面を組んだら実機描画の PNG を見るまで完了にしない
`Assets/Editor/MapUiValidation.cs` の型（分離 batchmode・2 解像度・タッチ 44・validation.json）を以後の画面でも使う。

---

## 2026-09-12 お知らせの形式と冒険画面の幅

### 決定: お知らせは「日付・題」の一覧にし、押すと中身を出す。V1 で窓ごと消す
`Resources/Data/notices.json` に日付・題・中身で足していく（新しいものを先頭に）。開発中の遊びなので、
正式版（V1）になったら窓と JSON を消す。news.txt はこの形式に置き換わったので、不要になった。

### 決定: 冒険画面は iPhone 幅（1170×540）で組む。左の表示器は LIFE / EMBER / PAYOUT の順
本人がモックを見て「表示域をもっと広く」を選んだ。STOP の帯までリールを下げ、設定・グラフは右下の隅のアイコン。
LIFE は本人の指示で一番上に。16:9 の画面では舞台ごと 0.82 倍に縮む（切らない）。

### 覆した: ボーナス中のベルを 11 / 3 / 8 枚にしたら REG が終わらなくなった
純増でボーナスを終える型なので、順押しだと REG の期待値が投入を下回り終わらない（下の検証の記録）。
候補「外しも 8 枚」「終了条件を払い出し合計に」「RB のベル率を上げる」「G 数管理」を実測つきで出した。

### 決定: ボーナスは G 数で終わる（BIG 60G / REG 30G）。規定枚数に届かなくてよい
本人「届かなくていいよ。取り切ったら終了で、ゲーム数にしよう」。規定枚数（純増）に先に届けばそこで終わり、
届かなくても G 数を使い切れば終わる（擬似ボーナスの型）。G 数は `bonusGames`（JSON）。
実測（冒険なし・300 回・設定1）: BIG 59G で純増 +271（順押し +133）/ REG 30G で +23（順押し −12）。
設定5 の REG は −27。REG のベル率（36.6% / 設定5 は 21%）を上げるかどうかは別途。
→ 更新（09-14、やること棚 t04）: RB 表のベルを 65% に（全設定同じ）。純増は規定 90 枚が上限なので +100 には届かず +88。+100 前後にするなら payouts.REG（規定枚数）を 110 前後に上げる（未決）。

### 決定: 装備の枠は 8 つ（頭 / 体 / 手 / 足 / 武器 / アクセ 1〜3）。効果にステータス +n を足す
本人「ステータスアップの装備アイテムが欲しい」「装備できる箇所は頭、体、手、足、武器、アクセ 1.2.3」。
品の種類とは別に「着ける枠」を持ち、アクセだけ 3 枠。空き枠が無ければ一番弱い品と入れ替える。
ステータス効果（statLife / statTechnique / statLuck）は装備だけが持ち、振ったポイントに足して使う。
ベースは 40 種（種類ごとに 6〜9）、接辞 16 種。数はすべて game_config.json の equipment。

### 決定: レア度は 9 段階（白 青 黄 緑 赤 紫 黒 金 虹）。名前は コモン〜プリズム
本人の指定は色の並び（パチスロの期待度の色）。名前は本人が「コモン、アンコモンでは足りない」と言ったので
コモン / アンコモン / レア / スーペリア / エピック / ミシック / レジェンド / ディヴァイン / プリズム を当てた（JSON で変えられる）。
黒は「レジェンドはイメージが違う」で アビス（深淵）に替えた（案 エクリプス / アビス / オブシディアン から本人が選択）。
深さ 1 でコモン 60%、深さ 8 でアビス以上 1.6%（`docs/equipment.md` の表）。黒の文字色は紺の板で読めるよう灰紫（#7c7f99）。

### 決定: 実績（トロフィー）はプレイヤー単位で永続。解除でソウル
本人「実績とかのトロフィーのやり込み要素」。数えものは `AchievementState`（セーブに JSON 文字列で持つ）。
一覧は `achievements.json`（26 個）。判定は `AchievementDirector.Track` を毎回転の Evaluate 後に呼ぶ。

### 決定: 第 2 章は同じ地図を二度目に通る話。問いは「灯を分けると、自分の灯は減るのか」
第 1 章の結末（竜は灯を抱えていただけ。街に持ち帰って分ける）を受けて、分けた灯が世界をどう変えたかを
同じ 8 段で書く。地図とステージ名は共通（章ごとの地図はまだ無い）。第 2 章の頭では周回の台詞を足さない。
第 3 章以降は未作成で、第 1 章の台詞と周回の台詞に戻る。

### 決定: 落とし物は出どころ（敵 / ボス / 狩猟 / 宝箱）ごとの表（`drops`）で持つ
本人「敵から、宝箱から、ボスから装備やいろいろドロップするようにして」。装備は 1 つまで（率）、装備以外は
1 つずつ独立に率で落ちる（ソウル / エンバー / 回復薬 / AT の地図 / お守り / EXP）。ボスは装備 100% と深さ +3。
equipment.dropRate* は残してあるが、drops があればそちらを使う。

### 決定: 図鑑（装備 / お宝）は実績の窓のタブに入れる。拾った物だけ名前が出る
タスク棚の t01〜t03（2026-09-13、本人がチェック）。窓を増やさず、★ の窓を「実績 / 装備の図鑑 / お宝の図鑑」の 3 タブにした。
拾った回数は実績の数えもの（`seen:<baseId>` / `treasure:<id>`）で持つので、セーブの形は変えない。
未入手は「？？？」と「深さ n から出る」だけ見せる（どこで拾えるかの手掛かりは残す）。
装備の効果は `EquipDirector.EffectDesc` の 1 行説明を装備画面の詳細と図鑑の両方に出す。

### 決定: スランプグラフは潜行をまたいで続く。履歴は潜行ごと
タスク棚 t08（2026-09-13）。波形は `bbb_graph_v1`（PlayerPrefs、セーブ本体とは別キー）に 10G ごとと街へ戻るとき・終了時に置く。
街で増えたエンバー（宿の補填）は回転数を増やさず段差として描く。「前回までの冒険」の一覧は潜行の始まりの点を覚えておいて
そこからの分だけを残す（`SlumpGraph.BeginRun` / `RunSnapshot`）。「ここから取り直す」とセーブ削除で波形も消す。

### 決定: 敵の種類はワークフローのバリアント（A=スライム / B=ゴブリン / C=コウモリ）で選ぶ
タスク棚 t10（2026-09-13）。原因: `workflow_config.json` の ENEMY のバリアントが全部 0 → 結果が "NONE" → バリアント "A" のスライムは
選ばれず、未指定（ゴブリン / コウモリ）だけが出ていた。高確ステージの追加出現は "A" 固定なのでスライムだけ。
直し: ゴブリンを B、コウモリを C にして、ENEMY を A 40 / B 30 / C 30 に。バリアントの合計は 100 か 0（テストの規則）。
測定: 30 万G（設定 1、seed 11）で 段 A: スライム 218 / ゴブリン 150 / コウモリ 120。直す前は 段 A・B でスライム 0。

### 決定: 装備は捨てずに売る。売値はレア度の表 × 深さ
タスク棚 t11（2026-09-13）。`rarities[].sellSouls`（コモン 5 / アンコモン 12 / レア 30 / スーペリア 60 / エピック 120 / ミシック 250 /
アビス 450 / ディヴァイン 800 / プリズム 1,500）に深さ 1 ごと `sellDepthPercent`（15%）を上乗せ。
目安: 雑魚 1 体のソウルが 10、店の品が 120〜400 なので、コモンは拾い集めても店の足しにならず、レア以上で初めて意味が出る値にした。

### 決定: AUTO は ON / OFF のトグル。速さは別のボタン（x1〜x6）で選ぶ
本人（2026-09-13）「Auto ボタンはただのトグルボタンで、スピードは別の切り替えで行いたい」。
右下の AUTO を 96 幅に縮め、右に 50 幅の速さボタンを置いた（x1→x6→x1 と一巡、AUTO 中に変えれば即反映、値は残る）。
キーは A = AUTO、S = 速さ。スペース長押しの一時オート（常に x1）はそのまま。

### 決定: 技術介入の課題が出たGは「Ready？」を大きく出し、1.2 秒は止められない
本人（2026-09-13）「技術介入が出たら画面に大きく Ready？と出して準備させてほしい」。
レバーオン直後に帯（SlamTitle）で Ready？、その間 `_stopUnlockTime` を延ばす。秒数は `tech.readySeconds`（1.2）。
帯が消えるころに「GO！」。課題そのものはリールの上の帯に今までどおり出る。オート中は課題が出ないので影響なし。

### 決定: ベルナビは「1」を 1.15 倍、候補の「?」を 0.72 倍・少し暗く
本人（2026-09-13）「1 はスケールアップして最初コレを打つ、2 番以降はスケールダウンして色も落として差別化」。
奥行きの表（`NaviDepthScale`）を 1.0 / 0.85 / 0.7 → 1.15 / 0.72 / 0.6 に。候補は絵の色も 0.8 倍、光は半分。
回復の数値は主人公の頭の上に「+n」で出す（バーの上だと気づきにくい、と本人）。
バッジの拡縮の軸は下端（本人: リールに被せたくない）。紋章と丸の pivot を (0.5, 0) にして、揺れは下端基準で置く。

### 決定: 起きたことは「説明」の吹き出しで 1 つずつ言う。SOUL / EMB は文字でなく絵
本人（2026-09-13）「回復したり敵を倒したり、いろんなことが起こるたびにセリフの枠みたいに吹き出しで説明してほしい」
「SOUL や EMB はアイコンで表記して」。`ExplainEvents` が GameResult から文を集め（先頭 3 つまで）、青いタグ「説明」の
吹き出しで流す。物語・旅人の会話中は出さない。アイコンは `IconText`（"{soul}+90" の印を絵に置き換えて 1 行に並べる）で、
上のメッセージと帯（SlamTitle）の両方に使う。吹き出しのアイコン入りの行はタイプライタにしない。

### 決定: エンゲージ中の帯は Web 版の表現（斜めの青い帯に文が流れる）に寄せる
本人（2026-09-13）「小役を揃えて AT のチャンスの帯の出し方は Web 版の表現方法がいい」。Web の `#enemy-banner-top/bottom`
（rgba(0,76,255,.6)、−7°、白太字に黒縁、marquee）を `MarqueeBand` で写した。文は「{EngageMaxSpins}ゲーム以内に小役を引ければ...CHANCE!?」。
出現時に出して HideEnemy で消す。帯に RectMask2D は付けない（回転した RectMask2D は親の Mask と重なると中身ごと消える）。

### 決定: AT のセット終了は 8G の「継続ジャッジ」を挟む。結果は突入時に決め、示唆の色で匂わせる
本人（2026-09-13）「セットG数を超えると継続ジャッジパートに行ってほしい。8G ほど。示唆がちらほら出て最終的に継続するかの内容」
「実機の継続ジャッジと同じ型（白＜青＜黄＜緑＜赤＜金＜虹）」。案 A（突入時に結果を決める）で実装。
`at.judgeSpins` 8 / `judgeHintRate` 55% / `judgeHints` は継続・終了ごとの色の重み（金・虹は終了で 0）。
ジャッジ中は AT の払い出しは続き、狩猟と特化ゾーンは起きない。上乗せがあれば結果に関わらず継続。
測定（harness 100 万G、2026-09-13）: ジャッジの 8G ぶん AT の払い出しが増え、冒険ありの機械割が 103.3% → 106.6%。
釣り合いを戻すなら setSpins を 50 → 42 前後に落とすか、ジャッジ中のナビベルを共通ベル扱いにする（未決）。

### 決定: ベル択ナビの正解は第三停止まで見せない
本人（2026-09-13）。外した第二停止は「ベルを揃える制御のまま、第三停止でこぼせる位置だけから選ぶ」（`SlipController.Stop` の
候補絞り版 + `IsFeasibleFrom`）。第三停止は `bellCommand.missSlip`（8 コマ）まで滑らせてこぼす。
測定（4000 回、seed 3）: 第二停止にベルが見える率 外し 87.3% / 正解 86.4%、外して揃う事故 0（滑り 4 のままだと 7%、絞りなしなら 1%）。
UI は成功・失敗の演出と ○/× を全リール停止後に出す。
→ 覆した（同日）: 本人「見えていても構わない。第三停止で音を出して、第二で出すな、ということ」。制御の変更（候補絞り・missSlip）は戻し、
音と演出・○/× を第三停止に遅らせる部分だけ残した。

### 決定: リールの図柄は tools/symbol_choice.json から組み立てる（元絵 → 余白カット → 図柄ごとの大きさでコマに収める）
本人（2026-09-14）「red7 1、white7 5、bell 8、watermelon 3、cherry 1、大きさ 92%。赤白7 と BAR は他より大きく見せたい」。
元絵は assets/symbols（git には入れていない。1 枚 1〜2MB）。`tools/symbol_build.py` が JSON どおりに 320×146 の透過 PNG を
Resources/Art/Symbols へ書く。大きさは 7 と BAR が 100%、他は 92%。BAR・リプレイ・ブランクは旧絵（tools/symbol_src）の背景を
透明にして使う。選び直しは `tools/symbol_viewer.html`（実配列で回して見比べ、JSON を吐く）。
→ 更新（同日）: 本人がビューアで決めた組み合わせに差し替え。red7 90% / white7_5 85% / bar_12 96% / bell_7 74% / watermelon_3 70% /
cherry_1 66% / replay_6 81% / blank_6 73%。旧絵（symbol_src）は使わなくなった。

---

### 決定: 「n EMB 獲得！」の数字は金文字の絵。効果は「型 × 足せる効果」の 2 層で持つ
本人（2026-09-14）「数字が増えていくのは追加のエフェクトにして ON/OFF」「ドロップシャドウやいろんなエフェクト足せれるように」。
動きの型（slideRL など 10 種）は 1 つ選ぶもの、数え上げ・落ち影・縁取り・桁のポン/ゆらゆら・光の脈・後ろの炎は型に重ねる bool。
すべて `reelFx.emberGain`（game_config.json）にあり、`tools/fx_viewer.html` が同じ式で再生する（ゲーム側 `EmberGainPose` / `EmberGainPhase`）。
数字の絵は assets/symbols/number（gold 0〜9 各 5 候補。silver は 0〜2 のみで未使用）→ `tools/text_choice.json` → `tools/text_build.py`
→ Resources/Art/UI/Text/num_0..9（高さ 128、余白カット）。絵が 1 つでも無ければ文字に戻る。
候補の選び直しはビューアの「数字と「獲得」の書体」。既定はどの数字も候補 1。「獲得」も同じ表（words.kakutoku）で選ぶ。
→ 追記（同日）: 数え上げは「止まった瞬間からのオフセット（countOffset 秒）と長さ（countSeconds 秒）」で持つ。入る動きの長さに縛られない。

---

### 決定: 通常時のモード表 B / C / D はハズレを削ってレア役に回す（棚 t05、案 1）
本人が棚のチェックを入れ直した（2026-09-15）ので、提示していた案 1 で進めた。B / C / D はハズレを総数の 1% / 2% / 3% 削り、
チェリーとスイカに今の比率で足す（D で cherry+suica 4.7% → 7.7%、約 1.6 倍）。A はそのまま。全設定同じ差。
ボーナス確率は動かしていない（案 2 は不採用）。実測（ハーネス 20 万G・設定 1）: 機械割 108.4% → 108.3%。
効くのは高確ステージ（stage.mode = "D"）と、ボーナス後のモード移行（modeTransitions）で B〜D に入ったとき。
→ 覆すなら: 数字は game_config.json の probabilities_B / C / D。案 2（D のボーナス 1.5 倍）に切り替えるときは別途測る。

### 決定: 素材の著作表記（音楽：魔王魂 等）はエンディングに出す（2026-09-21）
魔王魂は表記が必須。本人「エンディングに出すのでまだ ED は作ってないので保留」。表の実体は docs/CREDITS.md。
エンディングを作るときにそこから載せる。それまではストアや配布物にも出さない（配布しない前提）。

### 決定: 効果音も JSON（se_config.json）で素材・音量・高さを決め、ビューアで場面を見ながら選ぶ（2026-09-20）
本人「効果音を設定するビューアを作成してください。演出や場所等々映像があるとわかりやすい」→ 案 1（一覧 + 試聴 + 差し替え）。
効果音の一覧（キー・既定の素材名・音量・合成音・場面の説明）は AudioManager.SeDefs の 1 か所。ビューア（tools/se_viewer.html）は
se_sync.py がそこから読んで作り、合成音は Unity バッチ（SfxProbe.ExportSynth）で tools/se/synth に wav を出して試聴する。
場面の絵は描き出しの切り抜き（tools/se/pics）。素材の候補は assets/sounds に置く（bgm は除く）。
→ 覆すなら: 音の追加は SeDefs に 1 行足して se_sync.py。素材の名前は se_<キー>（元からある素材は上書きせず _pick を付ける）。

### 決定: 章ごとの地図は「同じ形でステージ名だけ変える」。名は story.chapters[].stageNames（棚 t17）
本人がチェックを入れ直した（提案: 第 2 章は同じ形でステージ名だけ「分けた灯」の後の世界に書き換える。枝は同じ）ので、そのまま。
地図の形（30 ステージ・枝・条件）は章で変えない。変えるのは名だけで、無いステージは adventure の名のまま。
街の地図の見出しは adventure.chapterName（第1章  はじまりの草原）でなく story の章の題にした（第 1 章は「灯を継ぐ」に変わる）。
第 3 章の名はまだ付けていない（第 1 章の名のまま。候補に積む）。
→ 覆すなら: 形も変えるなら adventure.nodes を章ごとに持つ必要があり、Core の AdventureConfig から作り直し。

### 決定: 実績の絵はアイコンのシート（Art/UI/Icons）から種類ごとに選ぶ。SDF は描かない（棚 t16）
案 1 は「SDF で 6 種を描く」だったが、別セッションのアトリエ画面でアイコンのシート（44 枚）が入ったので、そちらを使う方が絵が揃う。
回転 refresh / 技術介入 sparkle / ボーナス star_gold / 討伐 swords / 呪い chain / 冒険 compass / 装備 bag / 宝 gift / 魂 crystal。
絵は achievements.json の icon で 1 個ずつ差し替えられる（空なら counter から `AchievementIcons.Of`）。隠し実績は解除まで錠前。
→ 覆すなら: 案 2（GPT で 26 枚描く）に切り替えるときは icon にその絵の名前を入れるだけ。

### 決定: 第 3 章は「灯を持たない者と、どう歩くか」（案 1）。題は「灯の歩幅」（棚 t15）
本人はチェックを入れ直しただけで番号を選んでいないので、先頭に置いていた案 1 で進めた。案 2「分けた灯が消えたとき、誰が責めを負うか」/ 案 3「灯を求めて来た竜に、何を渡すか」は不採用（覆すなら story.chapters の 3 を書き直す）。
第 2 章 B で「すれ違った灯を持たない旅人」と、今度は並んで歩く。同行者は喋らない（話者は主人公と【声】だけ）。
答えは言い切らず、H と踏破の台詞で「灯を低く持つ・隣の歩幅で帰る」を歩き方として出す。
書き方: 3 つの切り口（同行者 / 街の側 / 過去の自分）で書いて 3 観点で採点し、勝った「同行者」に他案の行を移植。反証で出た 6 件（第 1 章の丸写し・同じ段で同じ出来事・言い回しの連続）を直してから入れた。
→ 指摘（直していない）: 枝が 1 本の段（A / H）は真ん中の台詞しか出ず、枝 2 本の B は両方「上」扱い（highBranchMax=2）。第 1〜3 章とも上と下の台詞が出ない段がある。出し方を変えるなら Story.ToneOf。

### 決定: 設定差はボーナスとレア役だけで付け、設定 1 の行を土台に 6 へ向けて補間する（棚 t06）
2026-09-15 に測ったら逆転はもう無く（t04 / t05 のあと）、代わりに設定 2〜5 が全く同じ表で、設定 6 だけ A 表のベルが 20%（他は 1.2%）という形だった。
本人はチェックを入れ直しただけで案は選んでいないので、次で進めた: 通常時 A〜D の各設定は設定 1 の行を土台にし、
BB_A ×2.0 / BB_B ×1.5 / BB_C ×1.2 / RB ×1.5 / レア役（チェリー A・スイカ A B・チャンス）×1.25 を設定 6 の目標として、
設定 2〜5 は重み 0.15 / 0.3 / 0.5 / 0.72 で補間。ベル・リプレイは全設定同じ。モードの振り分けは設定 3 から少しずつ D 寄り（6 は今のまま）。
実測（冒険なし・順押し・100 万G・seed 固定）: 設定 1 106.3% / 2 109.1 / 3 111.0 / 4 113.5 / 5 115.5 / 6 117.4%。
前は 1 106.3 / 2〜5 107.9 / 6 118.7。ナビ従だと 171 → 188%（AT が全 G の 55〜61% を占めるため。これは別件）。
→ 覆すなら: 生成は tools/settings_ladder.py（倍率と重みを変えて --apply し、測り直す）。設定 6 のベル増しを戻すなら probabilities_A の "6"。

### 決定: 技術介入は「押した精度」でランクを付け、成功報酬に % で上乗せする（案 A: Core で判定）
本人（2026-09-14）「ビタのタイミングでランクがあり、ランク報酬で上乗せ。2コマ目押し・1コマ目押し・ビタ押し。ビタは 5 種類くらい、最高 Perfect!! 最低 cool。文字を乗せたい」→ 案 A を選択。
判定は Core（`TechDirector.Rank`）: 押した瞬間に上段にあったコマが狙いの何コマ手前か（0 = ビタ / 1 / 2。3 以上は制御で入ったのでランク無し）と、
ビタの中はコマ内の位置のずれ（|phase − 0.5|）で 5 段。表は `tech.ranks`（名前・色・幅・上乗せ %）。既定は Perfect!! +100 / Excellent! +70 / Great! +50 /
Good +30 / Cool +20 / 1コマ +10 / 2コマ 0。上乗せは成功報酬（souls / embers / exp / atGames）それぞれに %。
押した瞬間は Input System のイベント時刻（`PressTimer`）と直前の Update からの外挿（`ReelView.PressPosition`）で 1 フレームより細かく出す。
リールは 1 コマ 37ms で 60fps だと 2〜3 フレームしか無いので、フレーム単位のままだと 5 段が運になる。
ハーネス（押す位置と位相を乱数、250,000G × 4）: 出題 約 11,000 / 成功 約 6,000、ランクは 1コマ 1,900 / ビタ 5 段 各 400 前後 / 2コマ 800 / 無し 1,300。
→ 未決: 上乗せの量が機械割に効くのは AT 中の atGames だけ。ソウル・EXP の上乗せは進行の速さに効く（測っていない）。
本人（同日）「技術介入やエンゲージで入る EXP も全部 GET のモーションを採用したい」→ 得たもの（ソウル / EXP / エンバー / AT G 数）は
同じ帯（reelFx.emberGain の設定）で出す。
→ 更新（同日）本人「順番に表示ではなく、一気に縦に並べて」「縦に全部の場合、スケールの調整を行いたい」: 同じ G のものは 1 組にして縦に並べ一気に出す。
中心 stackY / 間隔 stackGap / 大きさ stackScale（既定 0.7）/ 収まらなければ縮める stackFit。組と組は前のが抜けてから。

---

## 2026-09-14 街の地図（アトリエ風）の組み直し

### 決定: 指摘は直す前に 3 か所へ書く（ui_rules / game-design / OBSERVATIONS）
本人「ここらへん僕に指摘されたら全部メモって今後起こらない等に最適化すること」。今回の 3 点
（装飾が無く区別が付かない / ホイールでズームできない / 下のボタンが端に張り付き）は
`docs/ui_rules.md` 11〜13、game-design §8.3 / §11.4、O-022 に置いた。

### 決定: 街の地図はフラットのまま、面 3 段・地点 4 段・主ボタン 1 つ・数値は札で組む（案 2）
案 1（操作と余白だけ）/ 案 2（+ 地点の状態と札）/ 案 3（+ 金縁の絵）から本人が 2 を選んだ。
地図は ドラッグ = 移動 / ホイール・ピンチ = 拡大縮小（0.5〜2.0）/ 「現在地」で戻る。
確かめ方は `Assets/Editor/AtelierMapQa.cs`（分離 batchmode・2 解像度・タッチ 44・下端 24・文字の重なり）で、
結果は `tools/atelier-map-qa/`。HTML の近似は使っていない。

---

## 2026-09-14 販売 note 第3稿と「描き出しを残す」

### 決定: 見た目を変えたら描き出しを1枚残す（本人指示）
QA 用に batchmode で描いた PNG（`tools/<画面>-qa/`）と、生成の見本（`docs/art/<日付>/`）を消さない。
scratchpad に描いたものはセッションを終える前に写す。本人のスクショより時系列が細かく、
不採用案や修正前の画面が残るため、制作過程の記事がそこから拾う。ブラウザ／デスクトップの
スクリーンショットはファイルに残らないので当てにしない。CLAUDE.md 10節-21 と `ui_rules.md` 9 にも同じ内容。

### 決定: 本人のスクリーンショットは記事に勝手に使ってよい（本人）
`Pictures/Screenpresso` から BBB のものだけ拾う。本業の 3D 作業のスクショと、出どころ不明の参考画像は載せない。

### 決定: 記事の時間軸は「9/10 に書き始めた」を固定点にする
「今日」を基準にすると更新のたびに全数字が動く。増えた失敗は既存番号を振り直さず末尾に足す（⑳〜㉘）。

### 決定: 告知（エンゲージ / BIG / REG）は絵に差し替えられる形にする。値は zoneFx
文字の見出しを `assets/logo/engage`・`assets/logo/bonus` の絵に置き換えたい、という本人の依頼（2026-09-16）。
`game_config.json` の `zoneFx` に 3 面ぶん（絵・位置・大きさ・出方・帯・光・揺れ・飛び散り）を持ち、
`ZoneFx.Play` が出す。`image` が空なら従来の文字のままなので、決まるまで見た目は変わらない。
決めるのは `tools/zone_viewer.html`（実機の描き出しを背景にして舞台 1170×540 の上で合わせる）。
絵は `tools/ui/install_zone_art.py` が Resources/Art/UI/Zones へ入れる。

### 決定: 宝箱は当選してから 2〜4 G の前兆を挟んで見つかる（本人 2026-09-21）
敵の前兆と同じく「当たっているかも」の間を作る。G 数は `adventure.treasurePrecursorMin / Max`（0〜0 で即発見）。
前兆中は新しい宝箱を抽選しない。章クリアで残っていた前兆は捨てる。
前兆の見せ方は足元のきらめき（段階で増える）と SE `treasure_hint`（段階で高く）、文は `_hint`。

### 決定: ベル択ナビは 2 択の間に心臓音、連続正解で「n COMBO!」（本人 2026-09-21）
心臓音は `navi_choice`（ループ。決めた瞬間に止める）。COMBO は 2 連続から、失敗で 0。値は `reelFx.naviCombo`。

### 決定: ENEMY エンゲージをターン制にする（本人 2026-09-21。案A）
「3G で毎 G 討伐抽選」をやめ、1 ターン目で構え・2 ターン目で結果の 2 G × 3 セット。表は `game_config.json` の `engage`、判定は `Engage.cs`（純粋関数）。
本人の答え: LIFE は左上のライフで 3 減る / 「攻撃確定でハズレ → 小攻撃 or ミス」は無し / ポーションはエンゲージ専用で「追加 1 回転 → ルーレット」。
ルーレットの中身（ハズレ LIFE +3 / 小役 次が大攻撃 / レア役 討伐確定）は私の案を本人が承認。
案B（敵 HP を削る）は取らなかった: 数値が表 1 枚で済み、演出ビューアで見せやすいため。
テクニックの「エンゲージ +G」は 2 G で 1 セットに読み替え（端数切り捨て）。`bellCommand.successGuaranteesDefeat` は使わなくなった（ナビ正解 = レア役扱い、`engage.naviSuccessIsRare`）。

**覆した（同日）**: 本人が実機で試し「2 ターン目で終わった（3 セットやらなかった）」。討伐率で即終了する案A のテンポは本人の期待と違ったので
**案3（敵 HP 制）**に変更。攻撃の大きさ = ダメージ、HP 0 でその場で討伐。3 セットで削り切れなければ**ジャッジの 1 G**（削った割合 + 役の上乗せで倒すか逃げるか）。
討伐率の数字（35 / 70 / 50）はそのままダメージに読み替えた（HP 100 なので同じ感覚で調整できる）。

### 決定: ボタンのホバーは「本体の形に白を薄く重ねる」（本人 2026-09-21「うっすらハイライト」）
ColorBlock の highlightedColor は絵の枠に効かない（白より明るくできない）。同じ絵を白で重ねても絵の色が乗るだけで明るくならない。
なので本体に Mask を付け、その子に白（HoverGlow.Alpha = 0.035）を敷く。リニア色空間なので 0.07 では AUTO が灰色に見えた。
根が絵のボタン（AtelierUi / MapUiV2）は縁の飾りを隠さないよう Mask を使わず、内側の角丸の白。描き出しは tools/hover-qa。

### 決定: 店は「工房」。図面をソウルと素材で作り、作った装備は恒久・＋ボーナス無し（本人 2026-09-21。案C + 案A' の混合）
本人の言葉: 「基本的に作るものは＋ボーナスがつかない。ダンジョンで拾う装備は＋ボーナスが付くことがある」。
拾い物（接辞つき、帰還で流れる）を主役に残しつつ、工房の品で底上げする。案B（店売りも流れる）は取らなかった（Diablo 3 の店の死に方）。
50 の図面は `docs/shop_equipment_plan.md`。素材 4 種（鉄鉱 / 獣の革 / 魔石 / 竜の鱗）は落とし物の kind "material" で財布に貯まる。
工房の品は EquipItem.crafted。鞄の数に入らず、売れず、帰還（EndRun → ClearFound）で残る。段 IV は 3 章の踏破で解放。
値段の相場（1 潜行 100〜300 ソウル）は仮。速すぎる・遅すぎるは値段と解放章で刻む。

### 決定: 序章「灯の落ちた夜」（本人 2026-09-21）
本人の骨組み: 強いボスから逃げてボロボロ → ステージで LIFE が 0 になり倒れる → 暗転で誰かが助ける → 宿屋で「私……どうして？」→ 街を探索してチュートリアル。
逃げた相手 = 第 1 章の終点の竜（本人は覚えていない）。助けた者 = 第 3 章の「灯を持たない旅人」。どちらも本人が承認。
台詞は `story.op`（8 場面 56 行）。場面 2 は 4 回転ぜんぶハズレで灯が尽きる（敵に殴られる形は入れていない。敵の出現が乱数で、5 分に収まらないため）。
街の探索は台詞で 3 か所を回る形（画面の移動はしない）。本物の街の探索にするなら MapScreen に「行ける場所を絞る」モードが要る。

---

## 2026-09-25 エフェクトの見本

### 決定: エフェクトは見本動画で先に決め、合格したものだけ本体へ移す（本人）
本体の UI は Canvas の ScreenSpaceOverlay なので、ParticleSystem をそのまま載せられない。
載せる土台を先に作ると見た目の判断が後回しになるため、別の作業用コピー（本体は触らない）で描き出して見せる。
動画は `docs/art/2026-09-25/`。見本の一覧・本体に要るものの棚卸し・次の手順は `docs/FX_EFFECTS.md`。

### 決定: 画風は項目ごとに使い分ける（本人が選択、割り振りは私）
斬撃・流線・ネガ反転はアニメ寄り（三階調・コマ落ち 30fps / 流線は 20fps）。コイン・オーラはリアル寄り（60fps・ブルーム）。
火花の見本（実写寄り）は本人が「いいじゃん」。

### 決定: 見本全体の強弱を上げる。背景を沈めて光を立てる（2026-09-26 本人「強弱が全然足りない」）
光る物を明るくするだけでは画面全体が白く飛ぶ。一撃の瞬間は光っていない所を暗くして差を作る。
沈める量は画面の光の量で自動に決める（手で項目ごとに付けない）。色は残す（明るさだけ縮めるトーンマップ）。
数値と測り方は `docs/FX_EFFECTS.md`。本体に移すときも同じ考え方で URP のポストを組む。
→ 同日覆した: 本人「ただ強くしただけ。見づらい。かっこよさをわかっていない。ノウハウとデータを集めて再現して」。
全体を強くする方向はやめ、調べた決まり（`docs/FX_RESEARCH.md`）で作り直した。

### 決定: エフェクトは「光らせる所を絞り、周りを沈め、時間で見せる」（2026-09-26）
光るのは細い芯だけ。本体色は光らせない。背景は一撃の間だけ暗くする。
かっこよさは明るさより時間で出す: 予備 → 一撃 → ヒットストップ（格ゲーの実測値）→ 余韻。
一撃の強さは 4 段の `Impact`、発動は `Surge` に束ねる。本体に移すときもこの 2 つを単位にする。

### 決定: エフェクトの素材は既製の CC0 素材から選ぶ（2026-09-26 本人が案 1 を選択）
本人「素材がまず悪い」。コードで描いた図形では表情が出ない。Kenney Particle Pack（CC0・80 枚）から 12 枚を選び、白＋アルファにして使う。
足りない形（連番の炎・斬撃の繊維など）が出たら、ChatGPT 画像かコードで補う。
→ 同日: 連番は Brackeys VFX Bundle（CC0）から。斬撃の繊維は CC0 の HD 素材が見つからず、調べた作り方（線の重ね・点の横ぶれ・2 枚を違う速さで流す・削って消す）でコードで作った。

### 決定: 敵が倒れるエフェクトは「消える順の図」1 枚で作る（2026-09-26）
本人「敵がバラバラにディゾルブで崩れるとか、いろんな倒れるエフェクト」。
倒れ方の違いは「消える順」（ノイズ・横から・足元から・切り口から・破片ごと）と、縁の色・出す粒の違いだけで作る。
画素を粒にするのは C# 側で同じ図を持つから前線とずれない。本体に移すときも同じ作り（絵ごとに図を焼く）。

### 決定: 画面の枠のステップアップは期待度の色の順で 6 段（2026-09-26）
本人「画面の枠に炎や雷を流してスロットの熱さを。ステップアップ演出みたいな」。
並びは既存の慣習（白 < 青 < 黄 < 緑 < 赤 < 虹）を崩さない。雷は青・黄、炎は緑・赤、虹は炎＋雷。演出の種類でも熱さが上がって見えるようにした。
→ 2026-09-28: 炎は式で描く絵柄をやめ、シミュレーションの炎の連番を温度の色で塗る作りに替えた（本人「リアリティに欠ける」）。炎は上へ燃えるので、上の縁には炎を置かない。
→ 同日覆した: 本人「中心に向かって」。炎は四辺から画面の中心へ伸ばす（本物らしさより、枠の熱さ・迫力を優先）。メラメラは約 3 倍速に。
→ 同日覆した: 本人「並べるんじゃなくて枠で一つの炎でいい」。炎の連番を並べると隙間が出る。枠でつながった 1 つの炎（ノイズで形を作り、色は温度の段）にした。

### 決定: エフェクトは部品集を先に広く作る（2026-09-28 本人が選択）
本人「いろんなエフェクトのパーツを作っておいて。炎もクオリティ不足。ちゃんとノウハウ貯めて」。
3 案（炎を先に / 部品集を先に / 交互）から「部品集を先に広く」。30 部品を 1 つずつ見られる形にした。炎の作り込みはこの後。
ノウハウは `docs/FX_KNOWHOW.md` に貯める（作って分かったこと・数値と条件・見せる前の確認表）。

### 決定: 素材より先に「強弱とマスク」を直す。素材の差し替えはその後（2026-09-28 本人「そのじゅんばんで」）
本人「テクスチャが悪い」「マスクがうまく見えない」「描写の強弱がない」。素材を替えても、同じ太さ・同じ明るさ・硬い縁のままなら同じに見えるため。
順番: 1 強弱とマスク → 2 素材の差し替え（CGHEVEN / ActionVFX。ログインは本人）→ 3 Blender で自前の素材。
擬音（本人「コミックの擬音も欲しい」）は部品に足した。
→ 同日: 3 を先に進めた（2 はログイン待ち）。炎は Blender の流体シミュレーションで自前で作る。色はゲーム側で塗るので、素材は白黒の濃さだけ。
→ 2026-09-29 覆した: 本人が参考画像（アニメの炎）と「理想はこれ」（青いアニメの炎）を提示。炎の既定は本物寄りをやめてアニメ調（べた塗りの 4 段・先が尖る・コマ打ち）にした。本物寄りは切り替えで残す。
→ 同日: 本人「炎もっと細かく」。舌を一周 20 本 → 40 本前後に、細かい揺らぎと中の小さな穴を足した。

### 決定: ステップアップは演出の種類ではなく色で段を見せる（2026-09-29 本人）
2026-09-26 の「白 = 光の流れ / 青・黄 = 雷 / 緑・赤 = 炎 / 虹 = 炎＋雷」を覆した。全段同じ炎で、色だけ替える。炎に光（芯の発光・光の輪・照り返し）を足した。

### 決定: カットインは「帯が開く → キャラが滑り込む → 止まる → 抜ける」を共通の型にし、帯の種類で熱さを分ける（2026-09-29）
本人「カットインの演出のエフェクト色々」＋参考画像 2 枚（斜め帯の流線・電撃と矢印）。流線 / 電撃＋矢印 / 炎 / 集中線 / 虹の 5 種。
今のカットインの絵（サリア 5 枚）は絵の中にエフェクトが描き込まれていて縁で切れるので、四辺を柔らかく消して使う。
→ 同日覆した: 本人「立ち絵があるよね？」。カットインは立ち絵（装備画面の全身・タイトルの上半身）の胸から上を使う。
→ 同日: 昇格（第 1 停止で赤・第 2 停止で虹）、前兆（剣が画面を真っ二つ）、ブラックアウト（ロングフリーズ）、落ちて主人公に集まる（エンバー・シャード・ソウル）を見本に足した。
→ 同日: 本人「炎はもっと穴だらけがいい」。炎に大小の穴を背景まで抜き、穴の縁に暗い線を付けた。
→ 同日: 本人「ところどころリアルな炎のように透明度を」。外側の段と舌の先をノイズでところどころ半透明に（芯は不透明）。
→ 同日: 本人「しっかりマスクで抜いて」「ジャギが目立つ」「マスクとグラデーション駆使して」「枠に向かって明度高く」「蜃気楼もバックに」。透明はマスク×グラデに、ノイズを 512px に、根元を明るく、背景に蜃気楼。
→ 同日: シールドを 3 種（盾が回る・大盾で受ける・ガーディアン）見本に足した。

### 決定: 扉のステップアップ（2026-09-29 本人）
本人「大門や大扉、ギミック的なシャッターが閉まり、第 1 から第 2 停止でぐらつき、3 で開く。これがステップアップで起こる」。
停止ごとに段が上がる。期待度は合わせ目の光の色（青 → 赤 → 虹）で見せる。大門・金庫の大扉・シャッターの 3 種を見本に。
→ 同日: 前兆・フリーズ 10、カットイン・バフ・倒れる・打撃を 5 ずつ足した（本人「全部作ってからまとめて見せる」を選択）。
→ 同日覆した: 本人「自分で生成しないで素材取ってきて作成して。扉とかクオリティ低すぎて採用できない」。扉の絵は CC0 の 3D 素材（Poly Haven・ambientCG）を Blender で撮ったものに差し替え。以後、絵の素材は既製品を取ってくるのが既定。
→ 同日: 本人「ちゃんとモデルとディテールも作り込んで」。金庫は Blender でモデリングし直し（丸い金庫扉・ハンドルが回る・閂が抜けて蒸気・蝶番で開く）、城門とシャッターも Cycles で撮り直した。
→ 同日: 本人が参考画像（パチスロの金の扉）を出して「こういうかんじ」。金の扉を Blender でモデリングして 4 種目に足した（放射の筋・炎の浮き彫り・横の閂とメダル・中央の錠）。
→ 同日: 本人「光の差し込みが甘い」＋参考画像（黒地に中心が白く飛び、赤い光の筋が外へ突き抜ける）。第 3 停止で開く瞬間に光の奔流を足し、扉は画面の外まで開け切る。4 種とも共通。
→ 同日: 本人「扉開けよｗｗ」（光で扉が隠れ、開くところが見えなかった）。開き方を「隙間 → 一拍 → 大きく開く」にし、光は扉の奥から隙間を通って見える順に描く。
→ 2026-09-30: 本人「基本的に普通に作るのやめて。プロシージャルなテクスチャをしっかり選んでクオリティのあるものを」「光のエフェクトが見るに耐えない」。以後、光は粒子と丸いぼかし絵で作らず、シェーダーで式に描く（勾配ノイズ・FBM・極座標）のを既定にする。扉の光（奔流・隙間）から差し替え、第 3 停止の星の絵・放射の板・虹の輪・玉ぼけは外した。
→ 同日: 本人「扉の中は後ろが全く見えない。眩しすぎて白くて何も見えない形。そこからだんだん見えるようになるのがいい」。扉の奥は白く飛ばし（1.0 秒保つ）、目が慣れるように 1.0 秒かけて舞台が見えてくる。
→ 同日: 本人「他にもいろいろ作ってみて」。式で描く光を 9 本（光の柱・光芒・稲妻・炎の渦・光の球・衝撃波・魔法陣・虹の奔流・星のワープ）見本に足した（`Shaders/LabProc.shader`・`Lab/Rush` の虹）。
→ 同日: 本人「全部、クオリティが低い」。9 本を作り直した。足したもの: 式の粒子（火の粉・火花・破片・光の粒）、地面の照り返しと着地の輪、稲妻の枝 2 段と残像、炎の 2 重の渦と穴、球の表面放電と周回する粒、衝撃波の硬い先端と千切れた尾と土煙、魔法陣の文字の帯 2 段・六芒星・歯車・頂点の小円と陣から立つ光、星のワープの点が線に伸びる星と奥行きの輪。板を主人公の前後 2 層にして、主人公が光の中に入る。
→ 同日: 本人「ちゃんとテクスチャ使ってる？」→ 使っていなかった。本人が案 1（Blender で焼く。2 の CC0 素材も可）を選択。継ぎ目なしのプロシージャル・テクスチャ 6 枚（ノイズ・稜線・セル・筋・歪み・点）を `blender/bake_textures.py` で焼き、`Lab/Proc`・`Lab/Rush` の式のノイズを全部これに置き換えた。**以後、エフェクトの絵は必ずテクスチャ素材を土台にする**（同じ指摘 4 回目。記憶にも書いた）。
→ 同日: 本人「アニメーションの抑揚とメリハリが全く無い。急激な動きが無い」。9 本の時間設計を書き直した。型: 溜め（縮む・暗く沈む・細い糸だけ）→ 2〜3 コマで出し切る → 行き過ぎて戻る → ヒットストップ → ゆっくり減衰 → 一気に消えて余光。ときどき跳ねる・落ちる（コマ単位）。等速の ease で全部を繋がない。
→ 2026-10-01: 本人「動きが硬い。全てが単調」。明るさと大きさだけ変えていたのが原因。形そのものを揺らす（柱がしなる・太さが呼吸する・光源が漂う・渦の中心と回転が揺れる・球が浮く・輪が傾く・陣の輪ごとに回転が違う・ルーンが明滅）。カメラも保っている間はゆっくり寄る・傾く・流れる。周波数の合わない sin の和で周期を見せない。
→ 同日: 本人「揺れの良さを調べたの？ノウハウは貯めたの？何が悪いか分からないの？」「判定するまで作り続けろ。ノウハウを貯めろ。苦手なら補う学習をしろ」。調べて FX_RESEARCH 6 節（出典 15 件）と検査表 4.13 を書き、9 本の診断を残した。時間の形を測る `timing_chart.py` を作り、光の柱 1 本をコマの時間表（溜め 18 → 頂点 2 → 止め 6 → 戻り → 保つ（跳ね 2 回）→ 散りの溜め 3 → 細る 4 → 退く 30）から作り直した。判定をもらってから残り 8 本に広げる。
→ 同日: 本人「画面の揺れに全然リアリティを感じない」。調べて FX_RESEARCH 7 節。対称なノイズの揺れをやめ、力の向きへの蹴り（バネの減衰振動。最初の 1 コマが最大、0.2 秒で収まる）＋回転は蹴りに連動＋カメラの速度に比例した方向ブレ＋余韻のざらつき（trauma は半分・短く）に作り直した。背景の山の帯の相関で測り、頂点のコマで −14px → −5 → +4 と戻るのを確認。
→ 同日: 本人がリファレンス 5 枚（Halcyon の Basic Hits・アニメの飛沫・Knights of Jadra 系・紫の魔法）を出して「本当にそっくりに作れますか？これくらい出来ないと頼めません」。加算の光ではなく**不透明の硬い形**（白い芯＋彩度の高い縁＋暗い輪郭、距離関数を閾値で塗り分け、12fps のコマ落とし）の `Lab/Toon` を新設し、1 枚目の Basic Hit を 7 回描き直して参考と並べた。判定待ち。
→ 同日: 本人「もっと一瞬の出来事。シュバッ！ 12F ぐらい」。全体 12 コマ（0.2 秒）に詰めた。絵 5 枚: 点 2 → 最大 3（白 1・止め 2・蹴り）→ 裂片 2 → 飛沫 2 → 消えかけ 2。実時間では 14 コマで消える。

### 決定: ロゴの輝き（2026-10-03 本人の参考動画）
本人が実機の動画（SG Special Grade RUSH のロゴ）を出して「SG の周りで輝いているエフェクトを作成して」。ロゴ本体は無いので Blender で代役（Impact 斜体・金のベベル・面は白、`blender/render_logo.py`）。層: 星雲（`Lab/Logo` 1）→ 白金の光と光芒 2 層（`Lab/Glitter` 1）→ ロゴ（`Lab/Logo` 0: 面に虹、斜めの光の帯、シェーダーで太い金の縁取り）→ 色のきらめき（`Lab/Glitter` 0: 焼いた点の板をセルごとに瞬かせる）→ 4 芒星（粒子・flare の絵）。参考と並べて 3 回詰めた。
→ 同日: 本人「後ろでサークルに動いているキラキラ。あれだけ再現できれば良い」。輪だけの見本 L2（`Lab/Glitter` 2）。傾いた楕円の輪 3 本（傾き・速さ・半径が違う）、密な弧が一周、手前は大きく明るく奥は小さく暗い。7 回詰めた（霞だけ → 粒が無い → 塗りつぶし → モザイク → 筋 → まばら → 今）。
→ 同日: 本人「全然違くない？」。参考を拡大して見直したら、細い輪ではなく**画面を覆う巨大な円盤**（中心はロゴの奥の白金の光、密な帯が上半分を弧で横切り、帯の中で色が地域ごとに変わる、粒は霞と一緒に発光）。構造から作り直して 9 回詰めた。失敗: 全面白飛び → 薄すぎ → 帯が低く白 → 青一色の面 → 平らな白い幕 → 光が強すぎ。
→ 2026-10-04: 本人「もう一個手前の、SG の後ろのやつ。背景ではない」。手持ち動画の手ブレを位相相関で止めてから中央値を引き、動く要素だけを抜き出した（`scratchpad` の解析）。見えたのは、ロゴの後ろを白金の大きく柔らかい光の頭が楕円の軌道で一周し、尾に小さなきらめきが散るもの。`Lab/Glitter` 3 で L3 に。
→ 同日: 本人「あっているのでクオリティを同じにしてくれ」。原寸の差分で頭の形を読み直し、玉を大きく（色のにじみ・アナモルフィック・光条）、きらめきを広い雲＋4 芒星の粒子に、ロゴの虹の帯と金の光を頭に連動させた。
→ 同日: 本人「一個一個のキラキラにグロウを足さないとそれっぽくならない」。粒子に双子のグロウ、シェーダーの粒にミップのぼかしを足した。
→ 同日: 本人「ランダム性が無いときつい。一貫性を保ちすぎて不自然」。粒子の寿命・大きさ・瞬きの型・回転・出る量・色、頭の周回の速さと半径と明るさ、シェーダーの瞬きの周波数をばらした。
→ 同日: 本人「黄色の主体の光が単調。グロウ付きの細かい光をマスクにして少し見づらく」。玉と軌道の筋を細かい光のマスクで崩した。

---

## 2026-09-23 エンゲージのジャッジと、ナビ正解の扱い

### 決定: エンゲージ中のベル択ナビの正解は「ただの小役」（本人 2026-09-23）
レア役扱い（`engage.naviSuccessIsRare`）をやめた。値は false。覆した: 2026-09-21 の「ナビ正解 = レア役扱い」。

### 決定: ジャッジの G は BET で「JUDGE」のカットイン → 第一〜第三停止で段階的に（本人 2026-09-23）
本人「EE 時ジャッジの 1G がない。BET 時に JUDGE と文字が出てカットイン演出が始まる」「第一停止〜第三停止でいろんな演出が見られるように」。
ジャッジの G は Core が動いていたが、停止後に小さく「JUDGE n%」が出るだけで、1 G として見えていなかった。
結果（倒す / 逃げる）はレバーで決め（RollJudgeAtLever）、熱さ（青 / 黄 / 赤 / 虹）を結果で重みを変えて選ぶ。第一停止 = 前触れの一言、第二停止 = 熱さの帯、第三停止 = 決着。
値は `engage.judgeFx`、演出ビューアの「ジャッジの演出」。

---

## 2026-09-24 技術介入を役ごとの決まりに

### 決定: 技術介入は「引いた小役ごとに決まったリールで、BAR か 7 を枠内か枠のすぐ上下に」（本人 2026-09-24）
本人の言葉: 小役の一部で発生。法則性は決まっていて、ナビとリールの図柄を一緒にしたい。チェリーなら左リールに必ず（チェリーと判断せずに他を押すと取りこぼしやすい）。止める位置は必ず BAR か 7 が枠内か、枠より 1 個はみ出る位置。リプレイは出さない、ベルは出せるはず。
決まり（`tech.roleRules`）: チェリー = 左 30% / スイカ = 中 20% / ベル = 右 5%（スイカとベルのリールと率は私の仮置き）。成功 = 役の図柄が枠に入り、狙いの図柄が枠内か上段の 1 つ上・下段の 1 つ下（`TechDirector.FrameTops`）。
左リールでは、チェリー 15 番を上段 → BAR 枠内、14 番 → BAR 枠のすぐ下、1 番 → 赤7 枠のすぐ下 の 3 つになる。場面ごとの率と levels のランダムは roleRules があれば使わない。
測った値（2026-09-24、ハーネス 20 万G、設定 1）: 発生 1.43%。狙いの位置で押したときの成功 93%（中・右リールの課題で、先に他のリールを押すと制御の滑りで外れることがある）。

---

## 2026-09-26 背景 C-1 の取り込みと、別セッションとの突き合わせ

### 決定: C-1 の新しい絵は「黒マットを描画時に透過させる」方式で入れる
生成側に透過を頼んでも RGB で返ってきたため、実アルファの生成は諦めた。
遠・中・近の3枚を黒の地のまま持ち、シェーダーで黒を抜く。実画素と Unity の描画の両方で確かめてから入れた。

### 決定: 天候に「曇り」を足して全9種にする
時間帯（朝・昼・夕・夜）と掛け合わせて見え方を変える。C-1 以外の29地点は既存のアトラスのまま。

### 決定: 同じ行を触っていた別セッションの継ぎ目補正と、両方を残す
`_SeamTex` と中景の高さ 1.06 は origin 側の修正。部品に分けた段は継ぎ目表を読まないので競合しない。
片方を捨てずに両方入れた。`AGENTS.md` も origin 版に背景セッション版の「作業の残し方」を足す形で合わせた。

---

## 検証の記録

### 2026-09-14 C-1を新画風の3層にしてUnityへ接続

本人「近づいているので進めてください」でv2の方向で継続。「続きをお願い」で中断していた検証も再開。
遠景・中景・近景を別々に生成したが、実アルファの指示は2回ともRGBで返った。チェック柄を透過と誤認せず不採用にし、黒マットRGBをUnityの専用シェーダーで透過する構成へ。左右の自然な空白と連続した地面を組み合わせ、異なる幹を重ねてつなぐ方法はC-1では使わない。中立の地形色、時間の色、雨なしのCloudyを分離した。
実描画で黒い縁と平坦な足元が目立ったため、輪郭の近傍だけ黒マットを補正し、足元を連続した色面の模様へ変更。旧29地点と確率・報酬の処理は維持。
確認: Unity 6000.3.15f1の隔離コピー、Built-inカメラのuGUI実描画。30地点の読み込み、C-1の4時間×晴れ曇り雨、3層それぞれ正逆3回の周期境界、GameControllerの2解像度。C-1の最大平均RGB境界差0.0002013812。EditModeは102件成功／失敗0／スキップ0、UI配置検算も成功。URIや時刻の差で古い検証結果と混同しないよう、実行スクリプトと結果を `tools/environment-qa/` に保存。
制限: 本体のURP Play Mode、端末実機、GPU負荷、配布ビルドと旧29地点の新画風化は未実施。初回起動のライセンス接続制限と一時manifestのBOMを解消。再起動が自動承認レビューの利用上限で一度拒否されたが、本人の続行依頼後に再実行し成功。
正本は `docs/BACKGROUND_ART_DIRECTION.md`。次はA-1の開けた風景、E-2とH-1の暗所・発光を確認して展開する。

### 2026-09-14 背景の画風見直しとMDでの引き継ぎ

本人は「シームレスな横スクロール」「Unityで朝昼夕夜・雨・曇り等を変更」「今よりアニメチック」「まずテイスト選定」「他のセクションでも常にMDにまとめる」と指定。
現行は30地点の3層アトラスと時間・8天候。左右16%の重ね合わせで周期をつなぎ、独立した曇りは未実装とソースで確認。
組み込みimage_genで同じ草原のAセル画／B手描きアニメ／C絵本を比較するボードを作成。本人は「少しテイストが違うので参考画像をお渡しします」と回答。初回3案は採用せず、参考画像受領後に作り直す。
制作方針案は各層自身の左右連続、空・雲・天候・灯の発光の分離、代表1地点の12条件検証から展開。画風の正本は `docs/BACKGROUND_ART_DIRECTION.md`、画像とプロンプトは `docs/art/backgrounds/2026-09-14/`。
→ 同日追記: 本人が紫の遺跡・青い洞窟・緑の森の3参考画像を提供し「こんな感じです」。参考をプロジェクトに保存し、色面・硬い筆致・深い影・鮮やかな光を基準にC-1の横長見本v2（2172×724）を生成。初回B推奨は基準にしない。v2は画風確認用で、本人の採用判断待ち。最初の層分離試作は比較しやすいC-1、その後A-1に変更する提案を記録。
確認はソース・画像の目視と記録の整合。今回は本番素材・Unityコードを変更しておらず、新背景の実描画・シームレス検証は未実施。開始時の30枚のPNG `.meta` 変更は保持。ルートAGENTS.mdに全セクション共通のMD更新手順を追加。

数字は「いつ・どの条件で測ったか」とセットで残す。条件が違うと比較できない。

| 日付 | 何を | 条件 | 結果 |
|---|---|---|---|
| 09-08 | リール制御 | 全23フラグ × 押し順6 × 押し位置20³ = 1,104,000 | ルール違反 0、順押しで必須役 100% |
| 09-09 | 機械割 | 設定1 / 200万G / ナビ従 | 132.6%（20万G では 128.8〜134.1% と揺れた） |
| 09-09 | 機械割 | 設定1 / 200万G / 順押し | 107.7%（押し方で 25pt 変わる） |
| 09-10 | 技術介入 | 20万G / 狙って押す | 発生 5.0%/G、成功 100% |
| 09-10 | 技術介入 | 20万G / 適当に押す | 成功 51.6%（ビタ押しは 4〜6%） |
| 09-10 | エンバー収支 | 20万G / 狙って押す | 1000G あたり 696（回復薬 17 個ぶん） |
| 09-10 | HP 収支 | 20万G / 設定1 / 回復率30%・回復量8 | ボーナスの回復が通常時の減りの 50.1% を戻す |
| 09-10 | HP の不変条件 | 20万G / 通常2万G・非通常3.9万G | 通常時は 1G で必ず 1 減り、ボーナス・AT・持ち越し中は減らない（違反 0） |
| 09-12 | ボーナスの長さ | 冒険なし / 各 200 回 / ベル ナビ60%・11/3/8 | 旧一律15: BIG 36G・REG 34G → 今: BIG 67G（順押し 137G）・REG ナビ従 133G・順押しは 1500G でも終わらず。設定5 は REG が両方終わらず |
| 09-12 | G 数管理のボーナス | 冒険なし / 各 300 回 / BIG 60G・REG 30G | BIG 59G 純増 +271（順押し +133）/ REG 30G 純増 +23（順押し −12、設定5 は −27） |
| 09-14 | REG のベル 65% | 冒険なし / 300 回 / RB 表のベル 36.6% → 65%（全設定） | REG ナビ従 25G 純増 +88（規定 90 枚で終わる回 72%）/ 順押し 30G +45。機械割 107.6% → 108.4%（20 万G） |
| 09-15 | REG の規定枚数 110 | 冒険なし / 300 回 / payouts.REG 90 → 110（棚 c09） | REG ナビ従 28G 純増 +101（規定枚数で終わる回 55%）/ 順押し 30G +44。機械割 108.3% → 109.3%（20 万G・設定 1） |

---

## 失敗から学んだこと

`Claude-ExternalBrain/observations/OBSERVATIONS.md` に詳細がある。要点だけ:

- **資源制を入れたら、実際に尽きる頻度を測るまで実装は終わっていない**（O-014）。
  松明を入れた初回は 25万G 回して 1 度も尽きなかった
- **状態機械に新しいモードを足したら、既存モードとの同時成立を総当たりで検査する**（O-012）。
  AT と通常時のエンゲージが同時に出る事故が 100万G 中 558 回起きていた
- **画面更新の関数の中で例外が出ると、その後ろが全部止まる**（O-015）。
  症状が 2 つ以上あって原因が別々に見えるときは、共通して通る 1 本の関数を疑う
- **自分で書いたレビュー用のルールは、機械が実行できる形にしないと自分が破る**（O-016）
- **Json.NET は既定値入りの List に JSON を読むと追記する**（O-011）。
  モンスター 3 体の JSON が既定 3 体と合わさり 6 体になっていた
### 2026-09-28 / サリアの補助動作と音の試作（dev 332）

- 継続依頼のP2を続行。集中/防御/詠唱6コマを内蔵image_genで生成。原本・全プロンプト・SHA256を保存。計43ポーズ/20クリップ、slashは剣/槍それぞれの振り抜きを明示的に定義。
- 発見: HeroMotionPlayerは最初のコマのeventsを読まず、リール第2停止直後のswingが欠落。最初の有効Tickで1回発火するフラグに変更。取消時は未発火の合図を捨てる。装備の位相引継ぎは新しい発火にしない。
- 音は検品画面から既存AudioManagerへ接続、初期OFF。敵contact→主人公hurtを二重に鳴らさず、共有音量/所有は変えない。専用足音/聴感/本編は未完了。
- 失敗と修正: v6の防御では剣が頭の後ろへ消えた。剣-35°/槍-65°で前へ向けた。集中/詠唱は105°で寝かせ、顔と開いた手を避けた。PNG加工や刀身の伸縮はしていない。
- 検証: 隔離shop-qa/Unity6000.3.15f1、v7-support-finalはpassed（85静止画、768連番、4無音動画）。v6-support/play-tests.xmlの実Play Modeシナリオ1件Passed（消音/停止/初回1回/共有音量/所有）。最終変更は武器角度だけ。Core/Runtime/Testsコンパイルとcheck_layout成功。機械検査と美術/聴感合格は別。
- 正本 [HERO_SUPPORT_P2.md](HERO_SUPPORT_P2.md)。次は本編キャラ位置/フェード/装備再読込と発火所有を調べ隔離接続。コミット/push/公開なし、本番セーブ未使用。既存bigbonusblitz継続設定を維持。


### 2026-09-28 / 新サリアの本編接続（dev 333）

- 本人「tudukiwoonegai」と既存自動継続指示に従い、P2の新主人公をGameControllerへ接続。43ポーズ/20クリップ、11要求、剣/槍の装備欄同期。新原画生成はせず既存原本を使用。
- 判断: 多数の既存演出が_charRtを移動/回転するため、その親を残して新viewを子に置く。旧ImageとSpriteAnimatorだけ無効。新viewの入力判定を無効にし、冒険操作を遮らない。ゲーム結果と音は既存GameControllerが所有。
- 保持: ベルの第2停止で斬撃、攻撃中の武器変更は復帰時。リール以外のattack-f1は次の歩行等で解除する。モーダル中停止/再開、敵と前兆時のidleを維持。JSON gameplayEnabled=falseで旧表示へ戻せる。
- 検査の失敗: v1 Play Modeはテスト初期化でNullReference。EnterPlayModeを跨ぐキャプチャされた参照を静的ヘルパーへ移してv2でPassed。ゲーム処理を失敗へ合わせて変えていない。
- 検証: v3-finalは46静止画passed。実BET/異なる2停止順/30秒保持/第二停止contact1回/重複停止/保存再読込/無装備/モーダル停止復帰のPlay Mode1件Passed。既存会話/GET/呪い/OP送りの回帰試験1件Passed。Core/Runtime/Testsコンパイル、check_layout成功。本番セーブではなくshop-qa専用保存領域を使用。
- 目視の修正: 振り上げの剣先がステージ札に重なったため、本編の身長190→170へ。v4-finalで再描画。原画や刀身を歪めて合わせない。
- 正本 [HERO_GAMEPLAY_P2.md](HERO_GAMEPLAY_P2.md)。次はOP/帰還/再入場と頭身/中割り、敵3体の本編接続。聴感・専用足音・実機・全敵は未完了。コミット/push/公開なし、既存の継続設定を維持。


### 2026-09-28 / OP逃走の停止修正と帰還検証（dev 334）

- 継続指示を実行。OPのHideBox後もホストが残るため、新サリアの時計をIsShowingで止めると逃走中も静止する不具合を発見。IsDialogueVisibleへ分離し、非表示のDimはraycastTarget=falseへ。表示時に戻す。
- 隔離shop-qaで実OP逃走→倒れる→街→門→完了→帰還→再入場を通し、槍装備の維持を確認。ボタンcallback/StopReelを直接呼ぶ区間を含む。実マウス/タッチの合格とはしない。本番セーブは未使用。
- v5-journeyは機械検査成功でも再入場画像が黒。遷移先生成直後でMapFadeOutが残っていたため、試験だけ明転待ちへ修正。v6-journey-finalは1件Passed、2解像度10画像。P1回帰1件Passedはv5。コンパイル/配置検算成功。旧失敗画像も残した。
- 敵の接続前調査: 本編6テーブルの外見はslime/goblin/bat、見本はslime/goblin/wolf。無断でbatをwolfへ置換せず、未対応種の旧表示復帰と通常/AT別入口、色/倍率/IdleBob、古いコルーチンの停止を次の検査に含める。
- 正本 [HERO_GAMEPLAY_P2.md](HERO_GAMEPLAY_P2.md)、[敵調査](ENEMY_PRESENTATION_P2.md)。OP途中保存/全スキップ、頭身/中割り、敵本編、聴感、実機、20敵/波/光影は未完了。新画像生成なし、コミット/push/公開なし。既存bigbonusblitz継続設定を維持。


### 2026-09-28 / 敵2種の本編接続（dev 335）

- 継続指示に従い、スライム/ゴブリンを通常戦/中ボス/AT戦へ接続。新生成はせず既存24ポーズの原本を使用。ready/strikeの分割を加えて18クリップ。森狼は見本、batは旧表示。外見種を黙って差し替えない。
- 新AdventureEnemyPresenterは表示だけ。既存Enemy親、倍率、色ヒント、結果/音の所有を保持。新原画にIdleBob/Hitの拡大縮小を重ねず、足元と移動の距離を分離。接触後に既存の被弾反応を出し、Coreの値や報酬を追加しない。
- 世代番号で古い登場・入れ子FX・接触待ちを無効化。AT入口では前の帯/ボス状態を解除。新しい敵へ古い演出が遅れて書き込まれないようにした。
- 失敗: 汎用文字列置換でログ用switchへyieldを挿入しコンパイル失敗→対象メソッドへ限定。v1は再生時計をPlayCharacterへ誤配線→Updateへ移動。v2/v3は短い被弾を撮影後の固定時刻で検査して見逃し→要求直後/各フレームの観測に修正。v4は機械成功でもATに通常戦の帯が残るため、v5で共通初期化と検査を追加。
- 最終v5-finalは隔離Unity6000.3.15f1/shop-qaで敵/サリア/P1の3シナリオPassed、2解像度26画像。モーダル停止復帰、AT/敵交替、未対応種復帰、非表示後の接触/出現抑止、旧表示切戻しも確認。コンパイル/配置検算成功。実BETから敵の全結果を通す検査、動画の美術/聴感、実機は未完了。
- 正本 [ENEMY_GAMEPLAY_P2.md](ENEMY_GAMEPLAY_P2.md)。本番セーブ保護、コミット/push/公開なし。全20敵・戦闘の波・光影の完成ではなく、既存継続設定を維持する。


### 2026-09-28 / 実BETの戦闘動作競合とナビ例外（dev 336）

- 継続依頼に従い、結果を直接投入する検査から実BET/StopReel/停止callback/Evaluateへ拡張。v6で構えだけのHAZEにhero=hitを再現。通常役の被弾/攻撃と戦闘結果が重なっていたため、戦闘中は結果側へ主人公動作の所有を集めた。払い出し/GET/リールFXとCoreの数値は保持。
- v7はベルのナビでCanvasGroupのMissingComponentException。GetComponentのUnity nullを??が拾わないため== nullへ変更し、前BETのReveal/Popを世代番号で取消。例外を試験から除外しない。v8で成功、v9に撮影時計の失敗時復旧を追加。
- v9-finalは隔離Unity/shop-qaで4シナリオPassed。Hit/Guard/Dodge/Counter/Attack、既存敵/サリア/P1を検証。30静止画・38連番・無音12fps動画、11ソースの本編/QA照合を保存。Core/Runtime/Testsコンパイルと配置検算成功。役/押下位置/敵初期化と防御の重みは試験設定。実入力/遭遇抽選/全分岐の合格ではない。
- 目視では接近中の敵が説明枠に隠れる点が残る。次は表示時刻/配置、リーチ/回避姿勢/中割り/命中時刻。最終美術や聴感、Judge/Potion全分岐、全20敵、戦闘の波、全武器、光影は未完了。正本 [ENEMY_GAMEPLAY_P2.md](ENEMY_GAMEPLAY_P2.md)。新規生成なし、本番セーブ保持、コミット/push/公開なし。継続設定を維持。


### 2026-09-28 / 戦闘中の説明枠を待機（dev 337）

- v9反撃の目視で敵の下半身が説明枠に隠れていたため、戦闘動作中は説明と文字送りを待機させ、原画の動作終了後に再開する方針を採用。枠の座標変更や固定待ち秒数を増やさず、既存モーションの状態を参照。物語の会話や構え中の説明は残す。
- v10は初回1件Passed。実反撃のstrike中の非表示、別の時計制御区間で長文の文字数保持/モーダル復帰/取消後の非復活/物語の優先を検証。テスト文章の「あ」反復を最終QAでは説明文へ変更した。本編文章の追加ではない。
- 最終v11-dialogue-finalは敵実リール/敵接続/主人公/P1の4シナリオPassed。2解像度32静止画、38反撃連番、無音12fps動画、11ファイル照合を保存。敵の足元が見える接触フレームと説明の復帰を目視。Core/Runtime/Testsコンパイル・配置検算成功。
- 対象は新モーションの説明遮蔽。旧bat/前兆/ボーナス複数敵、実入力/実機/聴感/最終美術の合格へ拡大しない。次は原画contactと被弾/斬撃FXの時刻、武器別リーチ、回避姿勢、Judge/Potion。正本 [ENEMY_GAMEPLAY_P2.md](ENEMY_GAMEPLAY_P2.md)。新規生成なし、本番セーブ保持、コミット/push/公開なし。既存bigbonusblitz継続。

### 2026-09-29 / 剣・槍のcontact同期（dev 338）

- 決定: 敵の被弾・斬撃・音は、サリアの既存attack-f3-4クリップのcontact合図後に出す。剣と槍で待ち時間を別実装せず、JSONにあるcontactイベントを正本にする。
- 理由: 固定0.25秒待ちでは撮影負荷や武器差で敵の被弾が先行する。実リールの入力から結果まででcontactの順序を検査し、CoreのHP/報酬確定はEvaluateのまま保つ。
- 2026-09-29隔離shop-qa/v2-impact-finalで4シナリオPassed。剣/槍、剣のとどめ、モーダル停止、Cancel、敵交替を確認。接触時traceと2解像度描画を残した。実機/聴感/全分岐は未確認。

### 2026-09-29 / 接触フレームの描画証拠（dev 339）

- 決定: 動作の順序だけでなく、contact直後の剣/槍ポーズを別画像で残す。
- 理由: 低負荷の検証ではcontactを観測していても、書出し時点には復帰姿勢へ進み、見た目の確認ができないことがあった。試験区間の60fps固定撮影で補い、本編の速度は変更しない。
- `v3-impact-visual`で槍pose34、剣pose27、contact=1から敵hit/defeatを確認。実機/聴感/最終美術の承認ではない。
# 2026-10-08 / dev 358

低い槍突きの接触前と戻り始めを候補へ追加した。原本/プロンプト/SHA256を保存し、隔離Unityで44ポーズ候補へ接続。3敵×2武器114描画、contact1回、足元、低FPS、取消・割込み、実BET回帰3件を確認。v2〜v5の起動指定/終了方法の失敗は成功数へ混ぜず、候補と本編を分離。本編43ポーズ・approach無効、支持足と敵高さ別の姿勢選択は未完了。
### 2026-10-19 戦闘帯が敵HPカードに透ける問題を修正（dev 398）

attempt12の描画を拡大すると、半透明HPカード越しにスクロール文字が見えた。カード面をalpha1へ変更し、QAで7状態/2解像度の各カードalphaと帯より上の表示順を検査する。結果と未確認範囲は[レビュー](art/2026-10-19/COMBAT_HP_OPAQUE_SURFACE_REVIEW.md)に記録する。

画像生成・原画編集なし。抽選/HP値/報酬/遭遇/saveは不変。本番外の隔離Unity検査が合格しても、全体美術/実機/聴感/配布buildの承認とは区別する。コミット/push/公開なし。


### 2026-10-20 / P2既存経路の回帰確認

隔離Unity runtime-approachを再実行し、接近158 capture・攻撃135 capture・7状態×2解像度・実BET 1 scenario・17 sample・本編/隔離source manifest一致を確認。Core/Runtime/Tests compileと100万G harnessも通過。コード・原画・数値は無変更。機械検査と美術承認を分離し、支持足/中割りやP2〜P5全体は未完了と記録する。[詳細](art/2026-10-20/P2_RUNTIME_REGRESSION_REVIEW.md)。

### 2026-10-20 / 歩行から攻撃への一段handoffを確認

隔離Unityで隣接captureを目視し、歩行pose18→攻撃pose26の直接切替を確認。root接近差0.023でcontact前のため、姿勢差は歩行速度では解消しない。素材の採否や中間poseは決めず、機械検査と美術承認を分けて記録した。[画像と判断範囲](art/2026-10-20/HERO_WALK_ATTACK_HANDOFF_VISUAL_REVIEW.md)。内蔵画像生成が利用可能になっていないので、画像生成を含む実装は未実施。
### 2026-10-20 / dev 400: frame indexとcapture画像を対応付ける

- 判断: QA CSVに0始まりのcapture frameを記録し、隣接pose切替で実PNG内容が変わることをassertする。trace elapsedはStep後なので、elapsed sample Nの画像ファイル番号はN-1。
- 修正: 視覚記録のリンクを042 (walk pose18) /043 (attack pose26)に直す。過去の043/044は両方pose26だった。QA出力にGUIDを加えて同時実行時のTemp衝突も回避。
- 検証: 隔離Unity attempt04で接近158 capture/攻撃135 capture、7状態×2解像度、EditMode BET 1 test、17 sample、source manifestをPASS。Core/Runtime/Tests compileと100万G検証PASS。
- 制約: 一段handoffは画像上で観察したが支持足連続/中割り/最終美術は未承認。新原画・本編コード・JSON・セーブは未変更。内蔵画像生成は利用不可。実機/聴感/配布buildは未確認。
### 2026-10-20 / dev 401: 攻撃予備姿勢を接近末尾へ接続

- 決定: 接近leadの最後0.08秒は、武器に応じた既存 `attack-f2` 最終pose（剣25/槍32）を表示する。lead終了後は既存strike f3-4（剣26/槍33）。新原画/新cueなし。
- 理由: 既存approachはwalk pose18からstrike開始絵へ直接切り替わり、画像記録上0.0084秒内の姿勢差が大きかった。攻撃予備姿勢を一段見せて動作の準備を読めるようにする。接近時間・距離と本編のcontact時計は保持。
- 失敗: attempt05は `lead=.35秒の時点はpose18` という古いfixture期待値。attempt06はcontact追跡時間が旧capture位置に依存。どちらもQA側の想定が新handoffと合わないため、製品不具合と分けて修正。attempt07 Passed。
- 検証: attempt07で接近170/攻撃135、7状態×2解像度、実BET EditMode1件、17 sample、source manifest一致。CSVでwalk→wind-up→strike、contact時刻/一回性、接近位置不変を確認。Core/Runtime/Tests compile、100万G harness Passed。画像上の支持足/中割り/最終美術承認は未取得。
- 範囲: GameController/抽選/HP/報酬/save/SE発火元不変。実機/実入力/聴感/配布build未確認。[レビュー](art/2026-10-20/HERO_WALK_ATTACK_HANDOFF_VISUAL_REVIEW.md)


### 2026-11-03 内蔵画像生成を再開、コウモリ8姿勢を本編接続（dev 405）

コウモリ6動作を既存遭遇へ接続し、隔離Unityの96連番・本編回帰1件/0失敗・2解像度を確認。灯蛾と5武器は生成候補まで。全20敵/7武器/背景/P2〜P5は未完了、最終美術未承認。[制作・検証記録](art/2026-11-03/BAT_RUNTIME_AND_ASSET_PRODUCTION_REVIEW.md)。

### 2026-11-05 敵20種・7武器・新背景3地点を展開（検証継続）

20敵の本編回帰22件/0失敗と206枚を確認。大槌・弓・杖の専用姿勢と飛び道具着弾待ちを実装し、7武器の単体描画238枚と取消/装備変更検査は成功。目視で大槌の握り前後とワイバーンの上端切れを修正し、本編再検証中。草原・結晶洞・竜の巣の3層素材を生成・接続。背景実描画、残り26地点、最終美術、実機、全計画完了とpushは未完了。[正本](art/2026-11-05/ROSTER_WEAPONS_ENVIRONMENT_REVIEW.md)。


### 2026-11-06 統合回帰と背景展開を継続

20敵と7武器の本編検査23件/0失敗、武器7系統の単体描画238枚を確認。隔離releaseの全EditModeは136件中135件成功・戦闘帯1件失敗。未取り込みだった既存MarqueeBand改修を関連テストと揃え、release-v2の該当1件は成功した。未知敵IDのnull返却と既存TryEnemySpritePath APIもpush先から保持。コンパイル3種/100万G/配置検査成功。

新画風の背景は既存C-1に加え、A-1/B-1/B-2/C-2/E-2/H-1の実アルファ3層を接続。H-1の端の垂直切れを原画v3で修正。追加分の時間・天候・周期・本編2解像度をnative-v3で検証中。残り23地点、敵の遠隔攻撃、支持足などは継続。機械検査の成功と最終美術・実機・配布ビルドの承認は別。共有index/本番セーブは保護。コミット/pushは隔離checkoutで準備中。

詳細: [制作・失敗・検証の正本](art/2026-11-05/ROSTER_WEAPONS_ENVIRONMENT_REVIEW.md)。


### 2026-11-06 push前の検証確定

戦闘帯回帰1件、未知ID/ロスター等27件は失敗0。背景native-v4は84条件/126周期/30地点読込/2解像度、264枚を成功。空色の下端帯を配置で除去し、B-1/B-2/C-2/H-1を目視確認。隔離releaseでcompile3種/100万Gも成功。新画風7/30地点、C-3候補のみ制作。残り23地点等は継続。詳細は[統合レビュー](art/2026-11-06/RELEASE_INTEGRATION_REVIEW.md)。


### 2026-11-19 背景14地点と剣・槍の低姿勢（dev 418）

背景E-3〜G-3の残り14地点を内蔵生成原画で本編3層へ接続し、新画風30/30地点にした。槍の両手歩行8コマ、剣/槍の低い敵用6姿勢、支持足X登録を追加。低い敵では描画と剣先予測を差し替え、攻撃イベントは維持。360条件/540周期/30地点/本編2解像度、6接触ケースと8歩行キー、compile3種/100万G/配置検査は成功。隔離Unityの全EditMode 148/148成功。本編20敵/206枚、リール接触・撃破・復帰、旅路10場面も成功。制作・失敗・修正・未検証は[今回の正本](art/2026-11-18/REVIEW.md)。最終美術承認・全フレーム足ロック・全武器低姿勢・実機/配布buildは別扱い。


### 2026-11-19 接触後の踏ん張りと短剣/聖剣の低姿勢（dev 419）

接触後も敵の被弾移動を追ってサリアが滑る処理を修正。到達点をcontact通知前に確定し、振り抜きから既存の後退歩行へ接続する。旧版60条件中58失敗・最大48px → 修正版60成功・位置ずれ0px。短剣/聖剣は剣の低姿勢原画を共有し、4武器×3敵の12接触と槍8歩行キーを隔離描画。11月19日の全EditModeは154/155成功。槍の観測時刻を修正し、11月22日、対象7/7成功。原画内の全支持足/歩行IK・大槌低姿勢・遠隔敵・地面馴染み・実機/配布build・最終美術は別の残件。[正本](art/2026-11-19/PLANTED_CONTACT_REVIEW.md)。

### 2026-11-25　UE版の小役目押し

Unity版の枠内判定を参照し、第一停止で滑って取れない図柄を候補から除く。ステージ生成時のActorラベルとプレイ時の参照を合わせ、回転中の再レバーも抑止した。[検証と残件](UE5_ASSET_CATALOG.md#ue-tech-421)。

2026-11-26　UEの実プレイと課題予測を同じ BBBCore::SlipController に接続。停止済みの3位置・保留役・滑り上限を引き渡す。
2026-11-26　停止制御の接続後にUE 5.8ビルド成功。BigBonusBlitz.Coreの3件成功（20万Gで違反0、TechChallenge成功）。NullRHIで実行。
2026-11-26　UE本編の役・ライン・基礎払い出し計算をBBBCore::WinEvaluatorへ一本化。UE 5.8ビルド成功、NullRHIのCoreテスト3件成功、20万Gで違反0。実描画と保存復帰は今回未検証。

2026-11-26　ボーナス中ベルで正解払いを常に与えていた処理を修正。ナビなし・正解・不正解の払い出しとクレジットを回帰テスト。UE Core 4件成功。固定順20万Gの機械割84.49%、不変条件違反0。

### 2026-11-26 UE版の冒険とセーブ復帰（dev 426）

UE版の画面から移植済みコアを操作するよう変更。旧セーブの読み込み口は維持し、装備・素材・実績・呪いを追加保存。

隔離UE5.8のPIEで25G後のセーブ再読込差分0、製作・買い物・能力振り・契約の保存、力尽きて街へ戻り再出発後の1G精算を確認。通常時の累計Gはボーナス中に増えないため、再出発の検証は全精算を数える実績カウンターを使用。UE自動テスト4件成功（20万Gで不変条件違反0）、Unity側100万G検査成功。証跡 tools/play-core-qa/2026-11-26/v2/。
