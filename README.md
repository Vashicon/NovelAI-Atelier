# NovelAI Atelier

NovelAI Atelierは、NovelAIのプロンプト編集や画像生成の設定管理ができるWindows向けの無料アプリです。個人が開発した非公式ツールです。

お使いのPCで起動した**Stable Diffusion WebUI（AUTOMATIC1111）**や**ComfyUI**にも接続できます。ブラウザを別に開かずに、Atelierの左側のタブで各画面を切り替え、そのまま操作できます。

[最新版のダウンロード](https://github.com/Vashicon/NovelAI-Atelier/releases/latest)

## どちらのZIPを選ぶ？

- **配布版（Standard）**　自分のプロンプトやキャラクターを一から登録したい方向けです。
- **用例版（Examples）**　シーンプリセットやキャラクター、ワイルドカードの使用例を見ながら試したい方向けです。

どちらも機能は共通です。作業データは展開したフォルダごとに保存されます。

## はじめに

1. ダウンロードしたZIPを右クリックし「すべて展開」を選びます。
2. 展開したフォルダの `Start-Atelier.exe` を起動します。
3. 同梱の「使い方案内.html」か、左下の「？」から操作方法を確認できます。

## 主な機能

- プロンプトの入力補助、条件分岐、ワイルドカード、送信内容のプレビュー
- シーンプリセット、キャラクターライブラリ、プロンプト集
- 生成画像の閲覧、メタデータの確認、設定の比較
- ローカルのStable Diffusion・ComfyUIとの連携

## 利用前にご確認ください

NovelAIで画像を生成するには、ご自身の契約とAPIトークンが必要です。生成条件によりAnlasを消費します。各生成の実行方法については[NovelAIのAPI利用方針](https://image.novelai.net/docs/)をご確認ください。

Stable Diffusion・ComfyUIの利用には各WebUIとモデルの準備が必要です。AIディレクターは任意機能です。設定した接続先に依頼内容や選択した画像などが送信され、別途料金が発生する場合があります。

利用条件と第三者ライセンスは同梱の `READ-ME-JP.md`、機能の詳細は `SPEC-USER.md` をご覧ください。
