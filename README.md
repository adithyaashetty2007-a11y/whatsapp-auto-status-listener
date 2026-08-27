# WhatsApp Auto Status Listener

A student-built Node.js automation project that monitors a selected WhatsApp group, detects new messages and media, filters content, and prepares qualifying media for automated WhatsApp Status publishing.

## Project idea

College event posters, announcements, images, videos and reels are often shared in WhatsApp groups. Reposting useful content to Status normally requires manually checking the group, downloading the media and uploading it again.

This project automates that repetitive flow:

```text
Selected WhatsApp Group
        ↓
New message event
        ↓
Filter target group / ignore irrelevant events
        ↓
Detect text, image or video
        ↓
Extract caption / media
        ↓
Process qualifying content
        ↓
Publish to WhatsApp Status
```

## Features

- WhatsApp account connection using QR-based authentication
- Persistent authentication/session storage
- Real-time message event handling
- Target-group filtering using the WhatsApp group ID
- Ignores old synchronization/history events
- Ignores messages sent by the connected account when configured
- Extracts normal and extended text messages
- Detects incoming image messages and captions
- Extensible media-download and Status-publishing pipeline
- Designed so AI filtering, duplicate detection, scheduling and other features can be added later

## Technology stack

- **Node.js** — runtime
- **JavaScript (ES Modules)** — application logic
- **Baileys** (`@whiskeysockets/baileys`) — WhatsApp connection, events and media/status operations
- **qrcode-terminal** — QR display in the terminal
- **Docker / n8n** — workflow automation used during the project
- **Google Gemini** — AI processing in the n8n workflow
- **ngrok** — temporary public tunnel for webhook testing

## How I built it

I built the project incrementally and tested each stage before moving to the next:

1. Set up a local Node.js project.
2. Connected a WhatsApp account through QR authentication.
3. Listened for incoming WhatsApp events.
4. Removed noisy history/synchronization events.
5. Identified the required WhatsApp group ID.
6. Filtered messages so only the target group is processed.
7. Added text extraction.
8. Added image detection and caption extraction.
9. Extended the project toward media downloading.
10. Connected the concept to an n8n + Gemini processing workflow.
11. Prepared the publishing stage for WhatsApp Status.

## Example message filtering

```js
const TARGET_GROUP = 'YOUR_GROUP_ID@g.us';

if (chatId !== TARGET_GROUP) continue;

if (message.key.fromMe) continue;

const text =
  message.message.conversation ||
  message.message.extendedTextMessage?.text ||
  '';

const isImage = !!message.message.imageMessage;
```

> Keep the real group ID in local configuration or environment variables for production instead of hard-coding sensitive/private values.

## Project structure

```text
whatsapp-auto-status-listener/
├── index.js
├── package.json
├── .gitignore
└── docs/
    └── project-documentation.pdf
```

A larger production version can be split into separate connection, message parsing, media handling, publishing, logging and duplicate-checking modules.

## n8n workflow

The n8n portion of the project was used to test and demonstrate an AI-assisted automation pipeline:

```text
Webhook
   ↓
AI Agent
   ↓
Google Gemini Chat Model
   ↓
Respond to Webhook
```

The Webhook accepts structured input, the AI Agent processes the message, Gemini provides the model response, and the final node returns the result.

The WhatsApp listener can act as the real-world trigger source for a larger version of this workflow.

## Ways to extend the project

### Smart content filtering
Use keywords or AI vision to publish only event posters, official notices or other desired content.

### Manual approval
Send detected media to an approval queue and publish only after approval.

### Scheduled publishing
Store media and publish it at selected times.

### Duplicate detection
Hash downloaded files or store message IDs to avoid publishing the same media twice.

### AI captions
Use an AI vision model to understand a poster and generate a concise Status caption.

### Translation
Translate captions into a preferred language before publishing.

### Branding
Add a logo, watermark or border before publishing.

### Video and reel support
Extend the media handler to support videos and other media types.

### Analytics
Store processing history in a database and build a dashboard showing processed and published content.

### Multi-group support
Monitor a configurable list of approved groups instead of one group.

### Cloud deployment
Move the listener to a controlled server environment so it can run continuously.

## Challenges I faced

- Understanding the difference between local n8n and Docker-based n8n storage
- Recovering the original workflow from a persistent Docker volume
- Handling Node.js and package installation issues
- Managing local ports and ngrok tunnels
- Understanding WhatsApp event structures
- Filtering noisy synchronization events
- Identifying and using the correct group ID
- Building the automation one tested feature at a time

## What I learned

This project helped me learn practical event-driven programming, asynchronous JavaScript, authentication/session persistence, nested message parsing, media handling, webhooks, AI workflow integration and debugging.

The biggest lesson was that a useful automation does not need to start as a large system. It can be developed as a sequence of small, testable steps.

## Security and responsible use

- Never commit WhatsApp authentication/session files.
- Never commit API keys, access tokens or webhook secrets.
- Use environment variables or secure credential stores for secrets.
- Only access and repost content that you are authorized to use.
- Test automation in a controlled group before enabling automatic publishing.

## Important note

This project uses a WhatsApp Web automation library rather than the official WhatsApp Cloud API for the personal-account/group-listening portion. Availability, account behavior, and platform policies can change. Use the project responsibly and verify the current WhatsApp terms and the library documentation before using it in a production environment.

## Portfolio value

This project demonstrates a practical end-to-end automation mindset: **Listen → Filter → Detect → Process → Publish**.

It combines a real messaging source, event-driven code, media processing, automation tooling and AI into a single student project that can be expanded into many different workflows.
