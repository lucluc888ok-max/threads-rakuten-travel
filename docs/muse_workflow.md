# Claude Code ↔ リポジトリ ↔ Muse の分担

作成: 2026-12-05。状態: **確認済み（2026-12-05、`exchange/from_muse/20261205_capability.md`）。運用しながら更新**

## 1. 役割

```
 Claude Code ──依頼を書く──▶ exchange/to_muse/YYYYMMDD_◯◯.md（status: 未着手）
      ▲                                   │
      │ pull して検査・記録                │ Muse が読んで作業
      │                                   ▼
 exchange/from_muse/YYYYMMDD_◯◯.md ◀──結果を書いて main にコミット── Muse
```
Muse 向けのルールはリポジトリ直下の `MUSE.md`。別プロジェクトでの Muse の実績と注意点は `docs/muse_capabilities.md`。

| 担当 | やること | やらないこと |
|---|---|---|
| **Claude Code** | 戦略、週次の振り返り、Muse への依頼文づくり、返答の検査（規約・口調・数字）、記録と集計 | Threads・楽天の画面を直接見ること（できない） |
| **Muse** | 楽天トラベルのクーポン・ホテル情報の調査、競合投稿の収集、Threads への投稿（できれば） | 戦略の判断、規約の最終判断 |
| **あなた** | Muse と Claude Code への声かけ、**投稿前の最終確認**、アフィリエイトリンクの発行、リンクの動作確認 | ― |

## 2. つなぎ方（2026-12-05 から：GitHub 経由）

Muse は GitHub のこのリポジトリを読み書きできる（あなたが別のチャットで確認済み）。

1. Claude Code が `exchange/to_muse/YYYYMMDD_◯◯.md` に、条件を埋めた依頼を書いて push（`status: 未着手`）
2. あなたが Muse に「**MUSE.md に従って、exchange/to_muse の未着手の依頼をやって**」と言う
3. Muse が結果を `exchange/from_muse/` に書き、依頼の `status` を `完了` にして main にコミット
4. あなたが Claude Code に「Muse 終わった」と言う → Claude Code が pull して検査・記録・次の依頼

決めごと:
- Muse が書くのは `exchange/` の中だけ。ほかのファイルは Claude Code が管理する（同時に書き換えてぶつかるのを防ぐ）
- Claude Code は作業の前に必ず `main` を pull する
- うまくいかないときは、従来どおりチャットにコピー＆ペーストでもよい

### 1回だけの依頼（例）
- `exchange/to_muse/20261206_accounts.md` … 伸びているアカウントの調査（プロフィール・頻度・PRの見せ方）

### 定期の依頼（`status: 定期`）
| ファイル | 内容 | 結果 |
|---|---|---|
| `exchange/to_muse/standing_threads_daily.md` | 毎日22:17ごろ、Threads を2語で検索して記録＋24時間後の再測定。日曜は型別の週次まとめ | `exchange/from_muse/threads_observation.md`、`weekly_YYYYMMDD.md` |

- 定期のルールは依頼ファイル1つにだけ書き、Muse は毎回読み直す（別プロジェクトで、改訂を4か所に反映する手間が出たため）
- 週次まとめが出たら、Claude Code が仮説の判定と取り方の改善を行い、依頼ファイルを直す

## 3. 守ること

- **最終確認は人がする。** Muse が投稿できる場合でも、投稿前に Claude Code の検査とあなたの確認を通す（当初の方針「投稿・リンク確認は人が行う」を続ける）
- **数字は画面の値だけ。** Muse の返答は AI の要約なので、間違いが混ざる前提で扱う。価格・割引・口コミ件数は、出典の URL と確認日時を必ず付けてもらい、投稿に使う数字はあなたが楽天の画面で確認する
- **楽天アフィリエイトのログイン情報は Muse に渡さない。** リンク発行はあなたが行う
- 楽天の施設画像は Muse 経由でも使わない（規約）
- 競合の投稿は、数字と構成の記録だけ。文章をそのまま使わない
- 両方の投稿に `#PR`、金額は前提条件つき（`rules/voice.md`、`rules/threads_style.md`）

## 4. Muse でできること（2026-12-05 の確認結果）

Muse 自身の申告。実際に使って違ったら直す。

| # | 作業 | 結果 | 運用での決めごと |
|---|---|---|---|
| 1 | 楽天のクーポン・価格・口コミを読む | 条件つき可 | 価格は**宿泊日・人数を毎回指定**。クーポンは**ログインしない状態で見える公開クーポンだけ**使う（会員ランク限定などは「対象者限定の情報」に当たるおそれ。楽天のログイン情報は渡さない） |
| 2 | 他人の Threads 投稿を読む | 条件つき可 | 表示数は取れないことがある → 「?」で記録 |
| 3 | Threads の検索結果を一覧にする | 条件つき可 | Threads 側の回数制限が厳しい → **1回10件まで、1日1回程度** |
| 4 | 自分のアカウントに2投稿をつなげて投稿 | 可（確認を挟める） | Claude Code の検査済み本文を、**一字一句変えずに**、あなたの「OK」の後で投稿（`40_post.md`） |
| 5 | 自分の投稿の数字を読む | 条件つき可 | 表示・いいね・返信は Muse。**リンククリック数と成果は楽天アフィリエイトの画面であなたが確認** |
| 6 | Google ドライブ等に書き出す | 連携すれば可 | Claude Code（このクラウド環境）は Google ドライブを読めないので、当面はチャットに貼る方式のまま |
| 7 | 指定した表の形式で返す | 可 | 依頼文で列を指定する |
| 8 | 無料プランの上限 | 不明 | 使いながら記録する（作業メモへ） |

## 4-2. 1本の投稿の流れ（Muse あり）

| # | 誰が | やること |
|---|---|---|
| 1 | Claude Code | `10_coupon_research.md` に宿泊日・人数を入れて出す |
| 2 | あなた → Muse | 貼る。返答の表をチャットに貼る |
| 3 | Claude Code | 保存・チェックリストで候補に印・2案を作って検査 |
| 4 | あなた | 案を選ぶ。**楽天の画面で数字を確認**。アフィリエイトリンクを発行してチャットに貼る |
| 5 | Claude Code | リンクを入れた最終版を `40_post.md` の形で出す |
| 6 | あなた → Muse | 貼る → 表示された本文を確認して「OK」 → 投稿 |
| 7 | あなた | **2投稿目のリンクを開いて確認**。Muse の報告（URL・時刻）をチャットに貼る |
| 8 | Claude Code | 活動ログに記録。2〜3日後に `30_post_stats.md` を出す |

## 5. 依頼文の一覧（`prompts/muse/`）

| ファイル | 用途 | 返答の保存先 |
|---|---|---|
| `00_capability_check.md` | Muse でできることの確認 | `exchange/from_muse/YYYYMMDD_capability.md` |
| `01_onboarding.md` | 新しい Muse の初期設定・引き継ぎ（12/6 に専用アカウントへ移行） | `exchange/from_muse/YYYYMMDD_onboarding.md` |
| `15_precheck.md` | 投稿前の再確認（数字＋口コミのよい点・短所＋施設の特徴）。投稿の当日に毎回 | `exchange/from_muse/YYYYMMDD_precheck.md` |
| `10_coupon_research.md` | 宿クーポン → 候補ホテルの一覧 | `exchange/from_muse/YYYYMMDD_coupons.md` |
| `20_competitor_collect.md` | 競合投稿の収集 | `exchange/from_muse/YYYYMMDD_competitors.md` |
| `30_post_stats.md` | 自分の投稿の表示数などの収集 | `exchange/from_muse/YYYYMMDD_stats.md` |
| `40_post.md` | 検査済みの投稿文を投稿 | （投稿URL・時刻を活動ログへ） |

投稿文そのものは Claude Code が作って検査する（口調と規約を一か所で管理するため）。Muse には検査済みの文を渡し、書き換えさせない。
