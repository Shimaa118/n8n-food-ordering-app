# AI Choice, Fallback, and Assumptions

## 1. AI Choice and Setup

* **Model:** `llama3.1:8b` via Ollama, selected for local, open‑source requirements.
* **Setup:** The `docker-compose.yml` includes an Ollama service that:

  * Pulls the `llama3.1:8b` model.
  * Exposes an OpenAI-compatible API endpoint `/v1/chat/completions` on port **11434**.
  * Allows n8n to communicate with it using `LLM_API_URL`.

## 2. AI Extraction and Validation (Free‑Text Item Addition)

* The LLM is given the full menu (`menu.json`) + user free text.
* Prompt instructs LLM to return strict JSON matching the schema used by the **Structured Output Parser**.
* JSON must contain: `item_id`, `item_name`, `quantity`, `price`.
* **Validation:** The Structured Output Parser ensures JSON validity; invalid output triggers fallback mechanisms.

## 3. Fallback Mechanism

### **Structured Parsing **

* A Switch node checks for explicit commands like `/start`, `menu`, or callback actions such as `view_cart`.
* Ensures fast, deterministic responses.

### **LLM as Fallback for Free Text**

* If no command is matched, message routes to the LLM for natural-language item extraction.

## 4. Assumptions

### **n8n Data Tables**

* `orders`  — stores cart items.
* `profiles` — stores user data (Name, Phone, Address).
* `cart` — stores summarized cart.

### **Menu Data**

* `menu.json` is hardcoded and injected into the LLM context for item recognition.
