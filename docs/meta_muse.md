# Meta「Muse」まとめ

作成: 2026-12-05（Web検索の結果をもとに作成。公式ページ about.fb.com はこの環境から開けず、本文は直接確認できていない）
信頼度の目安: ◎ 公式発表・大手報道で複数確認／○ 報道1〜2件／△ 料金比較サイトなど二次情報のみ

---

## 1. ひとことで
**Muse** は、Meta の AI 研究組織 **Meta Superintelligence Labs（MSL）** が作る AI の**ブランド名**。
大きく分けて次の2つがある。

1. **Muse モデル群**: 文章・画像を扱う AI モデル（Llama の後継）。Meta AI の頭脳。
2. **Muse（エージェント）**: そのモデルを使った、代わりに作業をしてくれる**パーソナルAIエージェント**のアプリ。

これまでの Llama はオープン（重みを公開）だったが、Muse の主力モデルは**非公開（Meta 独自）**が中心。

## 2. 時系列

| 時期 | 出来事 | 信頼度 |
|---|---|---|
| 2026-04-08 | 最初のモデル **Muse Spark** を発表（開発名 Avocado）。Meta AI アプリと meta.ai に搭載 | ◎ |
| 2026-05-12 | WhatsApp・Instagram・Facebook・Messenger・**Threads** の Meta AI にも Muse Spark を展開。Ray-Ban Meta などのメガネにも | ○ |
| 2026-08 | 小型のオープンモデル **Muse Glimmer**（300億パラメータ）を公開 | ○ |
| 2026-09-08 | パーソナルAIエージェント **Muse** を米国で提供開始（18歳以上） | ◎ |
| 2026-10-12 | 最上位モデル **Muse Wonder / Muse Wonder Full** を発表 | ◎ |
| 2026-10 | Muse Spark のオープン版 **Muse Spark Open** を公開 | ○ |
| 2026-10-23 | エージェント **Muse が日本で提供開始**（北米以外で初） | ◎ |
| 2026-11-24 | Instagram の **DM から Muse を使える**ように（保存した投稿を予定に変えるなど） | ○ |

## 3. モデル群

| モデル | 位置づけ | 公開 | 主な特徴 |
|---|---|---|---|
| Muse Spark | 最初のモデル。Meta AI の標準 | 非公開（API は一部の提携先から順次） | 画像・健康分野に強い。少ない出力トークンで答える「thought compression」をうたう。第三者の指標（Artificial Analysis）で 52 点、世界上位5位前後。前身の Llama 4 Maverick は 18 点 |
| Muse Wonder | 初の最先端（フロンティア）級 | 非公開・API あり | API 料金は入力 $4／出力 $20（100万トークンあたり）との情報（△） |
| Muse Wonder Full | Wonder の上位版 | 非公開・API なし | プログラミング支援「Muse Code」の有料プランでのみ使える |
| Muse Spark Open | Spark のオープン版 | 重み公開 | ― |
| Muse Glimmer | 小型モデル | 重み公開 | 300億パラメータ |

- 弱点として、Meta 自身の発表でも ARC-AGI-2、GPQA Diamond、プログラミング系の一部では他社に及ばないとしている（◎）。
- 健康分野は 1,000人以上の医師と学習データを作ったとしている（Meta の発表のみ）。

## 4. エージェントの「Muse」

| 項目 | 内容 | 信頼度 |
|---|---|---|
| できること | メール送信、**旅行の予約**、Webフォームの入力、買い物（Stripe 製の支払い機能「Link」で決済）。目標に合わせて先回りして提案もする | ◎ |
| つなげるサービス | メール、カレンダー、Instagram、健康・運動アプリ、家計管理、買い物アカウントなど | ◎ |
| 日本向けの連携 | Gmail、Googleカレンダー、Instagram。**メルカリ、マネーフォワード ME、チケットぴあ**と連携を進めると発表 | ◎ |
| 使える場所 | iOS・Android アプリ、Web（muse.ai）。Instagram のプロフィール表示・DM、WhatsApp からも | ○ |
| 料金 | 基本機能の多くは無料。たくさん使う人向けの有料プランあり（日本の料金は未公表） | ◎ |
| プライバシー | 安全・プライバシー対策を強調して発表（具体的な仕組みは公式本文で要確認） | ○ |
| 日本語 | 日本で提供中だが、日本語の対応範囲は報道からは確認できず。アプリで要確認 | ― |

## 5. このプロジェクト（Threads × 楽天トラベル）との関係

事実ではなく、上の情報からの見立て。

- **Threads の Meta AI は Muse Spark で動いている。** Threads 内の検索やおすすめに AI が関わる場面は今後も増えそう。
- **Muse は「旅行の予約」を代行できる。** 将来、人が投稿のリンクを踏まず、AI に「都内で安いホテルを予約して」と頼む流れが広がると、アフィリエイトのリンク経由の予約が減る可能性がある。今のところ日本で楽天トラベルと連携したという発表は見当たらない。
- **Instagram DM で「保存した投稿を予定に変える」機能**が出ている。Threads にも同じ機能が来れば、「保存しておくと便利です」と締める型（rules/voice.md）の価値が上がるかもしれない。
- 今すぐ運用を変える必要はない。**月1回くらい、Threads と Muse の連携のニュースを確認する**程度でよい。

## 6. 未確認・要確認
- 公式ページ（about.fb.com）の本文。この環境のネットワーク設定で開けなかった
- 日本語での使い勝手、日本の有料プランの料金
- Muse Wonder の API 料金（料金比較サイトの数字のみ）
- Threads から Muse（エージェント）を直接使えるか

## 出典
- Meta 公式（日本語）: [Muse 日本で提供開始](https://about.fb.com/ja/news/2026/10/muse-personal-ai-agent-launches-in-japan/)、[Muse の紹介](https://about.fb.com/ja/news/2026/09/introducing-muse-personal-ai-agent/)
- Meta 公式: [Introducing Muse Spark](https://about.fb.com/news/2026/04/introducing-muse-spark-meta-superintelligence-labs/)、[Meta AI ブログ](https://ai.meta.com/blog/introducing-muse-spark-msl/)、[Instagram Creators ブログ](https://creators.instagram.com/blog/introducing-muse-personal-ai-agent/)
- 報道: [CNBC（Muse Spark）](https://www.cnbc.com/2026/04/08/meta-debuts-first-major-ai-model-since-14-billion-deal-to-bring-in-alexandr-wang.html)、[TechCrunch（Muse Wonder）](https://techcrunch.com/2026/10/12/meta-releases-its-first-frontier-model-muse-wonder/)、[VentureBeat（Muse Wonder）](https://venturebeat.com/technology/metas-new-muse-wonder-and-muse-wonder-full-models-achieve-frontier-performance-but-only-the-weaker-one-is-available-via-api)、[Axios（エージェント発表）](https://axios.com/2026/09/08/meta-debuts-muse-personal-ai-agent)、[Engadget（買い物・旅行予約）](https://engadget.com/2253133/meta-reveals-its-ai-agent-that-can-shop-send-emails-and-plan-trips-on-your-behalf/)、[窓の杜](https://forest.watch.impress.co.jp/docs/news/2150621.html)、[THE BRIDGE](https://thebridge.jp/2026/10/meta-muse-personal-ai-agent-japan-launch)、[Digital Trends（Instagram DM）](https://digitaltrends.com/social-media/meta-brought-muse-directly-to-instagram-dms-now-you-dont-even-have-to-leave-the-app-to-let-an-ai-plan-your-life)、[Wikipedia: Meta Superintelligence Labs](https://en.wikipedia.org/wiki/Meta_Superintelligence_Labs)
- 料金（二次情報）: [aipricing.guru](https://www.aipricing.guru/news/meta-muse-wonder-api-pricing-2026/)、[pricepertoken](https://pricepertoken.com/pricing-page/model/meta-llama-muse-wonder)
