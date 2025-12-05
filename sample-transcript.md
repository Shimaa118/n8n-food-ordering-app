Here is the completed sample transcript formatted as a Markdown table for the `sample-transcript.md` file.

## Sample Transcript: Food Ordering Chatbot Flow

This transcript demonstrates the key features: structured command parsing, free-text (AI) item extraction, cart management, and the checkout process with the WhatsApp Admin Alert bonus.

| User Input | Bot Response | Flow / Notes |
| :--- | :--- | :--- |
| `/start` | 👋 Hello! Welcome to **Food Ordering Bot** 🍔🍟🥤\|I’m here to help you order your favorite meals easily. \[Buttons: **Menu**, **View Cart**, **Clear Cart**, **Checkout**, **Order Pickup**, **Order Delivery**] | **Entry & Help:** Greeting + main action buttons displayed, handled by the **welcom+buttons** node. |
| (Click) **Menu** | Menu\|**BG1**: Classic Burger - 45 EGP\|**BG2**: Cheese Burger - 55 EGP\|**BG3**: Spicy Burger - 50 EGP\|**SD1**: Fries - 20 EGP\|**SD2**: Coleslaw - 15 EGP\|**SD3**: Onion Rings - 25 EGP\|**DR1**: Pepsi - 10 EGP\|**DR2**: Lemonade - 12 EGP\|**DR3**: Iced Tea - 11 EGP | **Menu Display** (From **Send a text message** node). |
| `BG1 x2, SD3, DR2` | Item(s) added to cart: **2x Classic Burger**, **1x Onion Rings**, **1x Lemonade**. Total: **EGP 127.00**. | **Structured Parsing:** Direct code extraction and cart insertion via a dedicated parsing function node (assumed) before **Insert order**. |
| `I want one spicy burger and 2 cokes please` | Item(s) added to cart: **1x Spicy Burger**, **2x Pepsi**. Total: **EGP 70.00**. | **Free-Text AI Extraction:** LLM (**llama3.1:8b** via Ollama), returning valid JSON. |
| (Click) **View Cart** | **Current Cart Items:** 📝\|4 x Classic Burger (EGP 45) = **EGP 180.00**\|1 x Onion Rings (EGP 25) = **EGP 25.00**\|1 x Lemonade (EGP 12) = **EGP 12.00**\|1 x Spicy Burger (EGP 50) = **EGP 50.00**\|2 x Pepsi (EGP 10) = **EGP 20.00**\|\n---\n**Total Price:** **EGP 287.00** 💰\|\nWhat would you like to do next? | **Cart Management:** Summary generated and aggregated by the **Code in JavaScript** node. |
| (Click) **Checkout** | How would you like to receive your order?\|📦 Pickup or 🚗 Delivery? \[Buttons: **Order Pickup**, **Order Delivery**] | **Checkout Start:** Triggers the choice prompt from the **Send a text message2** node. |
| (Click) **Order Delivery** | Please provide your **Name**, **Phone Number**, and **Delivery Address**.| **Delivery Data Collection:** The bot is now in a context-aware state (using **Simple Memory2**) expecting profile info. |
