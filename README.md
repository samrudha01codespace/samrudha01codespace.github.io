# 🤖 Offline AI - On-Device LLM Chat Application

<div align="center">

![Version](https://img.shields.io/badge/version-7.22.16.21-blue)
![Android](https://img.shields.io/badge/Android-26%2B-green)
![Kotlin](https://img.shields.io/badge/Kotlin-100%25-purple)
![License](https://img.shields.io/badge/license-MIT-orange)

**A powerful, privacy-focused Android application that runs Large Language Models (LLMs) entirely on-device.**

[Features](#-features) • [Models](#-supported-models) • [Installation](#-installation) • [Architecture](#-architecture) • [Development](#-development) • [Contributing](#-contributing)

</div>

---

## 📖 Overview   

Offline AI is a cutting-edge Android application that brings the power of Large Language Models directly to your device. No internet connection required, no data sent to external servers - your conversations stay completely private and secure.

### Why Offline AI?

- 🔒 **Complete Privacy**: All AI processing happens on your device
- ⚡ **Fast Responses**: No network latency, instant AI interactions
- 🌐 **Works Offline**: Use AI capabilities anywhere, anytime
- 💰 **Zero Cost**: No API fees or subscription required
- 🎯 **Multiple Models**: Choose from various AI models for different tasks

---

## ✨ Features

### 🧠 Multiple AI Backends
- **MediaPipe (LiteRT)**: Optimized for mobile devices with efficient inference
- **GGUF Format**: Support for llama.cpp compatible models
- **Vision Models**: Analyze and discuss images with AI
- **Reasoning Models**: Advanced chain-of-thought and logic-based reasoning

### 💬 Chat Capabilities
- **Multi-Session Management**: Create and manage multiple chat conversations
- **Session History**: Persistent chat history with Room Database
- **Context-Aware**: Maintains conversation context for coherent responses
- **Vision Support**: Upload and discuss images with vision-enabled models
- **Markdown Rendering**: Beautiful formatting of AI responses
- **Code Syntax Highlighting**: Proper display of code snippets

### 🛠️ Advanced Features
- **Dynamic Model Switching**: Change between different AI models on the fly
- **Adjustable Parameters**: Fine-tune temperature, top-k, top-p, and context length
- **RAM Optimization**: Automatic memory management and checks
- **16KB Page Size Support**: Optimized for modern Android devices
- **Background Downloads**: Download models while using the app
- **Progress Tracking**: Real-time download and generation progress
- **Error Handling**: Graceful error recovery and user feedback

### 🎨 User Interface
- **Material 3 Design**: Modern, beautiful UI following latest Android guidelines
- **Dark/Light Theme**: Automatic theme switching based on system settings
- **Smooth Animations**: Fluid transitions and loading indicators
- **Responsive Layout**: Adapts to different screen sizes
- **Navigation Drawer**: Easy access to all features
- **Bottom Sheets**: Contextual controls and settings

---

## 🤖 Supported Models

The app supports multiple state-of-the-art AI models, each optimized for specific tasks:

### Text Generation Models

#### 1. **Smart Text Chat** (Qwen2.5-1.5B-Instruct)
- **Size**: 1.57 GB
- **Type**: MediaPipe
- **Best For**: General conversations, writing, coding, and math
- **Features**: Fast, efficient, great for everyday tasks

#### 2. **High-Precision Text AI** (Gemma3-1B-IT)
- **Size**: 1.05 GB
- **Type**: LiteRT with Tools
- **Best For**: Advanced text understanding, detailed descriptions
- **Features**: Tool-calling support, higher accuracy

#### 3. **Versatile Text AI** (Gemma2-2B-IT)
- **Size**: 2.71 GB
- **Type**: MediaPipe + Tools
- **Best For**: Complex language tasks, diverse applications
- **Features**: Robust performance, broad comprehension

#### 4. **Mobile Text Edge** (Gemma2-2B-IT Optimized)
- **Size**: 2.7 GB
- **Type**: MediaPipe
- **Best For**: Fast generation on resource-constrained devices
- **Features**: Optimized inference, mobile-first design

### Vision Model

#### 5. **Ultimate Vision Assistant** (Gemma-3N-E2B-IT)
- **Size**: 3.14 GB
- **Type**: MediaPipe Vision
- **Best For**: Image analysis, visual question answering
- **Features**: Multi-modal understanding, see and discuss images

### Reasoning Model

#### 6. **Thinking & Reasoning Assistant** (DeepSeek-R1-Distill-Qwen-1.5B)
- **Size**: 1.86 GB
- **Type**: MediaPipe
- **Best For**: Multi-step thinking, structured reasoning, logic problems
- **Features**: Chain-of-thought reasoning, math-solving capabilities

---

## 📋 Requirements

### Minimum Requirements
- **Android Version**: 8.0 (API Level 26) or higher
- **RAM**: 4GB recommended (minimum varies by model)
- **Storage**: 2-4GB free space per model
- **Architecture**: ARM64 (arm64-v8a) or x86_64

### Recommended Specifications
- **Android Version**: 12.0 (API Level 31) or higher
- **RAM**: 6GB or more
- **Storage**: 10GB+ free space for multiple models
- **Processor**: Octa-core with NPU/GPU acceleration

---

## 🚀 Installation

### Option 1: Build from Source

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/OfflineLLM.git
cd OfflineLLM
```

2. **Open in Android Studio**
   - Launch Android Studio (Hedgehog 2023.1.1 or newer)
   - Select "Open an Existing Project"
   - Navigate to the cloned directory

3. **Sync and Build**
   - Wait for Gradle sync to complete
   - Build > Make Project (Ctrl+F9 / Cmd+F9)

4. **Run on Device**
   - Connect your Android device or start an emulator
   - Run > Run 'app' (Shift+F10 / Ctrl+R)

### Option 2: Install APK
Download the latest release APK from the [Releases](https://github.com/yourusername/OfflineLLM/releases) page.

---

## 🏗️ Architecture

The app follows a modern Android architecture pattern with clear separation of concerns:

### Key Layers

#### **Presentation Layer**
- Jetpack Compose UI with Material 3 design
- Navigation drawer and bottom sheets
- Real-time chat interface with markdown support

#### **Business Logic Layer**
- MVVM architecture with ViewModels
- Coroutine-based asynchronous operations
- State management for UI updates
- Message streaming and session management

#### **Data Layer**
- Room Database for persistent storage
- Chat sessions and message history
- Efficient data access with DAOs

#### **AI Backend Layer**
- **MediaPipe Backend**: Optimized LiteRT inference
- **GGUF Backend**: llama.cpp integration
- Unified interface for multiple model types
- Hardware acceleration support

#### **Model Management**
- Background download service
- Progress tracking and notifications
- Model validation and caching

---

## 🔧 Technology Stack

### Core Technologies
- **Language**: Kotlin 100%
- **UI Framework**: Jetpack Compose with Material 3
- **Architecture**: MVVM with Coroutines
- **Database**: Room Persistence Library
- **Dependency Injection**: Manual DI with ViewModelFactory

### AI/ML Libraries
- **MediaPipe Tasks GenAI**: `com.google.mediapipe:tasks-genai:0.10.27`
- **MediaPipe Vision**: `com.google.mediapipe:tasks-vision`
- **LiteRT**: Google's on-device ML runtime
- **llama.cpp**: Native C++ inference engine (via JNI)
- **TensorFlow Lite GPU**: Hardware acceleration support
- **ONNX Runtime**: For image generation models

### Android Components
- **Compose BOM**: androidx.compose.bom
- **Lifecycle ViewModel**: State management
- **WorkManager**: Background task scheduling
- **DataStore**: Preferences storage
- **Navigation**: Compose navigation
- **Coroutines**: Asynchronous programming

### Networking & Downloads
- **OkHttp**: HTTP client for downloads
- **Cronet**: Google's networking stack (embedded)
- **Coil**: Image loading for Compose

### UI Enhancement
- **Markwon**: Markdown rendering
- **Compose RichText**: Rich text formatting
- **Material Icons Extended**: Icon library
- **Splash Screen API**: Modern splash screen

### Utilities
- **Gson**: JSON parsing
- **Jsoup**: HTML parsing
- **ML Kit**: Text summarization
- **Google Play Services**: In-app updates and reviews

---

## 🎯 Configuration

### Model Configuration (`models.json`)
Each model is defined with the following properties:
```json
{
  "name": "Model Display Name",
  "filename": "model-file.task",
  "link": "https://download-url",
  "download_size": "Size in GB",
  "description": "Model description and use cases",
  "isUncensored": false,
  "template_id": 0,
  "isVision": false,
  "isTools": false,
  "isimageGen": false,
  "isMediapipe": true,
  "isGGUF": false
}
```

### Build Configuration
- **minSdk**: 26 (Android 8.0)
- **targetSdk**: 36
- **compileSdk**: 36
- **versionCode**: 29
- **versionName**: "7.22.16.21"

### NDK Configuration
Supported ABIs:
- `arm64-v8a` (64-bit ARM for physical devices)
- `x86_64` (64-bit Intel for emulators)

### ProGuard/R8
The release build enables:
- Code minification
- Resource shrinking
- Obfuscation for production

---

## 💻 Development

### Setting Up Development Environment

1. **Prerequisites**
   - Android Studio Hedgehog (2023.1.1) or newer
   - JDK 11 or higher
   - Android SDK with API 26-36
   - NDK 25.0 or newer
   - At least 20GB free disk space

2. **Clone and Configure**
```bash
git clone https://github.com/yourusername/OfflineLLM.git
cd OfflineLLM

# Create local.properties file with SDK path
echo "sdk.dir=/path/to/Android/Sdk" > local.properties
```

3. **Build the Project**
```bash
# Clean build
./gradlew clean

# Build debug APK
./gradlew assembleDebug

# Build release AAB
./gradlew bundleRelease
```

### Running Tests
```bash
# Run unit tests
./gradlew test

# Run instrumented tests
./gradlew connectedAndroidTest
```

### Code Style
- Follow [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)
- Use Android Studio's code formatter (Ctrl+Alt+L)
- Keep functions focused and single-purpose
- Document complex logic with comments

---

## 🔍 Key Features Implementation

### 1. **Streaming Text Generation**
The app implements real-time streaming of AI responses for a smooth, ChatGPT-like experience. Tokens are generated and displayed progressively as the model processes the input.

### 2. **Multi-Session Chat Management**
Leverages Room Database for persistent chat history:
- Sessions stored with unique IDs
- Messages linked with foreign key relationships
- Automatic cleanup on session deletion
- Chronological message ordering

### 3. **Dynamic Model Loading**
Models are downloaded on-demand and cached locally:
- Background download service with notifications
- Real-time progress tracking
- Automatic model switching between chat sessions
- File integrity verification

### 4. **RAM-Aware Execution**
The app performs memory checks before starting inference to ensure stable operation:
- Monitors available system memory
- Prevents execution on low-memory conditions
- Provides user feedback for resource constraints
- Optimizes model selection based on available RAM

### 5. **16KB Page Size Support**
Fully optimized for Android 15+ devices with 16KB memory page alignment, ensuring compatibility with the latest hardware and OS configurations.

---

## 🐛 Known Issues & Limitations

1. **Memory Requirements**: Larger models (2GB+) require devices with 6GB+ RAM
2. **First Load Time**: Initial model loading can take 10-30 seconds
3. **Battery Usage**: Intensive AI inference can drain battery quickly
4. **Storage Space**: Each model requires significant storage (1-4GB)
5. **ANR Warnings**: Long-running inference may trigger ANR warnings on some devices

### Workarounds
- Close background apps before running large models
- Use power-saving mode disabled for best performance
- Keep at least 2GB free storage for optimal operation

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### Reporting Bugs
1. Check if the issue already exists
2. Provide detailed reproduction steps
3. Include device info and Android version
4. Attach logs if possible

### Suggesting Features
1. Describe the feature and its benefits
2. Explain use cases
3. Consider implementation complexity

### Pull Requests
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Guidelines
- Write clear, self-documenting code
- Add comments for complex logic
- Include unit tests for new features
- Follow existing code style
- Update documentation as needed

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Google MediaPipe Team** - For the excellent LiteRT framework
- **llama.cpp** - For the GGUF inference engine
- **Hugging Face Community** - For providing optimized models
- **Android Open Source Project** - For the robust Android platform
- **Jetpack Compose Team** - For the modern UI toolkit

---

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/OfflineLLM/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/OfflineLLM/discussions)
- **Email**: support@genzopia.com

---

## 🗺️ Roadmap

### Upcoming Features
- [ ] Multi-language support (i18n)
- [ ] Voice input/output integration
- [ ] Model quantization options
- [ ] Custom model import
- [ ] Export chat history
- [ ] Widget support
- [ ] Wear OS companion app
- [ ] Desktop mode optimization

### Long-term Goals
- [ ] Federated learning capabilities
- [ ] On-device fine-tuning
- [ ] Plugin system for extensions
- [ ] Cloud sync (optional)

---

## 📊 Project Stats

![GitHub stars](https://img.shields.io/github/stars/yourusername/OfflineLLM?style=social)
![GitHub forks](https://img.shields.io/github/forks/yourusername/OfflineLLM?style=social)
![GitHub issues](https://img.shields.io/github/issues/yourusername/OfflineLLM)
![GitHub pull requests](https://img.shields.io/github/issues-pr/yourusername/OfflineLLM)

---

<div align="center">

**Made with ❤️ for privacy-conscious AI enthusiasts**

[⬆ Back to Top](#-offline-ai---on-device-llm-chat-application)

</div>

