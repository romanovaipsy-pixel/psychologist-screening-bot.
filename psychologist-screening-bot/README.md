# Telegram screening bot (starter)

The bot offers two screening questionnaires: depressive symptoms (21 items) and anxiety (21 items). Answers are processed in memory only. Before each test, the user explicitly chooses whether to share the final score, interpretation, and Telegram numeric ID with the practitioner. Without opt-in, nothing is sent to the practitioner. The practitioner must first open the bot and press Start once so it can message their account. Sessions are discarded after completion or /cancel.

## Important before public launch

- This is a screening aid, not diagnosis or treatment. Have a qualified clinician review all copied wording, scoring, and result labels against the exact licensed version you are authorized to use.
- The supplied depression PDF contained items 1–20; item 21 below is wording supplied by the practitioner, with scores 0,1,2,3 in order.
- The anxiety PDF's interpretation text leaves score 36 unclear; the bot currently follows the literal wording and assigns 36 to the middle band. Confirm with the clinician before launch.
- The depression questionnaire includes an item about suicide thoughts. A nonzero response triggers supportive urgent-help guidance, but this bot cannot assess imminent danger or provide crisis response. Review this text for the countries served.
- Results are sensitive health information. Consent is opt-in. Tell users clearly who receives the result and why; consider adding a retention/deletion policy before public use.
- A Telegram username/contact link is provided for voluntary follow-up. The bot cannot start a personal chat with a user; they must tap the link and message the practitioner.
- A new token must be stored as the environment variable BOT_TOKEN on your host, never committed to files or sent in chat. Revoke the exposed old token in BotFather.

## Run locally

Python 3.10+; no third-party packages required.

macOS/Linux:

```sh
export BOT_TOKEN='paste-new-token-in-local-terminal-only'
python3 bot.py
```

Windows PowerShell:

```powershell
$env:BOT_TOKEN='paste-new-token-in-local-terminal-only'
py bot.py
```

Keep the process running. For hosting, use an always-on worker/service that supports a persistent Python process; add BOT_TOKEN as a secret environment variable. Do not select a serverless function that terminates between requests. The included Dockerfile is suitable for a persistent worker.

Commands: /start and /cancel.

## Checks

```sh
python3 -m unittest -v
```
