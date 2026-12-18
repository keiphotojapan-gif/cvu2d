# CVU2D Design Reference Index

Stitch export for native Android implementation. All 35 original files are preserved byte-for-byte under `design/`. This is a design reference package, not a runnable Android project.

## Screen pairs (16 screen types / 32 HTML files)

| Screen | Dark HTML | Light HTML |
|---|---|---|
| 光学認証 | [cvu2d_1/code.html](cvu2d_1/code.html) | [cvu2d_light_mode_8/code.html](cvu2d_light_mode_8/code.html) |
| ホーム | [cvu2d_2/code.html](cvu2d_2/code.html) | [cvu2d_light_mode_9/code.html](cvu2d_light_mode_9/code.html) |
| 受信承認 | [cvu2d_3/code.html](cvu2d_3/code.html) | [cvu2d_light_mode_2/code.html](cvu2d_light_mode_2/code.html) |
| 共有相手選択 | [cvu2d_4/code.html](cvu2d_4/code.html) | [cvu2d_light_mode_13/code.html](cvu2d_light_mode_13/code.html) |
| 共有リンク生成 | [cvu2d_5/code.html](cvu2d_5/code.html) | [cvu2d_light_mode_16/code.html](cvu2d_light_mode_16/code.html) |
| 転送中 | [cvu2d_6/code.html](cvu2d_6/code.html) | [cvu2d_light_mode_14/code.html](cvu2d_light_mode_14/code.html) |
| オンボーディング・初期設定 | [cvu2d_7/code.html](cvu2d_7/code.html) | [cvu2d_light_mode_12/code.html](cvu2d_light_mode_12/code.html) |
| ストレージ管理 | [cvu2d_8/code.html](cvu2d_8/code.html) | [cvu2d_light_mode_7/code.html](cvu2d_light_mode_7/code.html) |
| 各種設定 | [cvu2d_9/code.html](cvu2d_9/code.html) | [cvu2d_light_mode_6/code.html](cvu2d_light_mode_6/code.html) |
| ファイル選択 | [cvu2d_10/code.html](cvu2d_10/code.html) | [cvu2d_light_mode_11/code.html](cvu2d_light_mode_11/code.html) |
| ブラウザ受信 | [cvu2d_11/code.html](cvu2d_11/code.html) | [cvu2d_light_mode_15/code.html](cvu2d_light_mode_15/code.html) |
| 状態別・例外デザイン | [cvu2d_12/code.html](cvu2d_12/code.html) | [cvu2d_light_mode_3/code.html](cvu2d_light_mode_3/code.html) |
| グループ共有 | [cvu2d_13/code.html](cvu2d_13/code.html) | [cvu2d_light_mode_4/code.html](cvu2d_light_mode_4/code.html) |
| 端末管理 | [cvu2d_14/code.html](cvu2d_14/code.html) | [cvu2d_light_mode_5/code.html](cvu2d_light_mode_5/code.html) |
| 転送詳細 | [cvu2d_15/code.html](cvu2d_15/code.html) | [cvu2d_light_mode_1/code.html](cvu2d_light_mode_1/code.html) |
| 送受信履歴 | [cvu2d_16/code.html](cvu2d_16/code.html) | [cvu2d_light_mode_10/code.html](cvu2d_light_mode_10/code.html) |

## Design documents

- [Design system](cvu2d_design_system.md)
- [Jetpack Compose implementation and motion specification](cvu2d_jetpack_compose.md)
- [Stitch quality audit report](cvu2d_final_ios_27_quality_audit_report.md)

## Import and implementation notes

- Match light/dark screens by title, not folder suffix.
- Some original HTML links refer to filenames/directories absent from this export. Reconstruct actual native navigation from the document and visible UI; do not treat these paths as functional routes.
- HTML uses external web resources including Tailwind, Google Fonts and Material Symbols. They are design references, not native runtime requirements.
- The audit report is supplied by the design export; its PASS claims are not independently verified. Other files mentioned there may not be present.
- Implement native Kotlin/Jetpack Compose. Do not use a WebView, fake transfer metrics, or claim unverified states are working.
- Review the design docs and each pair in stages; maintain a screen/state/interaction coverage register and test on a real Android device.
