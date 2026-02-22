# 🎭 Facial Expression's Emotion Detector 

A comprehensive real-time emotion detection system using Convolutional Neural Networks (CNN) with both desktop and web-based interfaces.

## 📋 Overview

This project implements a sophisticated emotion detection system that can identify seven different emotions from facial expressions in real-time. The system uses a pre-trained CNN model and offers two modes of operation:

- **Desktop Application**: Standalone Python app with webcam interface
- **Web Application**: Full-stack React + Flask application with database integration

## 🎯 Emotions Detected

- 😠 **Angry**
- 🤢 **Disgust** 
- 😨 **Fear**
- 😊 **Happy**
- 😐 **Neutral**
- 😢 **Sad**
- 😲 **Surprise**

## 🏗️ Architecture

### Backend Components
- **CNN Model**: Pre-trained Keras model (`model.h5`) for emotion classification
- **Face Detection**: Haar Cascade classifier for face detection
- **Flask API**: RESTful backend for web application
- **Supabase Integration**: Cloud database for storing analysis results

### Frontend Components
- **React Application**: Modern web interface
- **Real-time Processing**: Live webcam emotion detection
- **Statistics Dashboard**: Historical analysis visualization
- **File Upload**: Image and video analysis capabilities

## 📁 Project Structure

```
Emotion_Detection_CNN-main/
├── 📂 backend/
│   ├── app.py                    # Flask web application
│   ├── main.py                   # Desktop application
│   ├── model.h5                  # Pre-trained CNN model (15.4MB)
│   ├── haarcascade_frontalface_default.xml  # Face detector
│   ├── requirements.txt          # Core dependencies
│   ├── backend_requirements.txt # Backend-specific dependencies
│   └── start_backend.sh          # Backend startup script
├── 📂 frontend/
│   ├── src/                      # React source code
│   ├── public/                   # Static assets
│   ├── package.json              # Node.js dependencies
│   ├── .env                      # Environment variables
│   ├── .env.example              # Environment template
│   └── start_frontend.sh         # Frontend startup script
├── 📂 notebooks/
│   └── emotion-classification-cnn-using-keras.ipynb  # Training notebook
├── .env                          # Backend environment variables
├── .env.example                  # Backend environment template
└── README.md                     # This file
```

## 🚀 Quick Start

### Option 1: Desktop Application (Simple)

1. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run Desktop App**
   ```bash
   python main.py
   ```

3. **Usage**
   - Press 'q' to quit
   - Allow camera permissions when prompted

### Option 2: Web Application (Full-featured)

1. **Backend Setup**
   ```bash
   # Install backend dependencies
   pip install -r backend_requirements.txt
   
   # Configure environment (optional - works without Supabase)
   cp .env.example .env
   # Edit .env with your Supabase credentials or leave empty for guest mode
   
   # Start backend server
   python app.py
   ```

2. **Frontend Setup**
   ```bash
   cd frontend
   
   # Install dependencies
   npm install
   
   # Configure environment (optional)
   cp .env.example .env
   # Edit .env with your Supabase credentials or leave empty for guest mode
   
   # Start frontend
   npm start
   ```

3. **Access the Application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## 🔧 Configuration

### Environment Variables

#### Backend (.env)
```bash
# Supabase Configuration (Optional - works without these)
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-supabase-anon-key
```

#### Frontend (frontend/.env)
```bash
# Supabase Configuration (Optional)
REACT_APP_SUPABASE_URL=https://your-project.supabase.co
REACT_APP_SUPABASE_ANON_KEY=your-supabase-anon-key
```

**Note**: The application works perfectly in guest mode without any database configuration.

## 📦 Dependencies

### Python Dependencies
```txt
tensorflow>=2.13.0      # Deep learning framework
opencv-python>=4.8.0    # Computer vision
numpy>=1.23.0           # Numerical computing
pandas>=1.5.0           # Data manipulation
matplotlib>=3.7.0       # Plotting
seaborn>=0.12.0         # Statistical visualization
flask==3.0.0            # Web framework (web app)
flask-cors==4.0.0       # CORS support
pillow>=10.0.0          # Image processing
supabase==2.3.0         # Database client (optional)
python-dotenv==1.0.0    # Environment variables
```

### Node.js Dependencies
```json
{
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "react-router-dom": "^6.20.0",
  "axios": "^1.6.2",
  "@supabase/supabase-js": "^2.39.0",
  "lucide-react": "^0.294.0",
  "recharts": "^2.10.3"
}
```

## 🎮 Features

### Desktop Application Features
- ✅ Real-time webcam emotion detection
- ✅ Face detection with bounding boxes
- ✅ Emotion labels with confidence scores
- ✅ Lightweight and fast
- ✅ No internet required

### Web Application Features
- ✅ **Live Analysis**: Real-time webcam emotion detection
- ✅ **File Upload**: Analyze images and videos
- ✅ **Statistics Dashboard**: View analysis history
- ✅ **Guest Mode**: Full functionality without database
- ✅ **Database Integration**: Store results with Supabase
- ✅ **Modern UI**: Clean, responsive interface
- ✅ **Export Results**: Download analysis data

## 🔬 Model Details

### CNN Architecture
- **Input**: 48x48 grayscale face images
- **Layers**: Convolutional + Pooling + Dense layers
- **Output**: 7 emotion classes with softmax activation
- **Accuracy**: ~66% on validation set (FER-2013 dataset)

### Training Dataset
- **Source**: FER-2013 (Kaggle)
- **Size**: 35,887 images
- **Training**: 28,821 images
- **Validation**: 7,066 images
- **Classes**: 7 emotion categories

## 🛠️ Development

### Training the Model (Optional)
```bash
jupyter notebook emotion-classification-cnn-using-keras.ipynb
```

### Project Setup Scripts
```bash
# Start backend
./start_backend.sh

# Start frontend
cd frontend && ./start_frontend.sh
```

## 🔒 Security & Privacy

- ✅ **Local Processing**: All image processing done locally
- ✅ **No Data Collection**: No data sent to external servers
- ✅ **Guest Mode**: Full functionality without database
- ✅ **Secure Database**: Encrypted Supabase integration (optional)

## 🐛 Troubleshooting

### Common Issues

#### Camera Access Issues
```bash
# macOS: Grant camera permissions
System Preferences → Security & Privacy → Camera → Enable Terminal
```

#### Import Errors
```bash
# Verify installations
pip list | grep -E "(tensorflow|opencv|numpy)"

# Reinstall if needed
pip install --upgrade tensorflow opencv-python numpy
```

#### Frontend Build Issues
```bash
# Clear npm cache
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

#### Backend Connection Issues
- Ensure backend is running on port 5000
- Check firewall settings
- Verify CORS configuration

### Performance Optimization
- **Good Lighting**: Works best in well-lit conditions
- **Face Position**: Front-facing faces yield best results
- **Distance**: Optimal at 2-3 feet from camera
- **Hardware**: GPU acceleration improves performance

## 📊 API Endpoints

### Flask Backend API
- `GET /` - Health check
- `POST /analyze` - Analyze image for emotions
- `POST /analyze_frame` - Real-time frame analysis
- `GET /statistics` - Get analysis history (with database)
- `POST /save_result` - Save analysis result (with database)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 🙏 Acknowledgments

- **FER-2013 Dataset**: Kaggle Face Expression Recognition Dataset
- **OpenCV**: Computer vision library
- **TensorFlow/Keras**: Deep learning framework
- **Haar Cascades**: Face detection algorithm
- **Supabase**: Backend-as-a-Service platform

## 📞 Support

For issues and questions:
- Check the troubleshooting section above
- Review the training notebook for model details
- Test with the desktop app first for debugging

---

**🎉 Ready to detect emotions? Start with `python main.py` for a quick demo, or set up the full web application for the complete experience!**
