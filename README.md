## License

This project is licensed under the [MIT License](LICENSE).

# 🧠 Website Summarizer using LLM

## Project contribution

Shows a practical LLM workflow for extracting web content and turning it into a concise, readable summary.

## Architecture

```mermaid
flowchart LR
  U[Website URL] --> X[Content extraction]
  X --> C[Cleaning and chunking]
  C --> L[LLM summarisation]
  L --> O[Concise website summary]
```

A simple and effective tool to extract and summarize content from any web page using a Large Language Model (LLM).  
Perfect for getting quick summaries of articles, blogs, research papers, and more.

---

## 📌 Features

- 🔗 Accepts any public webpage URL as input
- 📄 Extracts readable content (ignores ads, navigation, etc.)
- 🤖 Summarizes content using an LLM (like GPT-3.5/4)
- 🧹 Clean and concise output

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/AryaLolusare2712/website-summarizer-using-llm.git
cd website-summarizer-using-llm
```

---

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

3. Set Up API Key
Create a .env file in the root directory and add your OpenAI API key:

```env
OPENAI_API_KEY=your_openai_key_here
```
