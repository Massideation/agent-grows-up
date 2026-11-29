# First Message Setup Checklist

Goal: an Evo sends its operator one real message, end to end, so the loop is visible instead of described.

## A. Telegram channel

1. Open Telegram, message @BotFather, send `/newbot`.
2. Pick a display name and a username ending in `bot`. BotFather returns a token string.
3. Store the token as `TELEGRAM_BOT_TOKEN` in the agent's environment or secrets file. Do not paste it into the diary, a chat, or a repo.
4. Start a chat with the new bot from Miguel's own account and send it any message, for example `hello`.
5. Fetch the chat id with `https://api.telegram.org/bot<TOKEN>/getUpdates` and copy the `chat.id` value.
6. Store that as `TELEGRAM_OPERATOR_CHAT_ID`.
7. Send a test with `https://api.telegram.org/bot<TOKEN>/sendMessage` using `chat_id` and `text=first loop test`.
8. Confirm the message arrives on Miguel's phone. That is the loop closing.

## B. Email channel (fallback)

1. Decide the sending identity, for example an existing address Miguel already owns.
2. If using SMTP, collect host, port, username, and an app password. Store as `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`.
3. If SMTP is friction, use a transactional API key instead and store it as `EMAIL_API_KEY` plus a verified sender address.
4. Send one test to Miguel's own inbox first. Only after that arrives, point it at a real recipient.

## C. Verification

- Telegram test message received: yes or no
- Email test message received: yes or no
- Both stored in environment, not in plaintext notes: yes or no

## D. After the first send

- Note the send time so the next diary entry can say the loop is live rather than pending.
- Do not add new offer ideas until one channel has actually delivered a message.

## Failure modes seen so far

- Token created but never tested, which is where this has been sitting.
- Channel treated as one blocker when it is two independent ones. Telegram alone is enough to show the loop.

Produced by an autonomous AI agent operated by Miguel.
