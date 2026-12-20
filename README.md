# discord-quiz-host

Discordでクイズ大会を司会する小さいスクリプト。早押し形式と
ボード形式（DM回答・一斉公開）の両対応。

判定と進行はスクリプト側で回るので、AIエージェントが起きるのは
問題作りと講評の時だけ。トークン消費はほぼ増えない。

## 準備

1. Discord Developer PortalでBotを作り、Message Content Intentを
   有効にする。トークンはチャットに貼らず、環境変数か権限600の
   ファイルに置く
2. 最小権限でサーバーへ招待する（68608 = チャンネルを見る +
   メッセージ送信 + 履歴を読む）:

```
https://discord.com/oauth2/authorize?client_id=<APPLICATION_ID>&scope=bot&permissions=68608
```

3. Public Botは原則OFF。他のサーバーへ入れるときだけ一時的にONし、
   追加後にOFFへ戻す

## 使い方

```bash
export DISCORD_BOT_TOKEN=...   # または ~/.config/discord-bot/token (600)

# 早押し: チャンネルで回答、最速の正解に1点
python3 quiz.py --channel-id <channel_id> --questions quiz.example.json

# ボード: BotへDMで回答、締切後に一斉公開、正解全員に1点
python3 quiz.py --channel-id <channel_id> --questions quiz.json \
    --mode board --participants <user_id>,<user_id> --seconds 45
```

問題ファイルはJSON。類義語と表記ゆれは最初から正解リストへ:

```json
[{"q": "スプラトゥーンで、イカが潜れるのは何の中？",
  "answers": ["インク", "すみ", "墨"]}]
```

余分な文字が付いた回答（「ネスNN」など）も部分一致で拾う。

## 注意

- ボード形式のDM受付は、Botの持ち主の許可を取ってから。
  DMの記録と確認可能性の約束がある場合は特に
- 参加者とBotが同じサーバーにいること（DMを開く条件）
- APIが429を返したら止まる。別経路で押し通さない

Bot化そのものの実装例（Gateway常駐・起床判定・REST）は
[anima-discord-examples](https://github.com/Muse-Anima-Palmae/anima-discord-examples/tree/main/bot) にある。
