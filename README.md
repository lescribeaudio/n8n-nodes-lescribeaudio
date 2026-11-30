# `n8n-nodes-lescribeaudio` — Official n8n Community Node for Le Scribe Audio

Official MIT-licensed **n8n community node** and HMAC-SHA256 webhook trigger for the **Le Scribe Audio** Public REST API (`/api/v1/public`).

Transcribe long French audio and video recordings (`.mp3`, `.m4a`, `.wav`, `.mp4`, `.ds2`, `.dss`, up to 10 hours / 10 GB) into modifiable Microsoft Word (`.docx`), `.SRT`, `.VTT`, `.TXT`, and structured `.JSON`, with speaker diarization and optional executive + chrono-thematic summary.

- **Data storage in France (OVHcloud, AES-256)** with 1-click deletion
- **AI inference via Google Cloud Vertex AI (Europe region, Zero Data Retention)** — no training on user data
- **No intrusive meeting bot** — asynchronous file/URL submission only

---

## Installation

### Via n8n Community Nodes UI (Recommended)

1. In your n8n instance, go to **Settings → Community Nodes**.
2. Click **Install a community node**.
3. Enter `n8n-nodes-lescribeaudio`, acknowledge the risks, and click **Install**.

### Via npm (Self-Hosted)

```bash
npm install n8n-nodes-lescribeaudio
```

Restart n8n after installation.

---

## Credentials

Both nodes authenticate with the **Le Scribe Audio API** credential (`leScribeAudioApi`).

### 1. Generate your Personal API Key

1. Sign in to your account on [lescribeaudio.com](https://lescribeaudio.com) (free accounts include 30 minutes of transcription with no credit card required).
2. Open the **API & MCP Integrations** page at [https://lescribeaudio.com/integrations-mcp](https://lescribeaudio.com/integrations-mcp) (or generate a token programmatically via `POST /api/v1/public/tokens`).
3. Create a new **Personal API Key** — copy the token starting with `lsa_api_...` (it is shown once).

### 2. Configure the Credential in n8n

In n8n, go to **Credentials → Add credential → Le Scribe Audio API** and fill in:

| Field | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| **Personal API Key** | Yes | *(empty)* | Your Le Scribe Audio Personal API Key (`lsa_api_...`), sent automatically as `Authorization: Bearer <token>`. |
| **Base URL** | Yes | `https://lescribeaudio.com` | Base URL of the Le Scribe Audio API. Keep the default `https://lescribeaudio.com` for production. |

Click **Save** — n8n automatically verifies your credentials by calling `GET /api/v1/public/transcriptions?limit=1`.

---

## Operations

This package provides **two nodes**:

### 1. Le Scribe Audio (`leScribeAudio`)

Action node (also enabled as an n8n AI Agent tool via `usableAsTool: true`).

#### Resource: `Transcription`

| Operation | API Endpoint | Description & Key Parameters |
| :--- | :--- | :--- |
| **Submit From Public URL** (`submitUrl`) | `POST /api/v1/public/transcriptions` | Submit a public HTTPS audio/video URL (`Source Media URL`, optional `Filename Override`, `Verbatim Mode`: `Clean (Edited)` or `Full Verbatim`, `Generate Executive & Chrono-Thematic Summary`, `Context Hints` up to 400 chars, optional `Per-Job Webhook Callback URL`). |
| **Submit Binary File** (`submitFile`) | `POST /api/v1/public/transcriptions` | Upload an incoming n8n binary file (`Binary Property Name`, default `data`) using `multipart/form-data`, with the same transcription options (`Verbatim Mode`, `Generate Summary`, `Context Hints`, `Per-Job Webhook Callback URL`). |
| **Get** (`get`) | `GET /api/v1/public/transcriptions/{fileId}` | Retrieve transcription status, metadata, diarized speaker segments, and generated summary for a given `File ID`. |
| **List** (`list`) | `GET /api/v1/public/transcriptions` | List your recent transcriptions (`Limit`, default `50`). |
| **Export** (`export`) | `GET /api/v1/public/transcriptions/{fileId}/export` | Export a completed transcription by `File ID` in `Word (.docx)`, `SubRip (.srt)`, `WebVTT (.vtt)`, `Plain Text (.txt)` (returned as binary `data`), or structured `JSON (.json)`. |

#### Resource: `Webhook`

| Operation | API Endpoint | Description & Key Parameters |
| :--- | :--- | :--- |
| **List** (`listWebhooks`) | `GET /api/v1/public/webhooks` | List all configured outbound webhooks on your account. |
| **Create** (`createWebhook`) | `POST /api/v1/public/webhooks` | Register a new outbound HTTPS endpoint (`Webhook HTTPS URL`). |
| **Test** (`testWebhook`) | `POST /api/v1/public/webhooks/{webhookId}/test` | Send a signed `webhook.test` event to verify your endpoint (`Webhook ID`). |
| **Delete** (`deleteWebhook`) | `DELETE /api/v1/public/webhooks/{webhookId}` | Remove a configured outbound webhook (`Webhook ID`). |

### 2. Le Scribe Audio Trigger (`leScribeAudioTrigger`)

Webhook trigger node that starts an n8n workflow automatically whenever a transcription finishes.

- **Events** (`events`, required, multi-select):
  - `transcription.completed` *(default)* — fired when a transcription and optional summary are ready for export.
  - `transcription.failed` — fired if processing fails.
  - `webhook.test` — fired when testing a webhook.
- **Verify HMAC-SHA256 Signature** (`verifySignature`, boolean, default `true`):
  - Validates the `X-LeScribe-Signature` header (`t=<unix_timestamp>,v1=<hex_hmac_sha256>`) using the secret returned on registration, with a 300-second replay-protection window.
- **Automatic Webhook Lifecycle**:
  - Activating the workflow calls `POST /api/v1/public/webhooks` with n8n's webhook URL and stores the returned `webhookId` and signing `secret` in workflow static data.
  - Deactivating the workflow automatically calls `DELETE /api/v1/public/webhooks/{webhookId}` to clean up the registration.

---

## Usage Example & Setting Up the Trigger

Because long recordings (1 to 10 hours) are processed asynchronously, the recommended pattern uses **two parts** — shipped ready to import in [`workflows/1-drive-audio-to-word-summary.json`](./workflows/1-drive-audio-to-word-summary.json):

### Step 1: Submit Audio Files for Transcription

1. Add a **Google Drive Trigger** (`File Created` in a watched folder) followed by a **Google Drive → Download** node (outputs binary property `data`).
2. Add a **Le Scribe Audio** node and select your **Le Scribe Audio API** credential:
   - **Resource**: `Transcription`
   - **Operation**: `Submit Binary File`
   - **Binary Property Name**: `data`
   - **Verbatim Mode**: `Clean (Edited)`
   - **Generate Executive & Chrono-Thematic Summary**: `true`
3. When a new audio/video file arrives, the node uploads it to Le Scribe Audio and immediately returns a JSON payload containing `file_id` and `status: "queued"`.

### Step 2: Configure the Le Scribe Audio Trigger & Export the `.docx`

1. In the same workflow (or a dedicated completion workflow), add a **Le Scribe Audio Trigger** node:
   - **Credential**: select your **Le Scribe Audio API** credential.
   - **Events**: keep `Transcription Completed` (`transcription.completed`).
   - **Verify HMAC-SHA256 Signature**: keep `true` (recommended).
2. Connect the trigger to a **Le Scribe Audio** node:
   - **Resource**: `Transcription`
   - **Operation**: `Export`
   - **File ID**: `={{ $json.data.file_id }}`
   - **Export Format**: `Word (.docx)`
3. Optionally connect a destination node (Google Drive Upload, Nextcloud, Email, or Slack) to deliver the exported `.docx` binary file.
4. **Activate the workflow** (toggle **Active** ON in n8n). Your n8n instance must be reachable over HTTPS (`WEBHOOK_URL` configured on self-hosted n8n). Upon activation, the trigger automatically registers its webhook with Le Scribe Audio and verifies every incoming event's HMAC-SHA256 signature.

---

## Ready-to-Import Workflow Templates (`workflows/`)

Import any JSON file below via **Workflows → Import from File** in n8n:

1. `workflows/1-drive-audio-to-word-summary.json` — Watches a Google Drive folder, uploads new recordings to Le Scribe Audio (`submitFile` with executive + chrono-thematic summary), listens with `Le Scribe Audio Trigger`, and exports the modifiable `.docx` Word file.
2. `workflows/2-mairie-conseil-rgaa-subtitles.json` — Submits a municipal council video URL (`submitUrl`) and exports RGAA 4.1 `.VTT` subtitles alongside the `.docx` minutes draft on completion.
3. `workflows/3-nextcloud-entretien-shs-iramuteq.json` — Submits qualitative research interviews in `Full Verbatim` mode and exports structured `.JSON` segments for downstream analysis.

---

## Compatibility & Resources

- **Compatibility**: Tested with n8n v1.x+ (`n8nNodesApiVersion: 1`, Node.js >= 18).
- **API & MCP Integration Hub**: https://lescribeaudio.com/integrations-mcp
- **OpenAPI 3.1 Specification**: https://lescribeaudio.com/docs/openapi-public-v1.json
- **RGPD & Security Overview**: https://lescribeaudio.com/securite-rgpd
- **License**: MIT
