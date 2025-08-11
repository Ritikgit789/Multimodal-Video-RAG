# Multimodal-Video-RAG

#### 🎥 Qwen2-VL 7B Instruct — Video Question Answering
###### 📌 Problem Statement
Understanding the content of videos and answering natural language questions about them is still challenging.

Most existing systems:

- Work only on text, not directly on video.
- Require manual transcription or frame extraction.
- Struggle with multimodal reasoning (linking visuals + text).

### ✅ Solution
This project uses **Qwen2-VL 7B Instruct**, a state-of-the-art open-source multimodal LLM, to directly process videos and answer user questions.

- Accepts video input + natural language queries.
- Extracts visual + (optional) audio context from the video.
- Generates context-aware answers that understand scenes and events.

### 🧠 Model
Model: Qwen/Qwen2-VL-7B-Instruct

Type: Multimodal Vision-Language Model
Parameters: 7 Billion
Capabilities: Image & video understanding, natural language generation
Inputs: Text, images, videos
Outputs: Natural language answers with multimodal reasoning

### 🔮 Future Work

- Add audio understanding: Integrate automatic speech recognition (ASR) for richer context from spoken dialogue.
- Improve retrieval with RAG: Combine Qwen2-VL with a retrieval system to search within long video transcripts.
- Real-time streaming support: Process and answer questions on live video feeds instead of only pre-recorded files.
