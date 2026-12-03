---
name: x-post-reader
description: Read and browse X/Twitter without login or an API key - read a post (including long-form X Articles), unroll threads, read replies and comments, list a user's timeline, followers and following, see trending topics, and search posts. Use when the user asks to read a tweet or post, look at someone's replies or recent posts, find posts on a topic, research what people on X are saying, or browse X/Twitter, or when fetching x.com URLs returns an empty page, a login wall, or a "fetch failed" error.
---

# X/Twitter リサーチ（x-post-reader）

## 概要

`x.com` を直接 fetch しないこと。JavaScript の空殻とログイン壁があり、普通の HTTP クライアントでは本文が取れない。
代わりに無料の公開ミラー API（FxEmbed / fxtwitter）を使う。キー不要・ログイン不要。レート制限はおおむね 1000 req/分。

- スクリプト: `.claude/skills/x-post-reader/scripts/xpost.py`（標準ライブラリのみ、pip 不要）
- 元リポジトリ: https://github.com/escape9th/x-post-reader （MIT License、`LICENSE` 同梱）

## いつ使うか

- x.com / twitter.com のリンクを渡されて内容を知りたい
- 投稿の **リプライ（コメント欄）** を読みたい
- **スレッド** を展開したい
- 特定ユーザーの **最近の投稿**、フォロワー・フォロー を見たい
- **トレンド** を見たい
- 話題・キーワードで **投稿や人を検索** したい
- 複数の URL をまとめて読みたい（batch）

使わない場面: 投稿・いいね・フォローなどの書き込み（このスキルは読み取り専用）、Bluesky（api.fxbsky.app を使う）。

## コマンド

```bash
S=.claude/skills/x-post-reader/scripts/xpost.py

python3 -I $S tweet https://x.com/user/status/1234567890      # 1投稿の詳細（長文記事・媒体・閲覧数込み）
python3 -I $S thread <url-or-id>                              # スレッドを展開
python3 -I $S replies <url-or-id> --count 20                  # コメント欄
python3 -I $S timeline <handle> --count 20                    # ユーザーの最近の投稿
python3 -I $S media <handle>                                  # 画像・動画付きの投稿
python3 -I $S followers <handle>  /  following <handle>
python3 -I $S user <handle>                                   # プロフィール
python3 -I $S trending --count 20                             # トレンド
python3 -I $S search "query" --count 20                       # 投稿検索（空が返ることが多い）
python3 -I $S search-users "query"                            # 人の検索
python3 -I $S batch urls.txt                                  # 1行1URLのファイルを一括読み込み
```

スクリプトが使えない場合は、下記の API を直接 GET してもよい（ベース `https://api.fxtwitter.com/2`）。

| 目的 | エンドポイント |
|---|---|
| 1投稿の詳細 | `https://api.fxtwitter.com/i/status/<id>`（v1） |
| スレッド | `/2/thread/<id>` |
| スレッド＋リプライ | `/2/conversation/<id>` |
| ユーザーの投稿 | `/2/profile/<handle>/statuses?count=N` |
| 検索 | `/2/search?q=...` ・ `/2/search/users?q=...` |

ページング: レスポンスの `cursor.bottom` を次のリクエストに渡す。

## リサーチの進め方

1. **目的を一文で決める**（例：「AIエージェントの営業活用について、実務者が何を言っているか」）。
2. **入口を選ぶ**：既知の投稿があれば `tweet`、発信者が分かれば `timeline`、話題だけなら `search`。
3. **search は浅い索引**。空や 404 は「存在しない」の意味ではない。特定の投稿が見つかっていれば、その投稿の `replies` / `thread` を読むほうが確実。
4. **一次情報を優先**：投稿本文を読み、引用・リポスト経由の要約だけで判断しない。
5. **数字は時点のスナップショット**。いいね・閲覧数は取得時点の値として書く。
6. **結論と根拠を分ける**。根拠の投稿 URL を必ず残す。

## 記録のルール（このリポジトリの CLAUDE.md に従う）

- リサーチ結果は、用途に応じて以下に保存する。
  - AI・ツール検証の内容 → `06_learning/ai-lab/YYYY-MM-DD_テーマ.md`
  - 営業ノウハウ・トークの参考 → `02_work/sales-knowledge/テーマ.md`
  - キャリア・発信の参考 → `07_career/テーマ.md`
  - 分類に迷う → `00_inbox/YYYY-MM-DD_メモ.md`
- 各メモには **取得日・検索語・投稿 URL** を残す。
- 推測で補わない。不明な点は `（要確認）` と書く。
- 投稿者の個人情報（連絡先など）や、社外秘になりうる情報は、そのまま書くか伏せるか迷ったら確認する。
- 認証情報は扱わない。このスキルはログインもキー入力も要らない。要求されたら拒否する。

## よくある間違い

- `x.com` を直接 fetch する → 空の JS 殻や `fetch failed` になる。ミラー API を使う。
- Windows の PowerShell で `>` にリダイレクトすると UTF-16 になる。標準出力を直接取るか `| Out-File -Encoding utf8` を使う。
- プロキシ越しに同じ HTTP 接続を使い回すと 401 になることがある。リクエストごとに新しく開く。
- v2 の `status` には `views` / `media` / `article` が無い。それが必要なら `tweet`（v1）を使う。

## 制限（正直に）

- 読み取り専用。投稿・いいね・フォローはできない。
- 公開情報のみ。DM や非公開アカウントの内容は取れない。
- 検索は浅い。網羅的な調査には向かない。
- 第三者の公開ミラーに依存する。仕様変更や停止の可能性がある。
- 公開の投稿でも、個人の発言を扱うときは出典を明記し、晒す形の再利用はしない。
