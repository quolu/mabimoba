# 内容の更新から配信までの図

このリポジトリは図の仕組みの外にあるので、手で持つ。手順の正本は `maintenance.md`。ここは形だけを示す。

## 機能図

```mermaid
flowchart LR
  edit[内容を書く] --> build[check・build・カード]
  build --> deploy[公開する]
  deploy --> notify[Discordへ配信する]
```

## データフロー図

```mermaid
flowchart LR
  official[公式の告知・X] --> portal[content/portal.json]
  portal --> pages[ページ・検索・カード]
  portal --> feed[更新情報・Atom・discord-updates.json]
  pages --> site[公開サイト]
  feed --> site
  feed --> bot[Discordのボット] --> channels[登録先チャンネル]
```

## 状態遷移図

Discordへの配信の、サーバーごと・通知1件ごとの状態。

| 状態 | 出来事 | 次の状態 |
|---|---|---|
| 未送信 | 配信に成功 | 通知済み |
| 未送信 | 4xx（送れていない） | 未送信（原因を直して `npm run notify`） |
| 未送信 | 通信断・5xx・応答不正 | 保留 |
| 保留 | 届いたIDを `--confirm-message` で照合して一致 | 通知済み |
| 保留 | 未着を確かめて `--retry-unsent` | 未送信 |

保留は再起動をまたいで残り、自動では送り直さない。
