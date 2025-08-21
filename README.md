# Using Claude Code Router with Local and Cloud LLMs

This guide provides step-by-step instructions on how to configure the `@musistudio/claude-code-router` (CCR) to create a powerful, hybrid AI setup. You will learn how to route requests between your own **local models (via Ollama)** for speed and privacy, and **Google's powerful Gemini models** for advanced reasoning and long-context tasks.

## 1. Prerequisites

Before you begin, ensure you have the following:

1.  **Claude Code Router (`ccr`):** You should have the `ccr` CLI tool installed. If not, you can install it via npm:
    ```bash
    npm install -g @musistudio/claude-code-router
    ```
2.  **(For Local Models) Ollama:** If you want to use local models, download and install Ollama from [https://ollama.com/](https://ollama.com/).
3.  **(For Local Models) Models Pulled:** Pull the local models you wish to use. For this guide, we'll use:
    *   `gemma3:1b`
    *   `qwen2.5coder-1.5b`
    ```bash
    ollama pull gemma3:1b
    ollama pull qwen2.5coder-1.5b
    ```
4.  **(For Cloud Models) Google AI API Key:** To use Gemini models, you need a free API key from Google.
    *   Go to **[Google AI Studio](https://aistudio.google.com/app/apikey)**.
    *   Sign in with your Google account.
    *   Click **"Create API key"** and copy the generated key. You will need it for the configuration file.

## 2. Configuration

The magic of `ccr` lies in its configuration file. We will set up a single file that defines both your local Ollama providers and the cloud-based Google provider.

### Step 2.1: Create the Configuration File

If you haven't already, create the necessary directory and file in your user home folder:

```bash
mkdir -p ~/.claude-code-router
touch ~/.claude-code-router/config.json
```

### Step 2.2: Create the Hybrid Configuration

Open `~/.claude-code-router/config.json` in a text editor and paste the following content. **Remember to replace `"YOUR_GOOGLE_API_KEY"` with the key you generated from Google AI Studio.**

```json
{
  "PORT": 3456,
  "HOST": "127.0.0.1",
  "APIKEY": "",
  "LOG": true,
  "LOG_LEVEL": "info",
  "Providers": [
    {
      "name": "Ollama",
      "type": "openai",
      "baseURL": "http://localhost:11434/v1",
      "apiKey": "ollama",
      "models": ["gemma3:1b", "qwen2.5coder-1.5b"],
      "headers": {}
    },
    {
      "name": "Google",
      "type": "google",
      "apiKey": "YOUR_GOOGLE_API_KEY",
      "models": [
        "gemini-1.5-flash-latest",
        "gemini-1.5-pro-latest"
      ]
    }
  ],
  "Router": {
    "default": "Ollama,gemma3:1b",
    "background": "Google,gemini-1.5-flash-latest",
    "think": "Google,gemini-1.5-pro-latest",
    "longContext": "Google,gemini-1.5-pro-latest",
    "webSearch": "Google,gemini-1.5-pro-latest"
  }
}
```

### Configuration Explained

*   **`Providers` Array:** We have defined two providers:
    1.  **`Ollama`**:
        *   `type: "openai"`: We use this type because Ollama provides an OpenAI-compatible API.
        *   `baseURL`: The local address for your Ollama server.
        *   `models`: Your local models.
    2.  **`Google`**:
        *   `type: "google"`: The specific type for connecting to the Gemini API.
        *   `apiKey`: **This is where you paste your key.**
        *   `models`: The powerful cloud models we want to use. `gemini-1.5-pro-latest` is excellent for both complex reasoning and its massive 1 million token context window.

*   **`Router` Section:** This is where you set the rules.
    *   `"default": "Ollama,gemma3:1b"`: For quick, simple tasks, it defaults to your fast local model.
    *   `"background": "Google,gemini-1.5-flash-latest"`: For background tasks, we use the fast Gemini Flash model.
    *   `"think": "Google,gemini-1.5-pro-latest"`: For complex reasoning (`ccr code --think ...`), it routes to the most powerful model, Gemini 1.5 Pro.
    *   `"longContext": "Google,gemini-1.5-pro-latest"`: If a request has a very large number of tokens, it will automatically use Gemini 1.5 Pro.

## 3. Running and Using Your Router

Your intelligent, hybrid router is now configured.

1.  **Start the server:**
    ```bash
    ccr start
    ```

2.  **Check the status:**
    ```bash
    ccr status
    ```
    You should now see both "Ollama" and "Google" listed as active providers.

3.  **Use it!**
    *   **For a simple, fast query (uses local model):**
        ```bash
        ccr code "Write a python function to check if a number is prime."
        ```

    *   **For a complex reasoning task (uses Gemini 1.5 Pro):**
        ```bash
        ccr code --think "Explain the theory of relativity in simple terms."
        ```

    *   **To explicitly choose a model:**
        You can always override the routing rules by specifying the provider and model directly.
        ```bash
        ccr code "translate 'hello world' to spanish" -m "Google,gemini-1.5-flash-latest"
        ```

You have now successfully created a sophisticated code router that intelligently uses free local and cloud-based AI models!
