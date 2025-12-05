
# n8n Mini Food-Ordering Chatbot

Minimal yet reliable food-ordering chatbot over Telegram, orchestrated in n8n with light AI for free-text item extraction using a local open‑source model (Ollama with `llama3.1:8b`). Carts and orders persist per user via n8n Data Tables. Optional: WhatsApp Cloud API admin alert on order confirmation.

---

## Features

- **Entry & Help**: `/start` greeting + buttons: View Menu, My Cart, Checkout, Help.
- **Menu & Demo Data**: Hardcoded JSON menu (Burgers, Sides, Drinks with EGP prices) from `menu.json`.
- **Add to Cart**: Supports structured codes (e.g., `BG1 x2`, `DR1`) and free-text via local LLM extraction.
- **Cart Management**: View, Clear, Checkout with inline keyboards.
- **Checkout**: Collect Pickup/Delivery, Name, Phone, Address. Respond with Order ID and summary.
- **Persistence**: n8n Data Stores for carts, profiles, orders.
- **Resilience**: JSON validate AI output; fallback to structured parser if LLM fails.
- **Optional**: WhatsApp admin alert on order confirmation using WhatsApp Cloud API.

---

## Prerequisites

- Docker and Docker Compose
- A Telegram Bot (via BotFather) — you will paste the demo token during review
- Optional: Meta Developer account with WhatsApp Cloud API sandbox/app for the bonus

No proprietary keys are required. All AI inference runs locally via Ollama.

---

## Quick Start

1) **Clone** the repository and move into it.

2) **Create a `.env` file** next to `docker-compose.yml` with your local values:

```env
# Required for n8n URLs inside webhook nodes
N8N_HOST=localhost

# Optional (Bonus) — placeholders; leave empty unless testing WhatsApp
WA_PHONE_ID=
WA_TOKEN=

# LLM model tag used by Ollama (must match docker-compose)
LLM_MODEL=llama3.1:8b
```

3) **Start services** (n8n + Ollama):

```bash
docker compose up -d
```

The first run will pull `n8n` and `ollama` images and download the model (`llama3.1:8b`). The model download can take several minutes.

4) **Open n8n** at http://localhost:5678

5) **Import** `workflow.json` into n8n (top-right: Import from file) and enable the workflow.

6) **Set credentials/placeholders in n8n**:

- **Telegram**: In the Telegram Trigger/Send nodes, paste your demo Bot Token where indicated. This repo keeps placeholders; you will paste the token during review/testing.
- **WhatsApp (optional)**: In the HTTP Request node for WA Cloud API, set `WA_PHONE_ID` and `WA_TOKEN` (can reference envs above) and the recipient admin number used in your sandbox.

7) **Confirm Data Stores**: The workflow expects Data Stores for `carts`, `profiles`, and `orders`. The import will create them if missing. Ensure they are enabled.

8) **Test via Telegram**: Send `/start` to your bot and use buttons or free text (see Usage below).

---

## How It Works

- **Menu**: Items and prices come from `menu.json`. Codes like `BG1`, `SD1`, `DR1` map to Burgers/Sides/Drinks.
- **AI Extraction**: A Function/Code node calls a local LLM via OpenAI‑compatible API exposed by Ollama at `http://ollama:11434/v1/chat/completions` with model `llama3.1:8b`.
  - The prompt includes the menu and requires strict JSON output.
  - A validator node checks the JSON; on failure, the flow falls back to a structured code parser.
- **Persistence**: n8n Data Stores track cart items per `chat_id`, user profiles, and submitted orders (with generated Order IDs).
- **Checkout**: Collects mode (Pickup/Delivery), Name, Phone, Address; validates phone; summarizes order and returns an Order ID.
- **Bonus**: On successful order, optionally sends a WhatsApp message to an admin via Cloud API.

---

## Environment & Services

`docker-compose.yml` runs two services:

- **n8n** at `http://localhost:5678`
  - Uses `N8N_HOST` and `WEBHOOK_URL` for internal webhooks
  - Reads `LLM_API_URL` (`http://ollama:11434/v1`) and `LLM_MODEL`
  - Exposes placeholders for `TELEGRAM_BOT_TOKEN_ID`, `WA_PHONE_ID`, `WA_TOKEN`

- **ollama** at `http://localhost:11434`
  - Serves the OpenAI‑compatible `/v1` API
  - Pulls the model defined by `LLM_MODEL` on startup

If you change the model, update both your `.env` and `docker-compose.yml` to keep them consistent.

---

## Usage

- **/start**: Shows greeting and buttons: View Menu, My Cart, Checkout, Help.
- **View Menu**: Returns categories and item codes from `menu.json`.
- **Add to Cart**:
  - Structured: `BG1 x2`, `DR1`, `SD2 x3`.
  - Free-text: “two cheeseburgers and a coke”, “1 burger 2 fries”.
- **My Cart**: Shows contents, totals, and inline actions: Clear, Checkout.
- **Checkout**: Collect Pickup/Delivery, Name, Phone, Address. Confirms with Order ID and summary.

See `sample-transcript.md` for example conversations covering structured, free-text, ambiguity, and checkout flows.

---

## WhatsApp (Bonus)

This is optional. To test:

- Create a WhatsApp Cloud API app in Meta for Developers, set up a test phone number.
- Configure in n8n’s WA HTTP Request node:
  - `WA_PHONE_ID` (path parameter)
  - Bearer `WA_TOKEN`
  - Destination: your sandbox recipient number
- For the interview demo, keep placeholders in the repo and paste temporary values only in your local n8n.
