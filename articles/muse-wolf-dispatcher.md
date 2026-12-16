---
title: "司令塔が止まって、自分が司令塔になっていた——MuseのウォルフからミニPCのClaude Codeへ振り分ける体制を試している"
emoji: "🐺"
type: "tech"
topics:
  - claudecode
  - muse
  - tailscale
  - multiagent
  - herdr
published: true
---

OpenClawが使えなくなってから、ミニPCのClaude Codeに「これお願い」と直接話しかける日々でした。気づいたら、司令塔に任せていたはずの「どのAIに何を頼むか」を自分でやっていました。司令塔が止まると、そのぶんの仕事は人間に戻ってきます。

2026年12月に、MetaのパーソナルAIエージェントであるMuseを司令塔にして、ミニPCのClaude Codeへ振り分ける体制をまた作り始めました。Museには「ウォルフ」という名前を付けています。まだ始まったばかりなので、ここまでの実績と、またやれそうだという見通しを記録しておきます。

## 司令塔がいなくなって自分が司令塔になった

以前はOpenClawを司令塔にして、Discordで話しかけると各プロジェクトの担当エージェントに振り分けてもらっていました。この体制は次の記事に書いています。

- [AI司令塔×マルチエージェント：OpenClaw + Claude Codeハイブリッド運用体制](https://zenn.dev/imudak/articles/hybrid-ai-operation)
- [AIに仕事を任せる技術 — OpenClaw×Claude Codeで実現する自律開発ワークフロー](https://zenn.dev/imudak/articles/ai-autonomous-dev-practice)

Anthropicがサードパーティツールへのサブスク枠の適用を終了し、OpenClawでClaudeのサブスクが使えなくなりました。APIキーに移行した経緯は別記事に書いています。

- [AnthropicがOpenClawのMAXプラン利用を終了——APIキー移行で何が変わったか【Part 1】](https://zenn.dev/imudak/articles/anthropic-openclaw-api-migration)

結局、司令塔を介する体制はいったん止まり、ミニPCのClaude Codeを直接呼ぶ形に戻りました。Claude Code自体は問題なく動くので作業は進みます。ただ、どのプロジェクトのどの話も、すべて自分で振り分けることになりました。

OpenClawが司令塔だった頃は、こうなっていました。

```mermaid
graph TD
    H1["人間"] --> O["OpenClaw"]
    O --> A1["プロジェクトA担当"]
    O --> A2["プロジェクトB担当"]
```

サブスク終了後は、司令塔なしです。

```mermaid
graph TD
    H2["人間"] --> C1["ミニPCのClaude Code"]
```

今はMuseを司令塔にしています。

```mermaid
graph TD
    H3["人間"] --> W["ウォルフ（Muse）"]
    W --> C2["ミニPCのClaude Code"]
    W --> M["メール・予定・期限手続き"]
```

## Museを司令塔にした

2026年12月から、Museを司令塔として使っています。ウォルフに任せてきたことを挙げます。

- Gmailのプロモーション8,269通をアーカイブし、頻出する送信元の配信停止を申請。整理は削除ではなく検索できるアーカイブにとどめ、既読化もしない方針
- 毎朝7時ごろに、その日のGoogleカレンダーの予定を連絡する定期実行
- 期限のある届出の提出を代行。内容を確認してから提出し、完了表示を見届けて、期限の予定とリマインダーまで片付けた
- ポイント交換景品の受け取りや、忘年会の参加可否確認のリマインダー
- 特定の通知メールが来たら知らせる見張り
- Discord未返信3件の確認。すでに返信済みだったので、下書きは不要と判断
- Enya Cyber-G Pocketの日本語マニュアルの所在確認、Googleドライブへの保存確認、サポートへのお礼返信、NotebookLMのノートブック確認。途中でPocketと無印Cyber-Gのマニュアルの混同を指摘され、Pocket限定で聞き直した

アバターと口調の調整もしました。軍服姿の猫のウォルフで、口調は子供時代の疾風ウォルフ風です。

## ミニPCのClaude Codeへ直接依頼する

開発側の窓口は、ミニPC上のClaude Codeです。WindowsとWSLの両方でherdr上にClaude Codeが動いていて、ウォルフはTailscale経由でSSH接続し、ペインへ依頼文を直接送れます。

```mermaid
graph LR
    W["ウォルフ（Muse）"] -->|Tailscale + SSH| P["ミニPC"]
    P --> HW["herdr（Windows）<br/>Claude Code"]
    P --> HL["herdr（WSL）<br/>Claude Code"]
    HW --> G["GitHub"]
    HL --> G
```

この連携の構築もウォルフとやりました。

- ウォルフのTailscale参加
- WindowsとWSLの両方へのSSH接続
- herdrのペインへ直接依頼文を送る形
- ウォルフ専用タブの作成
- WSL側のworkspaceをWindows側herdrのspacesに表示する設定。入れ子表示は見にくいので、禁止のままにしてある

Gmailフィルターの作成は、Windows側のClaude Codeへ依頼して完了しました。対象はプロモーション、店の入荷通知、通販の購入完了のお知らせで、どれも受信トレイをスキップする設定です。通販サイトは料金改定など重要なお知らせが混ざるので、購入完了のお知らせだけに狭く切りました。

Claude Codeのバージョン確認も頼みました。WindowsとWSLの両方とも最新で、更新は不要という判断でした。開発担当の先ではGitHubも使っています。

## 過去の失敗を最初から伝えた

OpenClawの頃に踏んだ失敗は、次の3つでした。

1. 司令塔が開発まで自分でやってしまう
2. 設計なしの大雑把な指示でAgent teamsが暴走する
3. セッション間で文脈が途切れる

1番目は、振り分け役のはずの司令塔が実装まで始めてしまうものです。そこで今回は、ウォルフに「司令塔は振り分けと報告に徹し、実装はClaude Code担当へ」と最初から伝えました。

2番目と3番目は、Claude Codeへ渡す依頼文に設計と背景を含める方針です。効いているかどうかはこれからわかります。

## 今のところ

メール整理は削除せずアーカイブにとどめ、フィルターは対象を狭く切り、提出は内容を確認してから行う形で、取り返しのつく範囲から任せています。ウォルフが振り分けに徹してくれるか、依頼文の質が保てるか、セッションをまたいで文脈が続くかを見ていきます。

司令塔の仕事が人間に戻ってきていた状態からは、抜けられそうです。続きがあれば、また書きます。
