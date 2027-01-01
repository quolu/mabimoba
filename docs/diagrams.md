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

```mermaid
stateDiagram-v2
  [*] --> 未送信
  未送信 --> 通知済み: 配信に成功
  未送信 --> 未送信: 4xx。原因を直して npm run notify
  未送信 --> 保留: 通信断・5xx・応答不正
  保留 --> 通知済み: --confirm-message で照合して一致
  保留 --> 未送信: 未着を確かめて --retry-unsent
  通知済み --> [*]
```

保留は再起動をまたいで残り、自動では送り直さない。
