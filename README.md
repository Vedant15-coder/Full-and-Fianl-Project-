# HandSignify: AI-Powered Sign Language Detection

HandSignify is a professional web application that uses computer vision and state-of-the-art machine learning (MediaPipe and Random Forest) to detect and translate sign language gestures in real-time. This project is specifically designed for accessibility and serves as a powerful bridge between sign language users and the hearing community.

## 🚀 Key Features

- **Real-Time Detection**: Capture ASL gestures via your local webcam with instant text and speech feedback.
- **Multi-Mode Converter**:
  - **Sign → Text**: Translate hand signs into text in real-time.
  - **Text → Signs**: Convert written text into ASL visual sequences.
  - **Voice → Signs**: Use your microphone to see sign language in real-time.
  - **Sign → Voice**: Convert detected signs directly into spoken audio.
- **Robust Authentication**: Secure user login and registration system with OAuth support (Google, GitHub).
- **Interactive UI**: Modern, glassmorphism-based design with smooth animations and intuitive navigation.

## 🛠️ Tech Stack

- **Backend**: Flask (Python), Flask-SocketIO
- **Frontend**: HTML5, Vanilla CSS, JavaScript, GSAP (Animations), Lucide Icons
- **ML/CV**: OpenCV, MediaPipe, Scikit-Learn (Random Forest)
- **Database**: SQLAlchemy (SQLite)

## ⚙️ Setup Instructions

To run this project locally, follow these steps:

### 1. Clone the Repository
```powershell
git clone https://github.com/Vedant15-coder/Full-and-Fianl-Project-.git
cd Full-and-Fianl-Project-
```

### 2. Create a Virtual Environment
We recommend using a virtual environment to avoid dependency conflicts:
```powershell
python -m venv .venv
.\.venv\Scripts\activate
```

### 3. Install Dependencies
```powershell
pip install -r requirements.txt
```

### 4. Configuration
Ensure you have a `.env` file in the root directory (copy `.env.example` if it exists) with your secret keys and database configuration.

## 🚀 Running the Project

### Start the Server
Run the application directly:
```powershell
python app.py
```
The application will be available at `http://127.0.0.1:5001`.

---

## 📷 Camera & Real-Time Detection (Crucial)

**IMPORTANT**: Because this application uses `OpenCV` to access your hardware directly, it MUST be run on a device with a connected camera.

1.  **Permission**: Your browser will ask for camera permission. Ensure you allow it.
2.  **Environment**: Ensure your hand is well-lit and clearly visible in the camera frame.
3.  **Local Execution**: This feature performs best when run locally. If you deploy this to a cloud server (like Render or Heroku), the **Camera feature will not work** because those servers do not have webcams. To show it online, we recommend using a tunnel tool like **Ngrok**.

## 🧪 Machine Learning Details
The model is trained on standard ASL alphabets and common phrases. 
- **Landmark Detection**: Uses MediaPipe to track 21 hand landmarks.
- **Classification**: A Random Forest classifier (scikit-learn 1.3.0) predicts the gesture with high accuracy.

---
© 2026 Vedant - HandSignify.
Built with ❤️ for Accessibility.
