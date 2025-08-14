# Chat with Ollama via OpenAI Python SDK

This project demonstrates how to connect to an [Ollama](https://ollama.ai) local model using the OpenAI Python SDK interface.  
It sends a short conversation to a locally running model and prints the AI's reply.

## 📋 Requirements

- Python 3.8+
- [Ollama](https://ollama.ai/download) installed and running locally
- The OpenAI Python client library (`openai`)

## ⚙️ Installation

1. **Clone this repository**
   ```bash
   git clone https://github.com/yourusername/ollama-openai-demo.git
   cd ollama-openai-demo
   ```

2. **Install dependencies**
   ```bash
   pip install openai
   ```

3. **Run Ollama**
   Make sure Ollama is running locally on port `11434`:
   ```bash
   ollama serve
   ```

4. **Pull your desired model**  
   This example uses `gpt-oss:20b`. You can pull it (or change the model name in the script) with:
   ```bash
   ollama pull gpt-oss:20b
   ```

## 🚀 Usage

Run the script:
```bash
python chat_demo.py
```

**Example Output:**
```
The 2020 World Series was played at Globe Life Field in Arlington, Texas.
```

## 🛠 Customization

- Change the `model` name in the script to any model available in Ollama.
- Adjust the conversation messages for your own prompts.
- Integrate this setup into larger applications for local, private AI inference.

## 📄 License
This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
