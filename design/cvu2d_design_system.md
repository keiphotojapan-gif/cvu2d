---
name: "CVU2D Design System"
description: "Quiet, precision-crafted achromatic design system for CVU2D, combining Apple HIG spatial clarity, functional Liquid Glass layers, and native Jetpack Compose portability."
---

## Overview

CVU2Dは、次世代クロスプラットフォーム高速ファイル共有アプリケーションです。Apple Human Interface Guidelinesの空間的な一貫性、AirDropの直感的な操作性、macOSの機能美を融合し、情報と操作のみを中心に据えた静謐で精密なプロダクト品質を目指します。

- **Personality:** Quiet, precise, trustworthy, physically responsive.
- **Design Style:** iOS 27 Apple System Language — grouped neutral surfaces paired with Apple semantic blue (`#0088FF` / `#0091FF`), large Continuous Corners (`20px`, `28px`, `36px`, `44px`, capsule `9999px`), and dynamic, clear **Liquid Glass** (strictly limited to functional floating layers such as navigation bars, floating action docks, menus, and bottom sheets).
- **Target Platform:** Native mobile-first (Android Jetpack Compose port target, 390px–tablet/foldable responsive), Dark Mode primary with full Light Mode parity.

### Do's and Don'ts (Mandatory Constraints)

- **Do** construct the UI with Apple semantic surfaces (`#F2F2F7`/`#FFFFFF` in Light, `#000000`/`#1C1C1E`/`#2C2C2E` in Dark) and Apple system blue (`#0088FF` / `#0091FF`) for primary actions, active selections, and links.
- **Do** limit translucent Liquid Glass (`backdrop-blur`) strictly to floating functional layers (navigation bar, floating dock, menus, bottom sheets) without fixed opaque tints so underlying content colors refract naturally, and define a solid fallback for reduced-transparency / low-power devices.
- **Do** ensure every interactive tap target is at least `48x48px` (`48dp`) and screen horizontal padding is `20px` (`20dp`).
- **Do** use large, soft Apple Continuous Corners (`20px`, `28px`, `36px`, `44px`) and capsule shapes (`9999px`) for buttons and tab bars, preserving concentricity (`R_inner = max(0, R_outer - padding)`).
- **Don't** use purple/blue gradients, neon glows, futuristic blobs, decorative patterns, or excessive card-in-card nesting.
- **Don't** use emojis as icons, AI/magic/star metaphors, marketing headlines, or unrequested dashboard metrics/status badges.
- **Don't** display fake radar rings or fabricated distance/direction indicators for nearby devices when spatial coordinates are unavailable.

## Colors

Apple公式のHuman Interface Guidelines（Color）に準拠したセマンティックカラー体系を採用します。Light Modeは `#F2F2F7`（grouped background）＋ `#FFFFFF`（content surface）、Dark Modeは `#000000` ＋ `#1C1C1E` ＋ `#2C2C2E` で階層化し、主要文字は Light `#000000` / Dark `#FFFFFF`、補助テキスト・未選択アイコンは System Gray（`#636366` / `#98989D`）を使用します。

- **Primary Filled Button (`primary` / `on-primary`):** 青色の塗りつぶしボタン上の文字・アイコンはライト・ダーク両モードで常に白色（`#FFFFFF`）とし、`#0068D1`（押下時 `#0051A8` / `#0056B3`）との組み合わせで **5.39:1** のコントラスト比を確保します。
- **Selected Icons & Links (`tint`):** 通常背景および Liquid Glass 上の選択済みアイコン・リンク・アクティブタブ・フォーカスリングには System Blue（Light `#0068D1` / Dark `#2E9FFF`）を使用し、すべての背景上で **4.5:1以上**（Dark `#2E9FFF` は `#1C1C1E` 上で 6.33:1、`#2C2C2E` 上で 5.19:1）を維持します。
- **Interactive States & Liquid Glass Contrast:** `primary-pressed`、`tint-surface`、`disabled-bg` / `disabled-fg` をトークン化し、さらに Liquid Glass 上では背後の輝度に応じて前景色と不透明度を動的に調整して 4.5:1 以上の視認性を保ちます。
- **Semantic Status:** `success`、`warning`、`error` はAppleシステムカラーに準拠し、状態伝達専用として使用します。

```yaml
colors:
  light:
    primary: "#0068D1"
    primary-pressed: "#0051A8"
    on-primary: "#FFFFFF"
    tint: "#0068D1"
    tint-surface: "#E5F1FC"
    surface: "#F2F2F7"
    on-surface: "#000000"
    surface-secondary: "#FFFFFF"
    on-surface-secondary: "#000000"
    surface-elevated: "#FFFFFF"
    on-surface-elevated: "#000000"
    text-secondary: "#636366"
    text-tertiary: "#6C6C70"
    disabled-bg: "#E5E5EA"
    disabled-fg: "#6C6C70"
    separator: "#D1D1D6"
    success: "#1F7A34"
    on-success: "#FFFFFF"
    warning: "#B25E00"
    on-warning: "#FFFFFF"
    error: "#D70015"
    on-error: "#FFFFFF"
  dark:
    primary: "#0068D1"
    primary-pressed: "#0056B3"
    on-primary: "#FFFFFF"
    tint: "#2E9FFF"
    tint-surface: "#0F2740"
    surface: "#000000"
    on-surface: "#FFFFFF"
    surface-secondary: "#1C1C1E"
    on-surface-secondary: "#FFFFFF"
    surface-elevated: "#2C2C2E"
    on-surface-elevated: "#FFFFFF"
    text-secondary: "#98989D"
    text-tertiary: "#8E8E93"
    disabled-bg: "#2C2C2E"
    disabled-fg: "#8E8E93"
    separator: "#38383A"
    success: "#30D158"
    on-success: "#000000"
    warning: "#FF9F0A"
    on-warning: "#000000"
    error: "#FF5B51"
    on-error: "#000000"
```

## Typography

iOS 27純正アプリのタイポグラフィ基準（[Apple HIG — Typography](https://developer.apple.com/design/human-interface-guidelines/typography)）に準拠し、英数字は **SF Pro（SF Pro Display / SF Pro Text）**、日本語は **ヒラギノ角ゴシック（Hiragino Sans）** を基準とします。Android（Jetpack Compose）およびWebフォールバック環境では、ライセンス上利用可能かつ光学プロポーションが近い **Inter** ＋ **Noto Sans JP** を使用します。

- **統一フォントと等幅数字（Tabular Figures）:** 通信速度、ファイル容量、進捗率、残り時間、単位表記を含め、不自然な等幅フォント（`Red Hat Mono` 等）や独自フォントを廃止し、すべて同一のサンセリフ体＋`tabular-nums`（`font-variant-numeric: tabular-nums`）で数値更新時の横揺れを防ぎます。
- **ウェイトと光学バランス:** 過剰な太字を避け、Large Title のみ `700`（Bold）、見出し・主要ボタンは `600`（Semibold）、本文は `400`（Regular）、補助ラベルは `500`（Medium）に統一し、iOS準拠の字間（Tracking）と行間を設定します。

```yaml
typography:
  display-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Display, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 41px
    letterSpacing: -0.4px
  display-lg-mobile:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Display, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.36px
  headline-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Display, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.26px
  headline-md:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 17px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.24px
  body-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: -0.2px
  body-md:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: -0.15px
  label-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: -0.15px
  label-md:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: -0.08px
  label-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
  mono-md:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: -0.15px
  mono-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, SF Pro Text, Hiragino Sans, Inter, Noto Sans JP"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 17px
    letterSpacing: -0.08px
```

## Icons (SF Symbols)

全アイコンは [Apple SF Symbols](https://developer.apple.com/sf-symbols/) に準じた造形（`24×24` 基準、`1.85px` 均一線幅、丸みのある端部 `round` cap / `round` join、光学的バランスを揃えたベクターパス）で統一します。既存のアイコンサイズ（タブバー `27dp`、ナビ・リスト `24dp`、主要CTA `28dp`、補助 `18dp`）、配置、タップ領域（`48×48dp` 以上）は維持し、選択時は塗りつぶし（Fill）、未選択時は線画（Regular Outline）で明確に区別します。Android移植時はライセンス上利用可能なカスタムベクター（`ImageVector`）として同一の造形・線幅で実装します。

## Layout & Spacing

4dpを基本単位とし、4, 8, 12, 16, 20, 24, 32, 40dpを用途に応じて使用します。画面左右の基本余白（`page-margin`）は **20px（20dp）** に統一します。

- **Responsive Reflow:** モバイル（390px）は1カラムの縦スクロール＋下部フローティングナビゲーションを基本とし、タブレット（768px以上）や折りたたみ端末では2カラムまたはマスター・ディテール構造へ拡張します。
- **Safe Area & Tap Targets:** 上下セーフエリアを考慮し、すべてのインタラクティブ要素は最小 `48x48px`（`48dp`）のタップ領域、`-webkit-tap-highlight-color: transparent`、`touch-action: manipulation` を確保します。ホバー装飾は `@media (hover: hover)` に限定し、タッチ端末でのスティッキーホバーを防ぎます。

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  page-margin: 20px
  xl: 24px
  2xl: 32px
  3xl: 40px
```

## Elevation & Depth

奥行きは過度なドロップシャドウではなく、**トーナルレイヤー（`surface` → `surface-secondary` → `surface-elevated`）** と **機能的Liquid Glass** によって表現します。

- **Liquid Glass Layer & Optical Rim:** ナビゲーションバー、フローティング操作ドック、コンテキストメニュー、ボトムシートに限定して適用します。ガラス素材自体に固定の濃い塗りを付けず、`backdrop-filter: blur(28px) saturate(200%)` による高透過の屈折・適応輝度と、光学的なフレネル輪郭ハイライト（Light時は上端 `rgba(255,255,255,0.92)`・全周スペキュラーリム＋浮遊シャドウ `0 8px 32px rgba(0,0,0,0.08)`、Dark時は上端 `rgba(255,255,255,0.28)`・全周リム＋深層シャドウ `0 12px 36px rgba(0,0,0,0.45)`）により、背後のコンテンツの色彩と明暗に動的に反応してコンテンツから自然に浮き上がります。
- **GPU Layer Isolation:** 浮遊ガラス面や動的プログレスリングはオフスクリーンレイヤーキャッシュ（Compose `CompositingStrategy.Offscreen` / `drawWithCache`）で分離し、120fps描画時の不要な再合成を防ぎます。
- **Reduced Transparency / Low-Power Fallback:** 低性能端末または透明度を下げる設定時は、ぼかしと光学シェーダーを無効化し、`surface-elevated` の不透明サーフェス＋1pxセパレーター（`separator`）へフォールバックします。

## Shapes

Apple純正の iOS 27 デザイン言語に準拠した大きく柔らかな連続曲率角丸（Continuous Corner、`corner-shape: superellipse(1.25)`）を全コンポーネントで統一します。小型 `20dp`、標準 `28dp`、大型カード `36dp`、モーダル・ボトムシート `44dp` を基準とし、ボタン・タブバー・セグメントコントロールには高さの50%の半径を持つカプセル形状（`full: 9999px`）を使用します。入れ子構造では **同心角丸の原則（`R_inner = max(0, R_outer - padding)`）** に従い、外枠 `36px`＋`16px` パディングの内側には `20px`（`card-inner`）、カプセル外枠の内側には同心カプセルを配置します。

```yaml
rounded:
  sm: 20px
  card-inner: 20px
  DEFAULT: 28px
  md: 28px
  nav-inner: 9999px
  lg: 36px
  sheet: 44px
  full: 9999px
```

## Motion & Micro-interaction

Appleの「Designing Fluid Interfaces」および中断可能UI原則に基づき、物理演算によるスプリングアニメーションと中断・反転可能なトランジションを基本とします。

- **Response & 1:1 Tracking:** タップした瞬間に反応し、ドラッグやスワイプでは指の動きに1:1で追従します。ジェスチャー進行率 `fraction ∈ [0, 1]` をクランプ補間（Clamped Lerp）して背景ディム・角丸・ブラー強度を同期させます。
- **Interruptibility & Reversibility:** すべての遷移はアニメーション途中でも即座に中断・反転でき、現在位置と速度（`Velocity`）を引き継いでリターゲットします（連続タップで先頭へ巻き戻る `@keyframes` や `animate()` の再始動を禁止し、CSS `transition` または物理 `Animatable` を使用）。
- **Spring Physics (60–120fps):** 通常時の減衰比は `1.0`（臨界減衰・`stiffness: 400`）、慣性を伴う操作（ボトムシートのフリック等）では `0.8`（`stiffness: 380`）、タップ反応は `1.0`（`stiffness: 1500`）を使用し、120fps（8.3msフレーム予算）で滑らかに収束させます。
- **Restraint & Off-Thread Discipline:** ループアニメーションや待機を強制する演出は排除し、`prefers-reduced-motion`（Android `ANIMATOR_DURATION_SCALE == 0f`）時は即時切替へフォールバックします。画像デコードや符号生成はメインスレッドから分離します。

```yaml
motion:
  tap-response:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.23, 1, 0.32, 1)
  sheet-enter:
    duration: 360ms
    delay: 0ms
    timingFunction: cubic-bezier(0.32, 0.72, 0, 1)
  sheet-exit:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.32, 0, 0.67, 0)
  state-transition:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** 静かで明晰、簡潔。誇張や宣伝文句（「革新的な」「シームレスに」等）を一切使わず、事実と操作結果だけを伝えます。
- **Terminology:** 専門的な通信プロトコル用語（Wi-Fi Direct, BLE, mDNS等）は通常画面に表示せず、「近くの端末」「自分の端末」「信頼済み端末」といったユーザー視点の言葉に統一します。
- **Action Labels:** 曖昧な「OK」「送信」ではなく、「受け入れる」「辞退する」「共有先を選択」「転送を一時停止」など具体的な動詞句を用います。
- **Numbers & Units:** 容量（`128.4 MB`）、速度（`142.8 MB/s`）、時間（`残り 0:12`）は常に等幅数字（`tabular-nums`）で統一します。

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **List** → `@components/list.html` — `list-single`, `list-two-line`, `list-leading-icon`, `list-trailing-action`, `list-interactive`, `list-interactive-2`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Toggle** → `@components/toggle.html` (`components/toggle.css`) — `toggle-switch` (`64×28dp` カプセルトラック、`38×24dp` カプセルノブ、Apple System Green `#34C759`/`#30D158`、押下時 Liquid Glass 変形・1:1 ドラッグ・中断可能スプリング)
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

## iOS 27 Navigation, Safe Area & Brand Rules

- **Edge-to-Edge & Dynamic Safe Area (`+14dp` Contract):**
  - すべての画面は背景・コンテンツを画面上下左右の端まで連続させる Edge-to-Edge 構造を採用します（アプリ内で OS ステータスバーを重複描画しない）。
  - 上部ナビゲーション（`.cvu-nav-shell`）は `padding-top: calc(env(safe-area-inset-top, 0px) + 14px)`、メインコンテンツ開始位置（`.cvu-main-with-nav`）は `padding-top: calc(env(safe-area-inset-top, 0px) + 84px)`、スクロールエッジ（`.cvu-scroll-edge-top`）は `height: calc(env(safe-area-inset-top, 0px) + 96px)` とし、時計・バッテリー・Dynamic Island との重複を完全に排除します。
  - 左右マージンは `max(16px, env(safe-area-inset-left/right))`、上部ボタンはすべて `w-12 h-12 rounded-full`（48×48dp の正円、`.squircle` なし）で垂直位置を統一します。
- **Brand Logo Placement:**
  - `CVU2D` ブランドワードマークは **Home** のナビゲーション領域と **Settings（アプリ情報）**・**Onboarding** に限定し、下層画面のヘッダーには機械的に配置しません。
- **Dialog & Overlay Taxonomy:**
  - **Apple Alert (`role="alertdialog"`, `.cvu-alert-card`):** 破壊的確認（鍵再生成、信頼済み端末解除、履歴全削除）やエラー通知（光学符号読み取り失敗）に使用。
  - **Liquid Glass Detail Sheet (`role="dialog"`, `rounded-t-sheet`):** 設定詳細、ファイルプレビュー、端末詳細・名前変更、オフライン光学共有、認証完了に使用。右上に正円 `close`（閉じる）ボタンを配置。
  - **Action Sheet (`role="dialog"`):** 複数選択肢（一時受信許可の有効時間、履歴の削除対象選択）に使用。最下段に「キャンセル」ボタンを分離配置（閉じるボタンと役割を明確に区別）。
- **Navigation & Swipe Back:**
  - 下層画面は左上に iOS 27 標準の戻るボタン（`chevron_left`）またはモーダル閉じるボタン（`close`）を配置し、画面左端からのスワイプバック（`data-swipe-back="true"`）に 1:1 で追従します。

## Complete Screen Transition Map & State Matrix

すべての画面は Dark Mode / Light Mode の双方で完全な双方向遷移とインタラクティブ状態を実装済みです：

| Screen (`Dark` / `Light`) | Primary Outbound Transitions | Interactive States & Overlays |
| --- | --- | --- |
| **Home** (`Home` / `HomeLight`) | `ファイルを選択` → FilePicker / `近くの端末` → FilePicker / `クリップボードを共有` → Transferring / `共有リンクを生成` → LinkShare / `受信リクエストを確認` → ReceiveApproval / `履歴` → History / `端末管理` → Devices / `設定` → Settings / `光学認証` → OpticalAuth | 下部 Liquid Glass タブバー（1:1ドラッグ追従・スプリング吸着）、受信待機ステータス |
| **FilePicker** (`FilePicker` / `FilePickerLight`) | `共有先を選択` → RecipientPicker / `戻る` → Home | カテゴリセグメントフィルター（`URL` タブ等で `#file-empty-state` 「該当する項目がありません」）、選択チップタップ → `#file-preview-sheet`（MIME / SHA-256 / 選択解除） |
| **RecipientPicker** (`RecipientPicker` / `RecipientPickerLight`) | `転送開始` → Transferring / `光学認証` → OpticalAuth / `リンク生成` → LinkShare / `グループ共有` → GroupShare / `戻る` → FilePicker | 近接端末リスト選択、接続方式切り替え、信頼済みバッジ |
| **OpticalAuth** (`OpticalAuth` / `OpticalAuthLight`) | `閉じる` → Home / `転送を開始する` → Transferring | スキャン/符号表示切替、フラッシュライト、ピントロック、`#optical-offline-sheet`（オフライン小容量共有）、`#optical-success-sheet`（認証完了）、`#optical-error-alert`（読み取りエラー） |
| **Transferring** (`Transferring` / `TransferringLight`) | `詳細を見る` → TransferDetail / `ホームへ` / `キャンセル` → Home | リアルタイム進捗・速度（`tabular-nums`）、一時停止/再開、中断確認アラート、進捗リングタップによる 100% 完了状態プレビュー |
| **ReceiveApproval** (`ReceiveApproval` / `ReceiveApprovalLight`) | `受け入れる` → Transferring / `辞退する` → Home | 送信元認証状態、ファイル行タップ → `#recv-preview-sheet`（ファイル詳細プレビュー）、保存先選択 |
| **History** (`History` / `HistoryLight`) | 履歴項目タップ → TransferDetail / `ホーム` → Home / `端末管理` → Devices / `設定` → Settings | 種別フィルター、`消去` → `#history-action-sheet` → `#history-clear-alert` → `#history-empty-state`（再読み込み → `#history-loading`） |
| **TransferDetail** (`TransferDetail` / `TransferDetailLight`) | `再送` → RecipientPicker / `共有リンク` → LinkShare / `履歴を削除` → History / `戻る` → History | SHA-256 検証ステータス、ファイル行タップ → `#file-verify-sheet`、削除確認 → `#delete-history-alert` |
| **Devices** (`Devices` / `DevicesLight`) | `QRコード認証` → OpticalAuth / `ホーム` → Home / `履歴` → History / `設定` → Settings | `端末名` → `#device-sheet`、`一時受信許可` → `#temp-action-sheet`、登録端末タップ → 詳細シート（自動受信 `.cvu-switch`・サイズ上限・登録解除アラート `#device-alert` → `#trusted-empty-state`） |
| **Settings** (`Settings` / `SettingsLight`) | `状態・例外表示一覧` → TransferStates / `初期設定ウィザードを再表示` → Onboarding / `戻る` → Home | テーマ切替（Dark/Light/System）、全 7 設定項目 → `#settings-sheet`（`.cvu-switch`・セグメント）、鍵再生成アラート `#settings-alert`、CVU2D アプリ情報 |
| **Onboarding** (`Onboarding` / `OnboardingLight`) | `CVU2D をはじめる` → Home / `スキップ` → Home | 端末名空欄バリデーション、3種の権限行（近くのデバイス検出・カメラ・ファイルとメディア）タップ → `#permission-alert`（許可/許可しない でバッジ即時更新） |
| **LinkShare** (`LinkShare` / `LinkShareLight`) | `ブラウザ受信プレビュー` → BrowserReceive / `QRで共有` → OpticalAuth / `戻る` → RecipientPicker | パスコード保護 `.cvu-switch`・再生成、有効期限 Action Sheet (`#link-expiry-sheet`)、回数制限 Action Sheet (`#link-limit-sheet`)、共有シート (`#link-share-sheet`)、リンク無効化アラート (`#link-revoke-alert`) |
| **BrowserReceive** (`BrowserReceive` / `BrowserReceiveLight`) | `CVU2D アプリで開く` → Home | 状態切替（`通常受信` / `パスコード保護` `#passcode-gate-view` / `有効期限切れ` `#expired-link-view`）、個別ファイル保存シート (`#browser-file-sheet`)、一括ダウンロード進捗 |
| **GroupShare** (`GroupShare` / `GroupShareLight`) | `一斉送信を開始` → Transferring / `戻る` → RecipientPicker | メンバー行タップ → `#member-sheet`（再送信/除外）、グループ送信中止アラート (`#cancel-group-alert`) |
| **TransferStates** (`TransferStates` / `TransferStatesLight`) | `戻る` → Settings | ローディング、空状態、オフライン、権限不足、暗号鍵不一致、転送エラーの全例外デザイン一覧 |


