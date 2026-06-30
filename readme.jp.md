# Vincent Virtual Camera Studio Demo

Windows 専用の Electron デモアプリです。画面キャプチャ、ローカル動画、またはネットワークストリーム（RTMP/HLS/HTTP-FLV）を、OBS に依存せず原生 DirectShow 仮想カメラへ出力できます。

このリポジトリは単一ターゲットの demo 版です。デフォルトのデモ用カメラ識別子と、よりシンプルな Electron Builder 設定を維持しています。マルチブランド、テスト/本番リリースターゲットが必要な場合は production 版を使用してください。

## 機能

- 原生 C++ DirectShow 仮想カメラフィルター。
- FFmpeg とカメラフィルター間の共有メモリフレームパイプライン。
- 画面キャプチャ、ローカル動画プレイリスト、ネットワークストリーム入力に対応。
- pillarbox/letterbox によるアスペクト比保護で、映像の引き伸ばしを防止。
- 英語、中国語、日本語の UI ページ。

## 必要環境

- Windows 10/11。
- Node.js と npm。
- `PATH` 上で利用できる CMake。
- Desktop development with C++ ワークロードを含む Visual Studio 2022 Build Tools。
- カメラドライバの登録/登録解除には管理者権限の端末が必要です。
- パッケージング前、またはバンドル FFmpeg に依存するストリーム出力を実行する前に、FFmpeg バイナリを `vendor/ffmpeg/` に配置してください。

推奨 FFmpeg 配置：

```text
vendor/ffmpeg/bin/ffmpeg.exe
vendor/ffmpeg/bin/ffprobe.exe
```

FFmpeg バイナリは Git では意図的に無視されています。インストーラーを配布する前に、FFmpeg のライセンスおよび再配布条件を確認してください。

## クイックスタート

```powershell
npm ci
npm run check
npm run native:build
npm start
```

カメラを手動登録する場合は、PowerShell または `reg.bat` を管理者として実行してください：

```powershell
npm run native:register
```

後で登録解除する場合：

```powershell
npm run native:unregister
```

## Demo カメラ名のカスタマイズ

demo プロジェクトには、DirectShow の表示名と CLSID を書き換え、原生カメラを再ビルドして登録する補助スクリプトがあります：

```powershell
node scripts/rename-camera.js "希望するカメラ名"
```

システム登録が必要な場合は、管理者権限の端末で実行してください。

## インストーラーのビルド

```powershell
npm run native:build
npm run package
```

NSIS インストーラーは `dist/` に出力されます。

## プロジェクト構成

```text
main.js              Electron メインプロセスと IPC。
preload.js           安全なレンダラーブリッジ。
src/app.js           レンダラー UI ロジック。
src/camera-output.js FFmpeg プロセスパイプライン制御。
src/vcam-registry.js DirectShow DLL 登録ヘルパー。
html/                多言語 UI ページとスタイル。
native/              DirectShow DLL とフレームライターの C++ CMake プロジェクト。
scripts/             ビルド、リネーム、登録、登録解除のヘルパー。
build/               NSIS インストーラーフック。
vendor/ffmpeg/       ローカル FFmpeg バイナリ用ディレクトリ。Git にはコミットしません。
```

## FAQ と手動復旧

インストール時に誤って **「いいえ」** を選択して仮想カメラドライバ登録をスキップした場合、またはセキュリティソフトによって登録がブロックされた場合は、以下の方法で手動登録できます：

- 方法 A：デスクトップのショートカットを右クリックし、**「ファイルの場所を開く」** を選択します。インストール先で `reg.bat` を右クリックし、**「管理者として実行」** を選択してください。
- 方法 B：インストール先ディレクトリで管理者権限の CMD/PowerShell を開き、以下を実行します：

```cmd
regsvr32.exe /s resources/native/virtual-camera/build/Release/VincentVirtualCameraRuntime.dll
regsvr32.exe /s resources/native/virtual-camera/build-x86/Release/VincentVirtualCameraRuntime.dll
```

## GitHub リリース時の注意

- `node_modules/`、`dist/`、生成された DLL/EXE、ダウンロードした FFmpeg バイナリはコミットしないでください。
- パッケージング前に native 成果物をソースからビルドしてください。
- リリース前に、クリーンな Windows 環境または VM で登録/登録解除をテストしてください。

## ライセンス

MIT。詳細は `LICENSE` を参照してください。

## コードについて

本プロジェクトは、CodexとGoogle Antigravityの共同開発により完成しました。
