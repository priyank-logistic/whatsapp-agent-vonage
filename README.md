# Vonage WhatsApp Chatbot with Groq AI

This is a Python Flask application that demonstrates how to build a WhatsApp chatbot using the Vonage Messages API (Sandbox) and Groq's AI models (Llama 3).

## Prerequisites

- Python 3.8+
- [Vonage Account](https://dashboard.nexmo.com/sign-up) (for WhatsApp Sandbox)
- [Groq Cloud API Key](https://console.groq.com/)
- [ngrok](https://ngrok.com/) (for local development/tunneling)

## Installation

1. **Clone the repository** (if applicable) or download the source code.

2. **Create and activate a virtual environment** (recommended):
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

1. Create a `.env` file in the project root directory. You can copy the keys from your provider dashboards.

   ```env
   VONAGE_API_KEY=your_vonage_api_key
   VONAGE_API_SECRET=your_vonage_api_secret
   GROQ_API_KEY=your_groq_api_key
   ```

   > **Note:** The `VONAGE_SANDBOX_NUMBER` is currently set to the default Vonage Sandbox number (`14157386102`) in `config.py`. Update it if you are using a different number.

## Running the Application

1. **Start the Flask server**:
   ```bash
   python main.py
   ```
   The application will start on port 3000 by default.

2. **Expose your local server to the internet** (required for Vonage webhooks):
   Using ngrok:
   ```bash
   ngrok http 3000
   ```
   Copy the forwarding URL (e.g., `https://your-domain.ngrok-free.app`).

## Setting up Vonage Webhooks

1. Go to the [Vonage API Dashboard](https://dashboard.nexmo.com/).
2. Navigate to **Messages and Dispatch** -> **Sandbox**.
3. Configure the webhooks using your ngrok URL:
   - **Inbound URL**: `https://your-domain.ngrok-free.app/inbound`
   - **Status URL**: `https://your-domain.ngrok-free.app/status`
4. Save the configuration.
5. Link your WhatsApp number to the sandbox by scanning the QR code or sending the specified phrase to the sandbox number.

## Usage

Send a message to the Vonage Sandbox WhatsApp number. The application will receive the message, send it to Groq's Llama 3 model, and reply with the AI-generated response on WhatsApp.

## Resources

- [Original Tutorial: ChatGPT WhatsApp Integration](https://developer.vonage.com/en/blog/chatgpt-whatsapp-integration-in-5-easy-steps-how-to-guide#step-4-call-openai-api-and-send-whatsapp-reply) - This project is adapted from this guide, replacing OpenAI with Groq.
