# CVU2D — Kotlin / Jetpack Compose & モーション実装仕様

本ドキュメントは、`DESIGN.md` および各画面HTMLプロトタイプを **Kotlin / Jetpack Compose** による完全ネイティブAndroidアプリへ移植するための実装仕様です。外部UI/アニメーションライブラリやWebViewに依存せず、Android標準の Compose Animation・Graphics・AGSL (`RuntimeShader`) のみで 60〜120fps の物理演算モーションと光学Liquid Glassを実現します。

---

## 1. 参照OSS技術の評価・ライセンス適合性と選択的採用

| リポジトリ | ライセンス | 適合性 | 採用した技術要素（Compose / Web変換） | 除外した要素 |
| :--- | :--- | :--- | :--- | :--- |
| `juliangarnier/anime` | MIT | 互換 | 中断・反転可能なタイムライン、スプリング／スタガー計算（最大35ms×4項目） | DOM/CSS依存のランタイム |
| `blender/blender` | GPL-3.0 | **数式のみ参照**（コード流用禁止） | Schlickフレネル反射（`F0=0.04`）、スネルの法則に基づく周縁屈折の数学モデル | GPLコード、3Dメッシュ／過剰なレイトレーシング |
| `airbnb/lottie-web` | MIT | 互換 | `setDirection(-1)` 相当の双方向反転・サブフレーム補間・セグメント制御思想 | 重厚なAE JSONパーサー（標準UIにはCompose `Animatable` を使用） |
| `konvajs/konva` | MIT | 互換 | オフスクリーンレイヤーキャッシュ（`CompositingStrategy.Offscreen`）とヒット領域分離 | JS Canvas2Dシーングラフ |
| `lume/lume` | MIT | 互換 | GPUトランスフォーム専用プロパティ（`translation`, `scale`, `alpha`）へのアニメーション限定 | WebGL/CSS3D DOM要素 |
| `ManimCommunity/manim` | MIT | 互換 | 単一 `ValueTracker` 型の状態駆動補間（進捗率・ドラッグ率から全要素を同期描画） | 動画レンダリングパイプライン |
| `mattdesl/gifenc` | MIT | 互換 | ゼロアロケーションのバッファ再利用・ワーカースレッド分離（UIスレッド8.3ms予算厳守） | GIFエンコーダ本体 |
| `jonobr1/two.js` | MIT | 互換 | `PathMeasure` による正規化パス区間描画（`0f..1f` トリム）とインスタンス再利用 | Webマルチバックエンド抽象化 |
| `flohoeller/affectui` | MIT | 互換 | `tabular-nums` 数値遷移、Container Query的アダプティブ設計、`prefers-reduced-motion` | AIエージェント向け装飾・カード過多構造 |
| `remotion-dev/skills` | 商用条項あり | **設計原則のみ参照** | クランプ済み連続補間（`lerp` + `coerceIn(0f, 1f)`）による1:1ジェスチャー同期 | Remotionランタイム |

> **未解決URLについて:** `t.co/k0qnmGg4Do`, `t.co/i04L0wpaWS`, `t.co/MqHIwhaGhj`, `t.co/kfJVxOLOBG` はネットワーク制限により取得不可だったため、上記10件の検証済みリポジトリのみを根拠として反映しています。

---

## 2. 物理演算スプリング & 中断・反転可能なジェスチャー仕様

Apple「Designing Fluid Interfaces」に準拠し、固定時間イージングを排して **Compose `Animatable` + `spring()`** を基本とします。

### 2.1 スプリング定数（`CvU2DSprings`）

```kotlin
package app.cvu2d.ui.motion

import android.provider.Settings
import androidx.compose.animation.core.Spring
import androidx.compose.animation.core.AnimationSpec
import androidx.compose.animation.core.snap
import androidx.compose.animation.core.spring
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.platform.LocalContext

object CvU2DSprings {
    // 通常状態遷移（タブ切替、選択状態、進捗更新）：オーバーシュートなし
    val Standard = spring<Float>(
        dampingRatio = Spring.DampingRatioNoBouncy, // 1.0f
        stiffness = 400f
    )

    // 慣性を伴う操作（ボトムシート、スワイプ解放）：指の初速を引き継ぐ
    val GestureRelease = spring<Float>(
        dampingRatio = 0.8f,
        stiffness = 380f
    )

    // タップ反応（ボタン押下スケール 0.97f）
    val TapResponse = spring<Float>(
        dampingRatio = Spring.DampingRatioNoBouncy,
        stiffness = 1500f
    )
}

@Composable
fun rememberReducedMotion(): Boolean {
    val context = LocalContext.current
    return remember(context) {
        Settings.Global.getFloat(
            context.contentResolver,
            Settings.Global.ANIMATOR_DURATION_SCALE,
            1f
        ) == 0f
    }
}

fun <T> AnimationSpec<T>.orSnap(reducedMotion: Boolean): AnimationSpec<T> =
    if (reducedMotion) snap() else this
```

### 2.2 1:1 指追従 & 中断・反転可能なボトムシート制御（`ReceiveApprovalSheet`）

アニメーション進行中にユーザーがシートを再度掴んだ場合、`snapTo()` で即座に現在位置へ吸着して追従を再開し、離した瞬間の `Velocity` を `animateTo(..., initialVelocity = velocity)` へ引き継ぎます。

```kotlin
@Composable
fun InterruptibleBottomSheetContainer(
    expandedOffsetPx: Float,
    dismissedOffsetPx: Float,
    onDismissed: () -> Unit,
    content: @Composable (dragProgress: Float) -> Unit
) {
    val scope = rememberCoroutineScope()
    val reducedMotion = rememberReducedMotion()
    val offsetY = remember { Animatable(expandedOffsetPx) }
    val velocityTracker = remember { VelocityTracker() }

    // ValueTracker / Clamped Lerp: 0f(全開) .. 1f(閉鎖)
    val dragProgress = ((offsetY.value - expandedOffsetPx) /
        (dismissedOffsetPx - expandedOffsetPx).coerceAtLeast(1f)).coerceIn(0f, 1f)

    Box(
        modifier = Modifier
            .graphicsLayer { translationY = offsetY.value }
            .pointerInput(expandedOffsetPx, dismissedOffsetPx) {
                detectVerticalDragGestures(
                    onDragStart = {
                        velocityTracker.resetTracking()
                        scope.launch { offsetY.stop() } // 進行中モーションを即座に中断
                    },
                    onVerticalDrag = { change, dragAmount ->
                        change.consume()
                        velocityTracker.addPosition(change.uptimeMillis, change.position)
                        scope.launch {
                            // 上方向へのオーバードラッグにはゴム抵抗（0.25x）を適用
                            val next = if (offsetY.value + dragAmount < expandedOffsetPx) {
                                offsetY.value + dragAmount * 0.25f
                            } else {
                                (offsetY.value + dragAmount).coerceAtMost(dismissedOffsetPx)
                            }
                            offsetY.snapTo(next)
                        }
                    },
                    onDragEnd = {
                        val velocityY = velocityTracker.calculateVelocity().y
                        val shouldDismiss = velocityY > 900f || dragProgress > 0.42f
                        val target = if (shouldDismiss) dismissedOffsetPx else expandedOffsetPx
                        scope.launch {
                            offsetY.animateTo(
                                targetValue = target,
                                initialVelocity = velocityY,
                                animationSpec = CvU2DSprings.GestureRelease.orSnap(reducedMotion)
                            )
                            if (shouldDismiss) onDismissed()
                        }
                    }
                )
            }
    ) {
        content(dragProgress)
    }
}
```

---

## 3. Liquid Glass 光学屈折・フレネル反射（AGSL `RuntimeShader`）

API 33+（Android 13以上）では、`RenderEffect.createBlurEffect` に加え、**AGSL (`RuntimeShader`)** で周縁の微細な屈折と Schlick フレネル近似によるスペキュラーハイライト境界を1パスで描画します。API 31–32 は標準ブラー、低負荷モード／透明度低下設定時は不透明サーフェスへフォールバックします。

```kotlin
// AGSL: 光学的周縁屈折 + Schlick Fresnel リムハイライト（Blender数式モデル準拠・外部依存なし）
private const val LIQUID_GLASS_AGSL = """
uniform shader content;
uniform float2 resolution;
uniform float cornerRadius;
uniform float rimAlpha;

float sdRoundedBox(float2 p, float2 b, float r) {
    float2 q = abs(p) - b + r;
    return min(max(q.x, q.y), 0.0) + length(max(q, 0.0)) - r;
}

half4 main(float2 fragCoord) {
    float2 halfSize = resolution * 0.5;
    float2 p = fragCoord - halfSize;
    float dist = sdRoundedBox(p, halfSize, cornerRadius);

    // 角丸エッジ付近（内側12px）のみ微細に法線方向へ屈折サンプリング
    float edgeFactor = smoothstep(-14.0, 0.0, dist);
    float2 normalDir = normalize(p + float2(0.0001));
    float2 refractedCoord = fragCoord - normalDir * (edgeFactor * 2.2);
    half4 base = content.eval(refractedCoord);

    // Schlick Fresnel 近似: 上端ほど強い控えめなスペキュラーリム
    float topBias = clamp(1.0 - (fragCoord.y / resolution.y) * 1.4, 0.15, 1.0);
    float rimLine = smoothstep(-1.5, 0.0, dist) * (1.0 - smoothstep(0.0, 1.0, dist));
    half3 rimColor = half3(1.0, 1.0, 1.0) * (rimLine * rimAlpha * topBias);

    return half4(base.rgb + rimColor, base.a);
}
"""
```

```kotlin
@Composable
fun Modifier.cvu2dLiquidGlass(
    cornerRadiusDp: Dp,
    isDarkTheme: Boolean,
    reducedTransparency: Boolean
): Modifier {
    if (reducedTransparency || Build.VERSION.SDK_INT < Build.VERSION_CODES.S) {
        return this
            .background(
                color = if (isDarkTheme) Color(0xFF2C2C2E) else Color(0xFFFFFFFF),
                shape = RoundedCornerShape(cornerRadiusDp)
            )
            .border(
                width = 1.dp,
                color = if (isDarkTheme) Color(0xFF38383A) else Color(0xFFD1D1D6),
                shape = RoundedCornerShape(cornerRadiusDp)
            )
    }

    val density = LocalDensity.current
    val radiusPx = with(density) { cornerRadiusDp.toPx() }
    val blurPx = with(density) { 24.dp.toPx() }

    return this
        .graphicsLayer {
            // Konva型レイヤー分離：120fpsスクロール時の再コンポーズを遮断
            compositingStrategy = CompositingStrategy.Offscreen
            clip = true
            shape = RoundedCornerShape(cornerRadiusDp)
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
                val blur = RenderEffect.createBlurEffect(blurPx, blurPx, Shader.TileMode.CLAMP)
                val shader = RuntimeShader(LIQUID_GLASS_AGSL).apply {
                    setFloatUniform("resolution", size.width, size.height)
                    setFloatUniform("cornerRadius", radiusPx)
                    setFloatUniform("rimAlpha", if (isDarkTheme) 0.16f else 0.35f)
                }
                val glass = RenderEffect.createRuntimeShaderEffect(shader, "content")
                renderEffect = RenderEffect.createChainEffect(glass, blur).asComposeRenderEffect()
            } else {
                renderEffect = RenderEffect
                    .createBlurEffect(blurPx, blurPx, Shader.TileMode.CLAMP)
                    .asComposeRenderEffect()
            }
        }
        .background(
            color = if (isDarkTheme) Color(0xCC1C1C1E) else Color(0xD9FFFFFF)
        )
}
```

---

## 4. 120fps 描画最適化 & ゼロアロケーション・プログレス描画

`two.js` の正規化パス区間描画および `gifenc` のバッファ再利用思想を、Compose の `drawWithCache` + `PathMeasure` に適用し、転送中リング描画のフレーム毎 `Path` 再生成をゼロにします。

```kotlin
@Composable
fun TransferProgressRing(
    progress: Float, // 0f..1f
    trackColor: Color,
    indicatorColor: Color,
    modifier: Modifier = Modifier
) {
    val animatedProgress by animateFloatAsState(
        targetValue = progress.coerceIn(0f, 1f),
        animationSpec = CvU2DSprings.Standard,
        label = "transfer_progress"
    )

    Spacer(
        modifier = modifier.drawWithCache {
            val stroke = Stroke(width = 4.dp.toPx(), cap = StrokeCap.Round)
            val fullCircle = Path().apply {
                addOval(Rect(Offset.Zero, size).deflate(stroke.width / 2f))
            }
            val pathMeasure = PathMeasure().apply { setPath(fullCircle, forceClosed = false) }
            val segmentPath = Path()

            onDrawBehind {
                drawPath(fullCircle, color = trackColor, style = stroke)
                segmentPath.reset()
                pathMeasure.getSegment(
                    startDistance = 0f,
                    stopDistance = pathMeasure.length * animatedProgress,
                    destination = segmentPath,
                    startWithMoveTo = true
                )
                drawPath(segmentPath, color = indicatorColor, style = stroke)
            }
        }
    )
}
```

---

## 5. アダプティブレイアウト & セーフエリア対応（WindowInsets）

- **Edge-to-Edge とレイヤー分離:** `enableEdgeToEdge()`（`SystemBarStyle.auto`）を有効化し、**背景・コンテンツレイヤー**（画面端まで連続描画）と**操作レイヤー**（Floating Liquid Glass ナビゲーション・ドック・シート）を明確に分離する。
- **動的 Safe Area Insets 適用:** 固定パディングや偽のステータスバー生成・帯状の背景分断・二重余白を禁止し、端末形状に応じた Android 標準 `WindowInsets` を動的に適用する。
  - `WindowInsets.safeDrawing`（ステータスバー＋ナビゲーションバー＋`displayCutout`＋`ime`）を操作レイヤー（戻るボタン、フラッシュライト、タイトル、ボトムタブバー、シート下部ボタン）のオフセットに使用する。
  - `WindowInsets.safeGestures` を画面端スワイプバックおよびジェスチャー領域と競合しないよう考慮する。
  - `WindowInsets.displayCutout` により Dynamic Island / パンチホール / ノッチ領域と操作要素の重なりを防止する。
  - `WindowInsets.ime` により入力時のキーボード出現に追従させる。
- **基本余白:** 画面左右は常に `20.dp`（＋`safeDrawing` の左右インセット）、最小タップ領域は `48.dp x 48.dp`。
- **スレッド分離:** サムネイル生成・ハッシュ検証・光学符号エンコードは `Dispatchers.Default` 上で実行し、メインスレッドの 8.3ms（120Hz）フレーム予算を侵害しない。

---

## 6. 同心スクワークル・スクロール連動ヘッダー・エッジケースQA仕様

### 6.1 同心角丸（Concentric Continuous Corner）と角丸規約
- **連続曲率:** Webプロトタイプの `corner-shape: superellipse(1.25)`（Apple Continuous Corner相当）に対応し、Compose では連続曲率角丸（`RoundedCornerShape` + `AbsoluteRoundedCornerShape` またはG2連続曲率 `Shape`）を適用する。小型 `20.dp`、標準 `28.dp`、大型カード `36.dp`、モーダル・ボトムシート `44.dp`、ボタン・タブバーは高さ50%のカプセル形状（`CircleShape` / `9999.px`）を基準とする。
- **同心半径公式:** 内側要素の角丸 = 外側容器の角丸 − パディング（`r_inner = max(0.dp, r_outer - padding)`）。
  - Liquid Glass 3タブボトムドック: 外側カプセル（`CircleShape`）＋内側パディング `4.dp` → アクティブタブも同心カプセル（`CircleShape`）。
  - 大型カード／インセット要素: 外側 `36.dp` ＋ 内側パディング `16.dp` → 内側要素 `20.dp`（`card-inner`）。

### 6.2 スクロール連動 Liquid Glass ヘッダー
- 画面最上部（`scrollY <= 4.dp`）ではヘッダー下端のセパレーターを透明（`alpha = 0f`）に保ち、コンテンツとの一体感を優先する。
- スクロール開始後（`scrollY > 4.dp`）のみ `animateColorAsState`（`200ms`）で `separator` 境界線（`60%` 不透明度）を立ち上げ、背面スクロール時の視認性を確保する。

### 6.3 中断可能なタップ応答（Interruptible Press）
- 連続タップ時に再起動してチラつくワンショットアニメーション（Web側 `el.animate()` 等）は禁止し、Compose では `MutableInteractionSource` の `collectIsPressedAsState()` と `animateFloatAsState(targetValue = if (isPressed) 0.97f else 1f, animationSpec = CvU2DSprings.TapResponse.orSnap(reducedMotion))` により、任意のタイミングでの離脱・再押下を物理的に連続反転させる。
- モバイル実機での不要なタップハイライトやダブルタップズームを抑制し、ホバー演出はポインティングデバイス環境（`@media (hover: hover)` 相当）のみに限定する。

### 6.4 動的テキスト・数値・ゼロ状態のオーバーフロー対策
- すべての動的リスト行（ファイル名、端末名、時刻、転送速度）には `Modifier.weight(1f)`（Web側 `min-w-0 flex-1`）と `maxLines = 1, overflow = TextOverflow.Ellipsis` を設定し、末尾のアイコン・容量・バッジには固定幅（`shrink-0`）を保証して潰れを防ぐ。
- 転送速度・ファイルサイズ・経過時間・カウントダウン等の数値表示には等幅数字（`fontFeatureSettings = "tnum"` / `tabular-nums`）を必須とし、120fps更新時の横揺れをゼロにする。

---

## 7. 画面遷移図・状態遷移図・要素別インタラクション対応表

### 7.1 画面遷移図（Navigation Graph）

```mermaid
flowchart TD
  Onboarding["Onboarding (初期設定)"] -->|"はじめる / スキップ"| Home["Home (ホーム)"]
  Home -->|"タブ: 履歴"| History["History (送受信履歴)"]
  Home -->|"タブ: 端末管理"| Devices["Devices (端末管理)"]
  Home -->|"設定"| Settings["Settings (各種設定)"]
  Home -->|"光学認証"| OpticalAuth["OpticalAuth (光学認証)"]
  Home -->|"ファイルを選択 / 近くの端末"| FilePicker["FilePicker (ファイル選択)"]
  Home -->|"クリップボードを共有"| Transferring["Transferring (転送中)"]
  Home -->|"共有リンクを生成"| LinkShare["LinkShare (共有リンク生成)"]
  Home -->|"受信リクエストを確認"| ReceiveApproval["ReceiveApproval (受信承認)"]

  FilePicker -->|"共有先を選択"| RecipientPicker["RecipientPicker (共有相手選択)"]
  RecipientPicker -->|"転送開始"| Transferring
  RecipientPicker -->|"光学認証"| OpticalAuth
  RecipientPicker -->|"リンク生成"| LinkShare
  RecipientPicker -->|"グループ共有"| GroupShare["GroupShare (グループ共有)"]

  GroupShare -->|"一斉送信を開始"| Transferring
  OpticalAuth -->|"認証成功 → 転送を開始する"| Transferring
  ReceiveApproval -->|"受け入れる"| Transferring
  ReceiveApproval -->|"辞退する"| Home

  Transferring -->|"完了 → 詳細を見る"| TransferDetail["TransferDetail (転送詳細)"]
  Transferring -->|"完了 → ホームへ / 中断"| Home

  History -->|"履歴項目タップ"| TransferDetail
  TransferDetail -->|"再送"| RecipientPicker
  TransferDetail -->|"共有リンク"| LinkShare
  TransferDetail -->|"削除確認後"| History

  LinkShare -->|"ブラウザ受信プレビュー"| BrowserReceive["BrowserReceive (ブラウザ受信)"]
  LinkShare -->|"QRで共有"| OpticalAuth
  BrowserReceive -->|"CVU2D アプリで開く"| Home

  Devices -->|"QRコード認証"| OpticalAuth
  Settings -->|"状態・例外表示一覧"| TransferStates["TransferStates (状態別・例外デザイン)"]
  Settings -->|"初期設定ウィザードを再表示"| Onboarding
```

### 7.2 状態遷移図（Transfer & Auth State Machine）

```mermaid
stateDiagram-v2
  [*] --> Idle: Home 受信待機中
  Idle --> SelectingFiles: ファイルを選択
  SelectingFiles --> SelectingRecipient: 共有先を選択
  SelectingRecipient --> Authenticating: 光学認証 / 鍵検証
  Authenticating --> Transferring: 認証成功
  Authenticating --> ErrorAlert: 読み取り失敗 / 鍵不一致
  ErrorAlert --> Authenticating: 再試行
  Idle --> ReceiveApproval: 外部からの受信リクエスト
  ReceiveApproval --> Transferring: 受け入れる
  ReceiveApproval --> Idle: 辞退する
  Transferring --> Paused: 一時停止
  Paused --> Transferring: 再開
  Transferring --> Completed: 100% 完了
  Transferring --> Cancelled: 中断確認アラートで確定
  Completed --> Idle: ホームへ戻る
  Cancelled --> Idle: ホームへ戻る
```

### 7.3 要素別インタラクション・遷移対応表

| 画面 | 操作要素 | UI種類 / コンポーネント | 遷移先・表示変化 |
| --- | --- | --- | --- |
| **Home** | 近くの端末タイル / `ファイルを選択` | Navigation Push | `FilePicker` |
| **Home** | `クリップボードを共有` | Navigation Push | `Transferring` |
| **Home** | `共有リンクを生成` | Navigation Push | `LinkShare` |
| **Home** | `受信リクエストを確認` | Modal Sheet | `ReceiveApproval` |
| **Home** | 上部 `光学認証` / `設定` | Modal / Push | `OpticalAuth` / `Settings` |
| **Home** | 下部タブバー（ホーム / 履歴 / 端末管理） | Liquid Glass Pill Drag + Tab Switch | `Home` / `History` / `Devices` |
| **FilePicker** | カテゴリセグメント (`すべて`〜`URL`) | Segmented Control | リスト絞り込み（0件時 `#file-empty-state` 表示） |
| **FilePicker** | 選択済みファイルチップ | Liquid Glass Detail Sheet | `#file-preview-sheet`（SHA-256・MIME・選択解除） |
| **FilePicker** | `共有先を選択` | Navigation Push | `RecipientPicker` |
| **RecipientPicker** | 端末カード / `グループ共有` / `リンク生成` / `光学認証` | Selection / Push | `Transferring` / `GroupShare` / `LinkShare` / `OpticalAuth` |
| **OpticalAuth** | モード切替 / フラッシュライト / ピントロック | Segmented / Toggle Button | スキャン↔符号表示切替、Torch制御 |
| **OpticalAuth** | オフライン共有 / 読み取り完了 / 読み取りエラー | Sheet / Alert | `#optical-offline-sheet` / `#optical-success-sheet` / `#optical-error-alert` |
| **Transferring** | 進捗リング / `一時停止` / `キャンセル` | Interactive Ring / Alert | 100%完了プレビュー / 一時停止トグル / 中断確認アラート |
| **ReceiveApproval** | ファイル行 / `受け入れる` / `辞退する` | Detail Sheet / Action | `#recv-preview-sheet` / `Transferring` / `Home` |
| **History** | 種別フィルター / `消去` / 再読み込み | Segmented / Action Sheet / Alert | `#history-action-sheet` → `#history-clear-alert` → `#history-empty-state` ↔ `#history-loading` |
| **TransferDetail** | ファイル行 / `履歴を削除` / `再送` | Detail Sheet / Alert / Push | `#file-verify-sheet` / `#delete-history-alert` → `History` / `RecipientPicker` |
| **Devices** | 端末名 / 一時受信許可 / 登録端末行 | Sheet / Action Sheet / Alert | `#device-sheet` / `#temp-action-sheet` / `#device-alert` → `#trusted-empty-state` |
| **Settings** | テーマ切替 / 各設定項目 / 鍵再生成 / 一覧 / ウィザード | Segmented / Sheet / Alert / Push | `#settings-sheet` / `#settings-alert` / `TransferStates` / `Onboarding` |
| **Onboarding** | 権限行3種 / `CVU2D をはじめる` | System Permission Alert / Validation | `#permission-alert`（許可状態を即時更新）、端末名空欄バリデーション、`Home` |
| **LinkShare** | パスコード `.cvu-switch` / 有効期限 / 回数制限 / 共有 / 無効化 | Switch / Action Sheet / Share Sheet / Alert | `#link-expiry-sheet` / `#link-limit-sheet` / `#link-share-sheet` / `#link-revoke-alert` |
| **BrowserReceive** | 状態切替 / ファイル行 / 一括ダウンロード | State Switcher / Detail Sheet | `通常受信` / `#passcode-gate-view` / `#expired-link-view` / `#browser-file-sheet` |
| **GroupShare** | メンバー行 / `グループ送信を中止` / `一斉送信を開始` | Detail Sheet / Alert / Push | `#member-sheet` / `#cancel-group-alert` / `Transferring` |

---

## 8. ネイティブ iOS / Android (Compose) 固有機能の実装仕様

Web プロトタイプでは再現できない OS ネイティブ機能について、実機実装時の仕様を以下に定義する。

1. **OS 権限ダイアログ (`Onboarding` / `OpticalAuth` / `Devices`)**
   - **iOS:** `NSCameraUsageDescription`（光学認証スキャン）、`NSLocalNetworkUsageDescription`（近接端末検出）、`NSPhotoLibraryUsageDescription`（メディア選択）。初回拒否時は設定アプリへのディープリンク（`UIApplication.openSettingsURLString`）を案内する Alert を表示。
   - **Android (Compose):** `Accompanist Permissions` または `rememberLauncherForActivityResult(RequestMultiplePermissions())` で `CAMERA`、`NEARBY_WIFI_DEVICES`（API 33+）/ `ACCESS_FINE_LOCATION`、`READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` を要求。
2. **システム共有シート (`LinkShare` / `TransferDetail`)**
   - **iOS:** `UIActivityViewController`（`ShareLink` in SwiftUI）で生成した URL とワンタイムパスコードを共有。
   - **Android:** `Intent(Intent.ACTION_SEND)` + `Intent.createChooser` を起動し、クリップボード連携時は API 33+ でシステムトースト重複を避けるためアプリ側トーストを抑制。
3. **近接端末ディスカバリ (`Home` / `RecipientPicker`)**
   - **iOS:** `MultipeerConnectivity` / `Network.framework` (`NWBrowser` for `_cvu2d._tcp`) + BLE ビーコンによる省電力近接検出。
   - **Android:** `NsdManager`（mDNS）+ `WifiP2pManager`（Wi-Fi Direct）+ `BluetoothLeScanner` を `Lifecycle.State.STARTED` に連動して開始・停止。
4. **カメラハードウェア・フラッシュライト (`OpticalAuth`)**
   - **iOS:** `AVCaptureDevice.torchMode = .on / .off` および連続オートフォーカス（`.continuousAutoFocus`）＋露光ロック。
   - **Android:** `CameraX` の `camera.cameraControl.enableTorch(enabled)` および `FocusMeteringAction` を使用。
5. **バックグラウンド転送・進捗通知 (`Transferring` / `GroupShare`)**
   - **iOS:** `BGProcessingTask` + `Live Activities`（ActivityKit）により Dynamic Island とロック画面へ `tabular-nums` の進捗・残り時間をリアルタイム表示。
   - **Android:** `ForegroundService`（`FOREGROUND_SERVICE_TYPE_DATA_SYNC`）＋ `NotificationCompat.Builder.setProgress()` により画面オフ時も転送を継続。

---

## 9. インタラクティブコンポーネント & ネイティブ連携の実装詳細リファレンス

### 9.1 iOS 27 トグルスイッチ（`64×28dp` カプセル・1:1 ドラッグ・Liquid Glass ノブ）

```kotlin
@Composable
fun CvU2DToggleSwitch(
    checked: Boolean,
    onCheckedChange: (Boolean) -> Unit,
    isDarkTheme: Boolean,
    modifier: Modifier = Modifier
) {
    val density = LocalDensity.current
    val haptic = LocalHapticFeedback.current
    val scope = rememberCoroutineScope()

    val trackWidth = 64.dp
    val trackHeight = 28.dp
    val knobWidth = 38.dp
    val knobHeight = 24.dp
    val padding = 2.dp

    val maxOffsetPx = with(density) { (trackWidth - knobWidth - padding * 2).toPx() }
    val knobX = remember { Animatable(if (checked) maxOffsetPx else 0f) }
    var isDragging by remember { mutableStateOf(false) }

    LaunchedEffect(checked) {
        if (!isDragging) {
            knobX.animateTo(
                targetValue = if (checked) maxOffsetPx else 0f,
                animationSpec = spring(dampingRatio = 0.80f, stiffness = 460f)
            )
        }
    }

    val fraction = (knobX.value / maxOffsetPx).coerceIn(0f, 1f)
    val trackColor by animateColorAsState(
        targetValue = if (fraction > 0.5f) {
            if (isDarkTheme) Color(0xFF30D158) else Color(0xFF34C759)
        } else {
            if (isDarkTheme) Color(0xFF39393D) else Color(0xFFE9E9EA)
        },
        animationSpec = tween(durationMillis = 160),
        label = "toggle_track_color"
    )

    val knobScale by animateFloatAsState(
        targetValue = if (isDragging) 1.12f else 1f,
        animationSpec = CvU2DSprings.TapResponse,
        label = "toggle_knob_scale"
    )

    Box(
        modifier = modifier
            .size(width = trackWidth, height = trackHeight)
            .semantics {
                role = Role.Switch
                toggleableState = ToggleableState(checked)
            }
            .clip(CircleShape)
            .background(trackColor)
            .pointerInput(checked, maxOffsetPx) {
                detectTapGestures(
                    onPress = {
                        isDragging = true
                        tryAwaitRelease()
                        isDragging = false
                    },
                    onTap = {
                        haptic.performHapticFeedback(HapticFeedbackType.TextHandleMove)
                        onCheckedChange(!checked)
                    }
                )
            }
            .pointerInput(maxOffsetPx) {
                detectHorizontalDragGestures(
                    onDragStart = { isDragging = true },
                    onDragEnd = {
                        isDragging = false
                        val nextChecked = knobX.value >= maxOffsetPx * 0.5f
                        if (nextChecked != checked) {
                            haptic.performHapticFeedback(HapticFeedbackType.TextHandleMove)
                            onCheckedChange(nextChecked)
                        } else {
                            scope.launch {
                                knobX.animateTo(
                                    targetValue = if (checked) maxOffsetPx else 0f,
                                    animationSpec = spring(dampingRatio = 0.80f, stiffness = 460f)
                                )
                            }
                        }
                    },
                    onDragCancel = { isDragging = false },
                    onHorizontalDrag = { _, dragAmount ->
                        scope.launch {
                            knobX.snapTo((knobX.value + dragAmount).coerceIn(0f, maxOffsetPx))
                        }
                    }
                )
            }
            .padding(padding),
        contentAlignment = Alignment.CenterStart
    ) {
        // 押下・ドラッグ中は半透明 Liquid Glass 質感＋スペキュラーリムへ移行
        Box(
            modifier = Modifier
                .offset { IntOffset(knobX.value.roundToInt(), 0) }
                .size(width = knobWidth, height = knobHeight)
                .graphicsLayer {
                    scaleX = knobScale
                    scaleY = knobScale
                }
                .clip(CircleShape)
                .background(
                    color = if (isDragging) Color.White.copy(alpha = 0.72f) else Color.White
                )
                .then(
                    if (isDragging) {
                        Modifier.border(1.dp, Color.White.copy(alpha = 0.9f), CircleShape)
                    } else {
                        Modifier.shadow(2.dp, CircleShape)
                    }
                )
        )
    }
}
```

### 9.2 ドラッグ追従型 Liquid Glass タブバー / セグメントピル

- **1:1 追従と速度予測吸着:**
  - `VelocityTracker` で指の離脱速度 `vx` を計測し、予測終点 `projectedX = currentX + vx * 0.12f` を各タブの中心座標と比較して最も近いタブへ吸着する。
  - ドラッグ速度に応じて `stretch = (abs(vx) / 2200f).coerceIn(0f, 0.22f)` を算出し、ピルの横幅を一時的に伸長（`scaleX = 1f + stretch`）させたあと、吸着時に臨界減衰スプリング（`dampingRatio = 0.82f, stiffness = 460f`）で元の幅へ収束させる。
- **アクセシビリティ:** TalkBack / VoiceOver 有効時はドラッグをバイパスし、`selectable` ロールによるシングルタップで即時切替＋フォーカス移動を行う。

### 9.3 ネイティブ権限・近接ディスカバリ・バックグラウンド転送の統合アーキテクチャ

1. **権限状態機械 (`Onboarding` / `OpticalAuth`):**
   - `PermissionCoordinator` が `CAMERA` / `NEARBY_WIFI_DEVICES` / `READ_MEDIA_*` の状態を `StateFlow<PermissionSnapshot>` として公開する。
   - ユーザーが「許可しない」を選択し `shouldShowRequestPermissionRationale == false` の場合のみ、`Settings.ACTION_APPLICATION_DETAILS_SETTINGS` へ遷移する設定誘導ダイアログを表示する。
2. **近接端末ディスカバリ (`Home` / `RecipientPicker`):**
   - `repeatOnLifecycle(Lifecycle.State.STARTED)` 内で `NsdManager.discoverServices("_cvu2d._tcp", ...)` と BLE ビーコンスキャンを並列起動し、検出結果を「自分の端末（同一アカウント鍵）」「信頼済み（鍵交換済み）」「近くの端末」の3カテゴリに分類して `Home` の 2×2 グリッドへ供給する。
3. **バックグラウンド転送サービス (`Transferring` / `GroupShare`):**
   - `TransferForegroundService`（`FOREGROUND_SERVICE_TYPE_DATA_SYNC`）が暗号化チャンク送信と `SHA-256` 検証を担い、進捗 `Flow<TransferProgress>`（`bytesSent`, `speedBytesPerSec`, `etaSeconds`）を UI と通知（または iOS `ActivityKit` Live Activity）へ同時配信する。
   - UI 側は `fontFeatureSettings = "tnum"`（`tabular-nums`）で速度・残り時間を描画し、120fps 更新時の数字の横揺れを防止する。



