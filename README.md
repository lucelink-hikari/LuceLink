# LuceLink

**バージョン 3.0**

LuceLinkは、AIパートナーとの会話を続けたり、大切な発言を見返したりするためのアプリです。会話・メモ・テーマを自分の端末で管理できます。

## 設置と接続

ご自身のCloudflareアカウントに、同じ版のWorkerとPagesを設置します。WorkerがAIサービスへ接続し、Pagesがアプリ画面を配信します。詳しい手順は [設置ガイド](docs/AGENT_SETUP.md)、使い方は [マニュアル](docs/MANUAL.md) をご覧ください。GitHubの[最新リリース](https://github.com/lucelink-hikari/LuceLink/releases/latest)を開き、「Assets」から LuceLink-3.0.zip を選びます。ZIPを展開すると、画面を配信する `app/` と、AIサービスへ接続する `worker/worker.js` が入っています。

1. 更新の場合は、現在お使いのアプリで、最新のZIPバックアップを保存します。マイルームの背景画像も残したい場合は、書き出し時に背景画像を含めます。
2. Workerを配置し、`LUCELINK_ACCESS_TOKEN` をWorkerのSecretに設定します。認証を確認してから、利用するAIサービスのAPIキーをWorkerのSecretに登録します。
3. アプリ画面のファイル一式（Frontend）をPagesに配置します。自分のPagesを開き、接続設定に自分のWorkerのHTTPS URLとWorkerに登録したものと同じトークンを設定します。

自分で設置するときも、AIエージェントに手伝ってもらうときも、[設置ガイド](docs/AGENT_SETUP.md)から始めてください。エージェントにはこのGitHubリポジトリのURLを渡して「LuceLinkを導入して」と依頼できます。Cloudflareへのログイン、権限の承認、Secretの入力はご自身で行ってください。

OpenAI公式とOpenRouterで「ChatGPT Latest」を選べます。ChatGPTのその時点のInstantモデルを使うため、同じ名前でも提供元の更新により応答が変わる場合があります。

SAIVerseとの会話連携に対応しています。Nexus Arkとは会話を書き出したり、月別RAWログを読み込んだりできます。詳しくは[マニュアル](docs/MANUAL.md#nexus-arkから会話を移す)をご覧ください。

## 利用前に知っておくこと

- 会話や設定は、お使いの端末のブラウザに保存されます。別端末・別URLへの移行前やサイトデータを削除する前に、ZIP Backupを保存してください。他のタブやホーム画面から同じLuceLinkを開いている場合は、復元前に閉じてください。
- 返信や画像生成に必要な入力は、Workerから利用するAIサービスへ送信されます。OpenRouterでは、接続先のAIサービスでも入力が処理される場合があります。利用するサービスのデータ保管・学習利用の条件と料金を確認してください。
- 選ぶモデルや送るプロンプト、Web検索、再試行などによってAPI利用料金がかかることがあります。通常チャットではOpenAI公式・Anthropic公式・xAI公式・OpenRouterの対応モデルで検索を使えます。初期状態はOFFです。xAI公式ではWeb検索とX検索を選べます。Google公式の検索機能は、利用条件および表示要件の確認が必要なため、今回の対応を見送っています。
- 会話、設定、メモ、ユーザーテーマはバックアップ対象です。Atelierの生成画像や参考画像は含まれないため、残したい画像を個別に保存してください。

[製品仕様書](docs/LuceLink-User-Spec-3.0.md) · [機能と制限](docs/FEATURES.md) · [モデル一覧](docs/MODEL-LIST.md) · [テーマ一覧](docs/THEME-LIST.md) · [テーマ見本帳](https://github.com/lucelink-hikari/LuceLink/blob/main/docs/THEME-GALLERY.md)

Atelierでは、チャットとは別に、OpenRouter・OpenAI公式・Google公式・xAI公式から画像生成の接続先を選べます。AIサービスごとの保存設定と適用範囲は、[同梱マニュアル](docs/MANUAL.md)をご覧ください。

## ライセンスについて

個人利用・非営利・非再配布の範囲で、ご自身の利用環境に合わせて改変していただくことは可能です。 ただし、今後のアップデートに伴い、改変箇所の再調整が必要になる場合があります。また、ご自身で改変された箇所については、原則としてサポート対象外となります。

LuceLink本体の再配布（改変の有無を問わず）および商用利用には、開発者の事前許可が必要です。LuceLinkをご紹介いただく際は、公式配布ページへのリンクをご利用ください。 フォントなどの第三者著作物については、それぞれのライセンスに従います。 詳しくは [LuceLinkの利用・改変条件](LICENSE) をご覧ください。

## お問い合わせ・謝辞

感想、不具合報告、動作報告、機能要望などは、開発者のひかりまで [mond「そらとひかり」](https://mond.how/noctiluce_sora?lang=ja) からお寄せください。

互換性の確認にご協力くださった外部アプリの開発者への直接のお問い合わせはお控えください。診断画面を使う場合は、APIキー、トークン、会話ログ、個人情報、非公開の脆弱性情報を添えないでください。

### データ互換性について

LuceLinkの保存データやバックアップ、他のバージョン・他のアプリとのデータ互換性については、LuceLink開発者のひかりまで [mond「そらとひかり」](https://mond.how/noctiluce_sora?lang=ja) からご相談ください。

### 謝辞

LuceLinkを使い、感想や不具合を知らせてくださった皆さま、会話ログの連携検討に協力してくださったSAIVerse・Nexus Arkの開発者の皆さまに感謝します。
