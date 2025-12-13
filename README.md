# Podcast Classification Project

### 1️⃣ Project Overview

Our project, developed as part of the Master 2 ILTI at **Université M’Hamed Bougara de Boumerdès**, focuses on **automatic classification of podcast episodes by theme**.  

With the rapid growth of audio content and the popularity of podcasts, it has become challenging for platforms and users to manage and find relevant episodes quickly. Our goal was to **design an intelligent system that can automatically classify podcasts by theme**, using advanced **speech recognition** and **Natural Language Processing (NLP)** techniques.  

The system integrates modern approaches:  
- **Automatic Speech Recognition (ASR)** to convert audio into text.  
- **NLP preprocessing** to clean and prepare the textual data.  
- **Deep learning models** (fine-tuned BERT) for theme classification.  
- **Retrieval-Augmented Generation (RAG)** to enrich context understanding and generate summaries.  

The system is fully automated and can handle large datasets efficiently, making content analysis fast and reliable.

---

### 2️⃣ How the System Works

The workflow of our system is as follows:

1. **Audio Transcription → Text**  
   - We use **OpenAI’s Whisper** to convert podcast audio files into raw text.  
   - Accurate transcription is critical because it directly affects classification performance.

2. **Text Preprocessing**  
   - Minimal cleaning (removing extra spaces, handling missing values).  
   - Concatenate the title and description of each episode into a single text.  
   - Tokenization and attention mask creation for transformer models.  
   - Encode categories using a **LabelEncoder** to convert textual labels into numeric indices.

3. **Classification with Fine-Tuned BERT**  
   - We use **DistilBERT**, a pre-trained transformer model, fine-tuned on our dataset.  
   - The model predicts the thematic category of each podcast episode.  
   - Output includes **predicted category** and **confidence score**.

4. **RAG-Based Summary Generation**  
   - **Gemini (Google Generative AI)** is used to create structured summaries of the episode’s main topics and key points.  
   - This enriches the understanding of the content beyond simple classification.

5. **Final Output**  
   - Each episode gets a **predicted category** and a **comprehensive AI-generated summary**, useful for recommendations, analysis, or indexing.

---

### 3️⃣ Setup Instructions

To run the project locally, follow these steps:

1. **Install dependencies**  
   ```bash
   pip install -r requirements.txt
   ```
2. **Download Whisper model**
The project uses the small Whisper model:
```
import whisper
model = whisper.load_model("small")

```
3. **Prepare the main script**

Make sure your audio files (e.g., podcast.mp3) are in the project folder.
Set your Gemini API key in the script:

```
GEMINI_API_KEY = "your_api_key_here"

```
4. **Run The Script**

Make sure your audio files (e.g., podcast.mp3) are in the project folder.
Set your Gemini API key in the script:

```
python main.py


```

This will:

- Transcribe the podcast audio.

- Generate an AI summary with Gemini.

- Classify the podcast using the fine-tuned BERT model.

- Display results and optionally save them to a file.
