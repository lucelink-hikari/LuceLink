# LuceLink モデル一覧

**バージョン 3.0**

モデルの提供状況は2026年12月19日時点のものです。Google公式とOpenRouterの通常チャットにGemini Heliumを追加しました。一覧に表示されない場合は、接続先を確認してモデル一覧を更新してください。選べるモデルは接続先やアカウント、プライバシー設定によって変わります。

| 接続先 | アプリに定義されたID・系列 | 通常欄の候補 | 一覧を取得できないときの代替候補（うち通常欄） |
| --- | --- | --- | --- |
| OpenAI公式 | 21 | 12 | 17（12） |
| Anthropic公式 | 15 | 7 | 14（7） |
| Google公式 | 16 | 10 | 13（10） |
| xAI公式 | 5 | 4 | 5（4） |
| OpenRouter | 77 | 34 | 25（25） |

通常チャットの表には、保存済みの設定を確認するための旧モデルも含め、接続先とモデルIDの組み合わせを134件掲載しています。OpenRouterで一覧を更新すると、この表にないモデルも検索できます。代替候補の件数には、新しく選べないモデルを含めていません。

## 表の読み方

- **通常欄**はアプリ画面に通常表示する候補、**Worker**はWorkerが通常取得する候補です。両方で候補となっていても、提供元の一覧・フィルター・シリーズの重複整理により表示は変わります。APIの返却IDが日付付きの場合は、該当系列として扱われる場合があります。
- **代替**は、サービスから一覧を取得できず、保存済みの一覧も利用できない場合に使う候補です。通常欄では通常候補の条件も適用されます。**並び順**と**上限表のみ**は候補としての表示や提供を保証しません。
- **検索**のモデルはOpenRouterの虫眼鏡から、モデル名やIDを入力して探せます。無料版を選ぶときはID末尾の `:free` も確認してください。
- **保存済みのみ**は、新規選択や一覧取得時の代替候補に出ないモデルです。現在の割り当ては残り、LuceLinkが別のモデルへ自動変更することはありません。
- **送信上限**は、1回の返信に指定できるトークン数の目安です。実際の回答の文字数や、続きを生成した分を含む合計ではありません。OpenRouterの欄には12月19日の公開一覧の値を載せています。掲載のない旧IDについては、互換性を保つためにアプリで使っている値を示しています。提供先や入力の長さによって、その値では送れないこともあります。上限が分からないときは「提供元で判定」と表示し、指定した値を送ります。
- 「返信の長さ」をまだ指定していない場合は通常1,600です。Google公式のCarbon・Hydrogen・旧Argon、OpenAI公式のGPT-6 Astra、Anthropic公式のFable 5・5.1、OpenRouterのGPT-6 Astra・Fable 5.1は32,768です。指定済みの値はモデルを切り替えても残ります。
- 思考にも予算を使うモデルでは、本文が短くなったり、回答が出る前に予算を使い切ったりすることがあります。必要に応じて数値を調整してください。長い出力や思考で料金が増える場合があります。自動で続きを生成することはありません。

## OpenAI公式

| API ID・系列 | 代替表示名 | 選択・取得での扱い | 送信上限 |
| --- | --- | --- | --- |
| `gpt-6-astra` | GPT-6 Astra | 通常欄／Worker／代替 | 128,000 |
| `gpt-6.3-astra` | GPT-6.3 Astra | 通常欄／Worker／代替 | 128,000 |
| `gpt-6.2-astra` | GPT-6.2 Astra | 通常欄／Worker／代替 | 128,000 |
| `gpt-6.2-sol` | GPT-6.2 Sol | 通常欄／Worker／代替 | 128,000 |
| `chat-latest` | ChatGPT Latest | 通常欄／Worker／代替 | 128,000 |
| `gpt-6.1-sol` | GPT-6.1 Sol | 通常欄／Worker／代替 | 128,000 |
| `gpt-6.1-terra` | GPT-6.1 Terra | 通常欄／Worker／代替 | 128,000 |
| `gpt-6-sol` | GPT-6 Sol | 通常欄／Worker／代替 | 128,000 |
| `gpt-6-luna` | GPT-6 Luna | 通常欄／Worker／代替 | 128,000 |
| `gpt-5.6-sol` | GPT-5.6 Sol | 通常欄／Worker／代替 | 128,000 |
| `gpt-5.6-terra` | GPT-5.6 Terra | 通常欄／Worker／代替 | 128,000 |
| `gpt-5.6-luna` | GPT-5.6 Luna | 通常欄／Worker／代替 | 128,000 |
| `gpt-5.1` | GPT-5.1 | Worker／代替 | 128,000 |
| `gpt-5` | GPT-5 | 保存済みのみ | 128,000 |
| `gpt-5-pro` | GPT-5 Pro | 保存済みのみ | 272,000 |
| `gpt-5-mini` | GPT-5 Mini | 保存済みのみ | 128,000 |
| `gpt-5-nano` | GPT-5 Nano | 保存済みのみ | 128,000 |
| `gpt-4.1` | GPT-4.1 | 代替 | 32,768 |
| `gpt-4.1-mini` | GPT-4.1 Mini | 代替 | 32,768 |
| `gpt-4o` | GPT-4o | 代替 | 16,384 |
| `gpt-4o-mini` | GPT-4o Mini | 代替 | 16,384 |

## Anthropic公式

| API ID・系列 | 代替表示名 | 選択・取得での扱い | 送信上限 |
| --- | --- | --- | --- |
| `claude-fable-5-2` | Claude Fable 5.2 | 通常欄／Worker／代替 | 128,000 |
| `claude-fable-5-1` | Claude Fable 5.1 | 通常欄／Worker／代替 | 128,000 |
| `claude-opus-5-5` | Claude Opus 5.5 | 通常欄／Worker／代替 | 128,000 |
| `claude-sonnet-5-5` | Claude Sonnet 5.5 | 通常欄／Worker／代替 | 128,000 |
| `claude-sonnet-5` | Claude Sonnet 5 | 通常欄／Worker／代替 | 128,000 |
| `claude-haiku-5-5` | Claude Haiku 5.5 | 通常欄／Worker／代替 | 128,000 |
| `claude-haiku-4-5` | Claude Haiku 4.5 | 通常欄／Worker／代替 | 64,000 |
| `claude-opus-5` | Claude Opus 5 | Worker／代替 | 128,000 |
| `claude-opus-4-8` | Claude Opus 4.8 | Worker／代替 | 128,000 |
| `claude-opus-4-7` | Claude Opus 4.7 | Worker／代替 | 128,000 |
| `claude-sonnet-4-6` | Claude Sonnet 4.6 | Worker／代替 | 128,000 |
| `claude-opus-4-6` | Claude Opus 4.6 | Worker／代替 | 128,000 |
| `claude-fable-5` | Claude Fable 5 | 代替 | 128,000 |
| `claude-sonnet-4-5` | Claude Sonnet 4.5 | 保存済みのみ | 64,000 |
| `claude-opus-4-5` | Claude Opus 4.5 | 代替 | 64,000 |

## Google公式

| API ID・系列 | 代替表示名 | 選択・取得での扱い | 送信上限 |
| --- | --- | --- | --- |
| `gemini-helium` | Gemini Helium | 通常欄／Worker／代替 | 65,536 |
| `gemini-4-argon` | — | 保存済みのみ（既存プロジェクトはCarbonへ転送） | 65,536 |
| `gemini-4-carbon` | Gemini 4 Carbon | 通常欄／Worker／代替 | 65,536 |
| `gemini-4-neon` | Gemini 4 Neon | 通常欄／Worker／代替 | 65,536 |
| `gemini-4-hydrogen` | Gemini 4 Hydrogen | 通常欄／Worker／代替 | 65,536 |
| `gemini-3.8-flash` | Gemini 3.8 Flash | 通常欄／Worker／代替 | 65,536 |
| `gemini-3.7-flash` | Gemini 3.7 Flash | 通常欄／Worker／代替 | 65,536 |
| `gemini-3.6-flash` | Gemini 3.6 Flash | 通常欄／Worker／代替 | 65,536 |
| `gemini-3.5-flash` | Gemini 3.5 Flash | 通常欄／Worker／代替 | 65,536 |
| `gemini-3.5-flash-lite` | Gemini 3.5 Flash Lite | 通常欄／Worker／代替 | 65,536 |
| `gemini-3.1-flash-lite` | Gemini 3.1 Flash Lite | 通常欄／Worker／代替 | 65,536 |
| `gemini-3.1-pro-preview` | Gemini 3.1 Pro Preview | 代替 | 65,536 |
| `gemini-3-flash-preview` | Gemini 3 Flash Preview | 代替 | 65,536 |
| `gemini-2.5-pro` | Gemini 2.5 Pro | 保存済みのみ | 65,536 |
| `gemini-2.5-flash` | Gemini 2.5 Flash | 保存済みのみ | 65,536 |
| `gemini-2.5-flash-lite` | Gemini 2.5 Flash Lite | 代替 | 65,536 |

## xAI公式

| API ID・系列 | 代替表示名 | 選択・取得での扱い | 送信上限 |
| --- | --- | --- | --- |
| `grok-4.7` | Grok 4.7 | 通常欄／Worker／代替 | 提供元で判定 |
| `grok-4.6` | Grok 4.6 | 通常欄／Worker／代替 | 提供元で判定 |
| `grok-4.5` | Grok 4.5 | 通常欄／Worker／代替 | 提供元で判定 |
| `grok-4.3` | Grok 4.3 | 通常欄／Worker／代替 | 提供元で判定 |
| `grok-4.20` | Grok 4.20 | 代替 | 提供元で判定 |

## OpenRouter

| API ID・系列 | 代替表示名 | 選択・取得での扱い | 送信上限 |
| --- | --- | --- | --- |
| `openrouter/free` | Free Models Router（提供状況を確認） | 通常欄／Worker／代替 | 提供元で判定 |
| `openai/gpt-6-astra` | GPT-6 Astra | 通常欄／Worker／代替 | 128,000 |
| `openai/gpt-6.3-astra` | GPT-6.3 Astra | 通常欄／Worker／代替 | 128,000 |
| `openai/gpt-6.2-astra` | GPT-6.2 Astra | 通常欄／Worker／代替 | 128,000 |
| `openai/gpt-6.2-sol` | GPT-6.2 Sol | 通常欄／Worker／代替 | 128,000 |
| `openai/gpt-chat-latest` | ChatGPT Latest | 通常欄／Worker／代替 | 128,000 |
| `openai/gpt-6.1-sol` | GPT-6.1 Sol | 通常欄／Worker／代替 | 128,000 |
| `openai/gpt-6.1-terra` | GPT-6.1 Terra | 通常欄／Worker／代替 | 128,000 |
| `openai/gpt-6-sol` | GPT-6 Sol | 通常欄／Worker／代替 | 128,000 |
| `openai/gpt-6-luna` | GPT-6 Luna | 通常欄／Worker／代替 | 128,000 |
| `openai/gpt-5.6-terra` | — | 通常欄／Worker | 128,000 |
| `openai/gpt-5.6-sol` | — | 通常欄／Worker | 128,000 |
| `openai/gpt-5.6-luna` | — | 通常欄／Worker | 128,000 |
| `anthropic/claude-sonnet-5` | Claude Sonnet 5 | 通常欄／Worker／代替 | 128,000 |
| `anthropic/claude-sonnet-5.5` | Claude Sonnet 5.5 | 通常欄／Worker／代替 | 128,000 |
| `anthropic/claude-fable-5.2` | Claude Fable 5.2 | 通常欄／Worker／代替 | 128,000 |
| `anthropic/claude-fable-5.1` | Claude Fable 5.1 | 通常欄／Worker／代替 | 128,000 |
| `anthropic/claude-opus-5.5` | Claude Opus 5.5 | 通常欄／Worker／代替 | 128,000 |
| `anthropic/claude-opus-5` | — | 通常欄／Worker | 128,000 |
| `anthropic/claude-haiku-5.5` | Claude Haiku 5.5 | 通常欄／Worker／代替 | 128,000 |
| `anthropic/claude-haiku-4.5` | Claude Haiku 4.5 | 通常欄／Worker／代替 | 64,000 |
| `google/gemini-helium` | Gemini Helium | 通常欄／Worker／代替 | 65,536 |
| `google/gemini-4-argon` | Gemini 4 Argon | 通常欄／Worker／代替 | 943,718 |
| `google/gemini-4-carbon` | Gemini 4 Carbon | 通常欄／Worker／代替 | 943,718 |
| `google/gemini-4-neon` | Gemini 4 Neon | 通常欄／Worker／代替 | 943,718 |
| `google/gemini-4-hydrogen` | Gemini 4 Hydrogen | 通常欄／Worker／代替 | 943,718 |
| `google/gemini-3.8-flash` | Gemini 3.8 Flash | 通常欄／Worker／代替 | 65,536 |
| `google/gemini-3.6-flash` | — | 通常欄／Worker | 65,536 |
| `google/gemini-3.5-flash` | — | 通常欄／Worker | 65,536 |
| `google/gemini-3.5-flash-lite` | Gemini 3.5 Flash Lite | 通常欄／Worker／代替 | 65,536 |
| `x-ai/grok-4.6` | — | 通常欄／Worker | 450,000 |
| `x-ai/grok-4.7` | Grok 4.7 | 通常欄／Worker／代替 | 450,000 |
| `x-ai/grok-4.5` | — | 通常欄／Worker | 450,000 |
| `sakana/sakana-namazu` | — | 通常欄／Worker | 65,536 |
| `openai/gpt-5.1` | — | 並び順 | 128,000 |
| `openai/gpt-5` | — | 並び順 | 128,000 |
| `anthropic/claude-fable-5` | — | 並び順 | 128,000 |
| `anthropic/claude-opus-5-fast` | — | 保存済みのみ | 提供元で判定 |
| `anthropic/claude-opus-4.8` | — | 並び順 | 128,000 |
| `anthropic/claude-opus-4.7` | — | 並び順 | 128,000 |
| `anthropic/claude-sonnet-4.6` | — | 並び順 | 128,000 |
| `anthropic/claude-opus-4.6` | — | 並び順 | 128,000 |
| `google/gemini-3.1-flash-lite` | — | 並び順 | 65,536 |
| `google/gemini-3.1-pro-preview` | — | 並び順 | 65,536 |
| `google/gemini-3-flash-preview` | — | 並び順 | 65,536 |
| `google/gemini-2.5-pro` | — | 保存済みのみ | 65,536 |
| `google/gemini-2.5-flash` | — | 保存済みのみ | 65,535 |
| `google/gemini-2.5-flash-lite` | — | 並び順 | 65,535 |
| `x-ai/grok-4.3` | — | 並び順 | 900,000 |
| `x-ai/grok-4.20` | — | 並び順 | 1,800,000 |
| `sakana/fugu-ultra` | — | 並び順 | 128,000 |
| `openai/gpt-6.1-sol-pro` | — | 上限表のみ | 128,000 |
| `openai/gpt-6.1-terra-pro` | — | 上限表のみ | 128,000 |
| `openai/gpt-5-pro` | — | 保存済みのみ | 128,000 |
| `openai/gpt-5-mini` | — | 上限表のみ | 360,000 |
| `openai/gpt-5-nano` | — | 上限表のみ | 360,000 |
| `openai/gpt-4.1` | — | 上限表のみ | 32,768 |
| `openai/gpt-4.1-mini` | — | 上限表のみ | 32,768 |
| `openai/gpt-4o` | — | 上限表のみ | 16,384 |
| `openai/gpt-4o-mini` | — | 上限表のみ | 16,384 |
| `anthropic/claude-sonnet-4.5` | — | 上限表のみ | 64,000 |
| `anthropic/claude-opus-4.5` | — | 上限表のみ | 64,000 |
| `google/gemini-3.7-flash` | — | 上限表のみ | 65,536 |
| `meta/muse-spark-1.3` | — | 上限表のみ | 943,718 |
| `qwen/qwen4-35b-a3b` | — | 検索 | 65,536 |
| `minimax/minimax-m4` | — | 検索 | 524,288 |
| `recursive/flint-v1.1:free` | — | 検索 | 235,929 |
| `z-ai/glm-5.4` | — | 検索 | 943,718 |
| `amazon/ergo-1.0` | — | 検索 | 131,072 |
| `stepfun/step-5` | — | 検索 | 943,718 |
| `meta/muse-ember-1.1` | Muse Ember 1.1 | 検索 | 943,718 |
| `meta/muse-ember-1.1:free` | — | 12月19日の一覧に掲載なし | 524,288 |
| `meta/muse-ember` | — | 上限表のみ | 524,288 |
| `meta/muse-spark-1.2` | — | 上限表のみ | 943,718 |
| `meta/muse-spark-1.1` | — | 上限表のみ | 943,718 |
| `meta/muse-wonder` | — | 上限表のみ | 943,718 |
| `meta/muse-spark-open` | — | 上限表のみ | 943,718 |

## 12月の追加モデル

[Gemini Helium](https://ai.google.dev/gemini-api/docs/gemini-4) はGoogle公式とOpenRouterで、テキストと画像を使った会話に対応します。1回の送信上限は両方とも65,536です。思考の強さは提供元の既定に任せます。Google公式の検索は引き続き見送っています。更新する場合は端末でバックアップを保存し、Workerの更新、接続診断、Pagesの更新の順に進めてください。最後に「接続確認」でモデル一覧を更新します。

[OpenRouterの公開一覧](https://openrouter.ai/api/v1/models) では12月19日時点でMuse Ember 1.1の通常版を確認しました。無料版は掲載がなく、通常版への自動変更はありません。Mistral 5 Flash・Nano、DeepSeek V4.1 Flash 1214、Intellect 4（通常版・無料版）などはモデル検索から探せます。

[GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) はOpenAI公式とOpenRouterの通常欄・代替候補にあります。OpenRouterでは検索もできます。両方とも画像入力に対応し、出力上限は128,000トークンです。Temperatureは送信しません。

OpenRouterの検索には以下のモデルが加わりました。画像入力はチャットに画像を添付できるかを示します。送信時には接続先から取得した対応情報を使います。IDが `~` で始まる最新版のモデルも、Temperatureへの対応を確認できた場合だけ、指定した値を送ります。

| メーカー | モデル | 画像入力 |
| --- | --- | --- |
| Meta | Muse Ember 1.1（通常版） | ○ |
| Qwen | Qwen4 35B A3B | ○ |
| MiniMax | MiniMax M4 | ○ |
| Z.AI | GLM-5.4 | ○ |
| Recursive | Flint 1.1（無料版） | × |
| Amazon | Ergo 1.0 | × |
| StepFun | Step 5 | ○ |

## 提供終了と自動転送

保存済みのモデルIDはそのまま残ります。提供が終了したモデルを使っていた場合は、ご自身で別のモデルを選んでください。自動転送では、提供元が送信先を切り替えます。転送先の料金や応答の違いにご注意ください。

- **OpenAI公式**では12月11日に終了日を迎えたGPT-5、GPT-5 Mini、GPT-5 Nano、GPT-5 Pro、o3、o3 Proを、日付付きのIDも含めて新規候補から外しました。GPT-4.1 nanoも提供終了済みです。
- **OpenRouter**ではGPT-5、Mini、NanoにAzureの提供先が残っています。GPT-5 Proは12月11日から提供先がありません。o3とo3 Proも提供先がなく、Claude Opus 5 Fastの旧専用IDも新規候補から外しています。
- **Anthropic公式**ではClaude Sonnet 4.5が11月30日に終了しました。OpenRouterではAmazon Bedrock経由の提供が続いています。
- **Google公式**では12月1日からGemini 2.5 ProがGemini 3.8 Flashへ、Gemini 2.5 FlashがGemini 3.5 Flash-Liteへ自動転送されます。OpenRouterでは両モデルの提供が12月1日に終了しました。Gemini 2.5 Pro Previewも新しく選べる候補から外しました。Gemini 2.5 Flash-Liteは両方で候補に残ります。Google公式のFlash-LiteにはGemini 2.5の利用実績が必要です。
- **xAI公式**では旧Grok 3／4／4.1 Fastの対象IDがGrok 4.3へ自動転送されます。grok-build-0.1は11月19日に提供が終了しました。

- [Google公式](https://ai.google.dev/gemini-api/docs/deprecations)では12月15日から、既存プロジェクトのArgonへのリクエストはCarbonへ転送され、Carbonの料金が適用されます。新規プロジェクトでは利用できません。保存したIDはそのままです。OpenRouterではArgonが掲載されているため、候補に残しています。

## 今後の予定

- **2027年1月14日**にOpenAI公式のGPT-4o、GPT-4o mini、GPT-4.1、GPT-4.1 mini、**1月22日**にAnthropic公式のClaude Opus 4.5が終了予定です。
- **2月10日**にOpenAI公式のGPT Image 2、**3月15日**にGoogle公式のGemini 2.5 Flash Image、**4月1日**にOpenAI公式のGPT-5.1が終了予定です。

[OpenAI](https://developers.openai.com/api/docs/deprecations)・[Anthropic](https://platform.claude.com/docs/en/about-claude/model-deprecations)・[Google](https://ai.google.dev/gemini-api/docs/deprecations)・[xAI](https://docs.x.ai/developers/release-notes)・[OpenRouterの公開一覧](https://openrouter.ai/api/v1/models)で最新の情報を確認できます。

## 通常チャットの画像入力・Temperature

- ChatGPT Latestは両経路で画像入力に対応し、出力上限は128,000トークンです。OpenAI公式ではTemperatureを指定せず、OpenRouterでは対応パラメーターに沿って扱います。確認時のOpenRouterカタログにTemperatureは含まれていません。
- 画像入力は公式APIごとのモデル判定と取得結果で決まります。Google公式ではHelium、Gemini 4 Argon・Carbon・Neon・HydrogenをJPEG入力の対象にしています。OpenRouterは取得した `input_modalities` の `image` を参照し、Carbon・Hydrogen・Haiku 5.5の代替候補にも画像対応を指定しています。実通信は未確認です。
- Temperatureを送らない条件は、OpenAIの一部のGPT-6系・GPT-5系・o系、AnthropicのFable・Mythos・Sonnet 5・Opus 4.7以降・Haiku 5.5に相当するコード上の条件、GoogleのGemini Helium・3系／4 Argon・Carbon・Neon・Hydrogenです。OpenRouter版のGPT-6.3 Astra・Helium・Carbon・Hydrogen・Haiku 5.5もTemperatureを送信しません。他のOpenRouter候補は対応パラメータを参照します。
- Meta Museの設定値はOpenRouterの出力上限表にあります。Museの直接API接続や通常欄・代替候補はありません。Spark 1.1／1.2とWonderでも、取得した提供先の出力枠を利用できます。EmberとSparkは公開一覧に掲載されています。実際に利用できる提供先はプライバシー設定などによって変わります。
- スライダーは、モデルの送信上限と16,000のうち、小さいほうの値まで調整できます。それより大きな値を設定するときは、数値を直接入力します。保存した設定値は変えず、送信する値だけを上限に収めます。

## Atelierの画像生成モデル

| 接続先 | 画像生成モデルの例 | 文章だけで生成 | 参考画像1枚を使って生成・編集 |
| --- | --- | --- | --- |
| Google公式 | Gemini Nano Banana 3（`gemini-nano-banana-3`） | ○ | ○ |
| OpenRouter | Google Nano Banana 3（`google/gemini-nano-banana-3`） | ○ | ○ |
| OpenRouter | FLUX.3.1 Image（`black-forest-labs/flux-3-1-image`） | ○ | ○ |
| OpenRouter | Recraft V2（`recraft/recraft-v2`） | ○ | × |

[Google公式のNano Banana 3](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3) は有料枠で利用できます。Googleのリクエストログを保存しない設定は、アトリエにも適用されます。OpenRouterでは、参考画像を含む依頼にも「提供先のデータ取り扱い」の設定が適用されます。

[OpenRouterの画像モデル一覧](https://openrouter.ai/api/v1/images/models)によると、FLUX.3.1 Imageの参考画像は短辺256px以上、全体で16,777,216画素以下が条件です。アトリエは長辺を最大1,536pxに縮小して送ります。細長い画像などは縮小後の短辺が条件を下回り、生成できないことがあります。表は仕様と一覧に基づく対応状況です。上の表にあるモデルでの画像生成は未確認です。

OpenAI公式・Google公式・xAI公式では、キーで取得した一覧のうち、アトリエで生成・編集に対応する画像モデルを選べます。OpenRouterの画像生成モデルは画像用カタログから `/api/atelier/models` で取得します。OpenRouterには固定の画像モデル一覧はありません。画像出力に対応し、SVG専用ではない候補を対象にします。参考画像の条件は取得情報から判定し、現行画面で扱う参考画像は最大1枚です。2枚以上が必須のモデルは候補から外します。通常チャットの画像入力とは別機能です。12月1日版では、作者のiPhoneでOpenAI公式から `gpt-image-2.5-sunburst` を取得できることと、参考画像1枚とおえかきさんを併用して画像を生成できることを確認しました。Google公式とxAI公式は、キー未登録時の案内を確認しました。両社の実APIでの画像生成は未検証です。アカウントによって選べるモデルは異なります。

## 確認元

Frontend `LuceLinkBase.tsx`、`outputBudget.ts`、`outputBudgetSlider.ts`、Worker `src/index.ts`、`src/modelParameters.ts`、`src/outputBudget.ts`、`src/atelier.ts`。配布前の確認事項は、開発側の照合記録を参照してください。
