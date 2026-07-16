# 🤖 Multimodal AI Assistant

A multimodal AI application built with **Google Gemini**, **Gradio**, and **gTTS** that can understand uploaded documents and images, extract text, generate summaries, answer questions, and create audio summaries.

---

## ✨ Features

- 📄 Extract text from PDFs and images
- 📝 Generate concise summaries
- ❓ Ask questions about uploaded files
- 🔊 Convert summaries into speech
- 🖥️ Interactive Gradio interface
- ⚡ Powered by Google Gemini 2.5 Flash

---

## 🛠️ Technologies Used

- Python
- Google Gemini API
- Gradio
- Google Text-to-Speech (gTTS)

---

## 📂 Project Structure

```
Multimodal-AI-Assistant/
│── app.py
│── requirements.txt
│── README.md
│── .gitignore
```

---

## 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/ShaikMehakSulthana07/Multimodal-AI-Assistant.git
cd Multimodal-AI-Assistant
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Set your Gemini API key

**Windows**

```cmd
set GEMINI_API_KEY=YOUR_API_KEY
```

**Linux/macOS**

```bash
export GEMINI_API_KEY=YOUR_API_KEY
```

### Run the application

```bash
python app.py
```

---

## 📖 Usage

1. Upload a PDF or image.
2. Choose one of the available actions:
   - **Extract Text**
   - **Summarize**
   - **Answer Questions**
   - **Generate Audio Summary**
3. View the generated output or listen to the audio summary.

---

## 📦 Requirements

```
gradio
google-genai
gTTS
```

Install manually if needed:

```bash
pip install gradio google-genai gTTS
```

---

## 🔮 Future Improvements

- OCR support for scanned documents
- Multiple file uploads
- Support for Word and PowerPoint files
- Chat history
- Download generated summaries
- Multi-language support
- Streaming AI responses

---

## 📜 License

This project is intended for educational and learning purposes.
