# 🌐 Azure Translator Hub

A modern full-stack web application that combines Azure Cognitive Services for speech recognition, translation, and text-to-speech capabilities.

## ✨ Features

- 🎤 **Speech to Text (STT)** - Upload audio files and convert them to text
- 🔄 **Multi-Language Translation** - Translate text between 5 languages
- 🔊 **Text to Speech (TTS)** - Convert text to natural-sounding speech

## 🛠️ Tech Stack

**Frontend:**
- React.js
- Axios for API calls
- Modern CSS with animations

**Backend:**
- FastAPI (Python)
- Azure Cognitive Services Speech SDK
- Azure Translator API
- Uvicorn server

## 📋 Prerequisites

- Python 3.8+
- Node.js 20+
- Azure Cognitive Services account with:
  - Speech Service API key
  - Translator API key

## ⚙️ Installation

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Create a virtual environment:
```bash
python -m venv .venv
.venv\Scripts\activate  # On Windows
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file with your Azure credentials:
```env
AZURE_SPEECH_KEY=your_speech_key
AZURE_SPEECH_ENDPOINT=https://your_region.api.cognitive.microsoft.com/
AZURE_TRANSLATOR_KEY=your_translator_key
AZURE_TRANSLATOR_ENDPOINT=https://api.cognitive.microsofttranslator.com/
AZURE_REGION=your_region
```

5. Run the backend server:
```bash
python -m uvicorn main:app --reload
```

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

## 🚀 Usage

1. **Backend**: Runs on `http://localhost:8000`
   - API Documentation: `http://localhost:8000/docs`

2. **Frontend**: Runs on `http://localhost:3000`

## 🌍 Supported Languages

- 🇮🇳 Hindi
- 🇬🇧 English
- 🇫🇷 French
- 🇪🇸 Spanish
- 🇯🇵 Japanese

## 📁 Project Structure

```
Translator/
├── backend/
│   ├── main.py              # FastAPI application
│   ├── azure_speech.py      # Azure services integration
│   ├── requirements.txt     # Python dependencies
│   └── .env                 # Environment variables
├── frontend/
│   ├── src/
│   │   ├── components/      # React components
│   │   │   ├── STT.js
│   │   │   ├── Translate.js
│   │   │   └── TTS.js
│   │   ├── App.js
│   │   └── App.css
│   └── package.json
└── README.md
```

## 🔑 API Endpoints

- `GET /` - Health check
- `POST /stt` - Speech to text conversion
- `POST /translate` - Text translation
- `POST /tts` - Text to speech conversion

## 🎨 UI Features

- Modern gradient design
- Smooth animations
- Responsive layout
- Loading states
- Visual feedback

## 📝 License

MIT License

## 👤 Author

karan7307

---

**Note:** Make sure to keep your Azure API keys secure and never commit them to version control.
