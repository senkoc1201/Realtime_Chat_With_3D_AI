# AI Talking Avatar

A real-time AI-powered talking avatar application that combines speech recognition, AI conversation, text-to-speech, and 3D lip-sync animation using Babylon.js and OpenAI's Whisper API.

## 🌟 Features

- **Real-time Speech Recognition**: Uses OpenAI's Whisper API for accurate speech-to-text conversion
- **AI Conversation**: Powered by GPT-4o for intelligent responses in French
- **Text-to-Speech**: Converts AI responses to natural-sounding speech using OpenAI's TTS
- **3D Avatar Animation**: Realistic lip-sync animation using morph targets and visemes
- **Interactive Recording**: Click-to-record microphone interface with visual feedback
- **3D Visualization**: Built with Babylon.js for smooth 3D rendering and animations

## 🏗️ Architecture

### Frontend (React + Vite + Babylon.js)
- **3D Engine**: Babylon.js for 3D avatar rendering and animation
- **Audio Recording**: RecordRTC for microphone capture
- **UI Framework**: Vanilla JavaScript with modern ES6+ features
- **Build Tool**: Vite for fast development and building

### Backend (Flask + Python)
- **Speech Processing**: OpenAI Whisper for speech recognition
- **AI Integration**: OpenAI GPT-4o for conversation generation
- **Text-to-Speech**: OpenAI TTS API for voice synthesis
- **Lip-sync Analysis**: Custom viseme matching algorithm
- **CORS Support**: Flask-CORS for cross-origin requests

## 🚀 Quick Start

### Prerequisites

- Node.js (v16 or higher)
- Python 3.8+
- OpenAI API key

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd AI-Talking-Avatar-main
   ```

2. **Backend Setup**
   ```bash
   cd backend
   pip install -r requirement.txt
   ```

3. **Frontend Setup**
   ```bash
   cd frontend
   npm install
   ```

4. **Environment Configuration**
   Create a `.env` file in the backend directory:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

### Running the Application

1. **Start the Backend Server**
   ```bash
   cd backend
   python app.py
   ```
   The backend will run on `http://localhost:5000`

2. **Start the Frontend Development Server**
   ```bash
   cd frontend
   npm run dev
   ```
   The frontend will run on `http://localhost:3000`

3. **Open your browser** and navigate to `http://localhost:3000`

## 🎮 How to Use

1. **Grant Microphone Permission**: When prompted, allow the browser to access your microphone
2. **Click the Microphone Button**: Press and hold the microphone button to start recording
3. **Speak Your Question**: Ask any question in any language (responses will be in French)
4. **Watch the Avatar**: The 3D avatar will animate with lip-sync as it responds
5. **Listen to the Response**: The AI will respond with both visual animation and audio

## 🔧 Technical Details

### Viseme System
The application uses a sophisticated viseme matching system with 15 different mouth shapes:
- `mouthOpen`, `viseme_PP`, `viseme_FF`, `Viseme_TH`, `viseme_DD`
- `viseme_kk`, `viseme_CH`, `viseme_SS`, `viseme_nn`, `viseme_RR`
- `viseme_aa`, `viseme_E`, `viseme_I`, `viseme_O`, `viseme_U`

### Audio Processing Pipeline
1. **Recording**: Browser captures audio using WebRTC
2. **Transcription**: OpenAI Whisper converts speech to text
3. **AI Processing**: GPT-4o generates contextual response
4. **TTS Generation**: OpenAI TTS creates natural speech
5. **Lip-sync Analysis**: Custom algorithm matches words to visemes
6. **Animation**: Morph targets animate the 3D avatar

### 3D Avatar
- **Model Format**: GLB/GLTF 3D models with morph targets
- **Rendering**: Babylon.js engine with HDR environment lighting
- **Animation**: Real-time morph target manipulation for lip-sync
- **Camera Controls**: ArcRotateCamera with constrained movement

## 📁 Project Structure

```
AI-Talking-Avatar-main/
├── backend/
│   ├── app.py                 # Flask backend server
│   ├── requirement.txt        # Python dependencies
│   └── speech.mp3            # Generated speech output
├── frontend/
│   ├── public/
│   │   └── assets/
│   │       ├── *.glb         # 3D avatar models
│   │       └── *.env         # HDR environment maps
│   ├── index.html            # Main HTML file
│   ├── main.js               # Core application logic
│   ├── recorder.js           # Audio recording utilities
│   ├── style.css             # Styling
│   ├── package.json          # Node.js dependencies
│   └── vite.config.js        # Vite configuration
└── README.md
```

## 🛠️ API Endpoints

### Backend Endpoints

- `GET /` - Welcome message
- `POST /upload` - Process audio and return response with lip-sync data
- `POST /uploadVideo` - Process video file for transcription
- `POST /tts` - Text-to-speech conversion

### Request/Response Format

**POST /upload**
```json
// Request: FormData with audio file
// Response:
{
  "text": "AI response text",
  "audio": "base64_encoded_audio",
  "steps": [
    {
      "word": "hello",
      "viseme": "viseme_aa",
      "start": 0.1,
      "end": 0.3,
      "similarity": 0.85
    }
  ]
}
```

## 🎨 Customization

### Adding New Avatars
1. Place your GLB model in `frontend/public/assets/`
2. Update the model path in `main.js`:
   ```javascript
   BABYLON.SceneLoader.ImportMesh('', './assets/', 'YourModel.glb', scene, ...)
   ```

### Modifying Visemes
Update the viseme array in both `app.py` and `main.js`:
```javascript
const visems = [
  "mouthOpen", "viseme_PP", "viseme_FF", 
  // ... add your custom visemes
]
```

### Changing AI Behavior
Modify the system prompt in `app.py`:
```python
def get_openai_response(user_input):
    user_input = "Your custom prompt here: " + user_input
    # ... rest of the function
```

## 🔒 Security Notes

- **API Keys**: Never commit your OpenAI API key to version control
- **CORS**: The current CORS configuration allows all origins (`*`) - restrict this in production
- **HTTPS**: Use HTTPS in production for microphone access

## 🐛 Troubleshooting

### Common Issues

1. **Microphone Not Working**
   - Ensure HTTPS is enabled (required for microphone access)
   - Check browser permissions for microphone access

2. **3D Model Not Loading**
   - Verify GLB files are in the correct assets directory
   - Check browser console for loading errors

3. **API Errors**
   - Verify your OpenAI API key is correctly set
   - Check your OpenAI account has sufficient credits

4. **CORS Issues**
   - Ensure backend is running on the correct port
   - Check CORS configuration in `app.py`

## 📝 Dependencies

### Backend Dependencies
- `flask` - Web framework
- `flask-cors` - CORS support
- `openai` - OpenAI API client
- `python-dotenv` - Environment variable management
- `gtts` - Google Text-to-Speech (alternative TTS)

### Frontend Dependencies
- `@babylonjs/core` - 3D rendering engine
- `@babylonjs/loaders` - 3D model loading
- `recordrtc` - Audio recording
- `vite` - Build tool and dev server

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **OpenAI** for Whisper, GPT-4o, and TTS APIs
- **Babylon.js** for the 3D rendering engine
- **RecordRTC** for audio recording capabilities
- **Flask** for the backend framework

## 📞 Support

If you encounter any issues or have questions, please:
1. Check the troubleshooting section above
2. Search existing issues in the repository
3. Create a new issue with detailed information about your problem

---

**Made with ❤️ for the AI and 3D graphics community**
