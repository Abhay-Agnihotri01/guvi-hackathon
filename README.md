# 🎙️ EchoTruth AI

**Verifying voice authenticity across languages.**

A sophisticated multi-language AI-generated voice detection platform with explainability, microservice architecture, and enterprise-grade features.

## 🌟 Features

- **Multi-Language Support**: Tamil, English, Hindi, Malayalam, Telugu
- **Ensemble AI Detection**: 3 complementary models for high accuracy
- **Explainable Results**: Detailed reasoning behind every detection
- **Developer API**: RESTful API with JWT authentication
- **Real-time Analysis**: < 2 second response time
- **Beautiful UI**: Modern React interface with dark mode
- **Production Ready**: Docker-based microservice architecture

## 🏗️ Architecture

```
React Frontend → Spring Boot API Gateway → Python AI Service
                        ↓                          ↓
                   PostgreSQL              PyTorch Models
                        ↓
                      Redis
```

### Services

1. **Backend** (Spring Boot 3 + Java 21)
   - API Gateway
   - Authentication & Authorization
   - Database & Caching
   - Business Logic

2. **AI Service** (Python + FastAPI)
   - Ensemble Detection (Wav2Vec2, XGBoost, Spectral Autoencoder)
   - Audio Processing
   - Explainability Engine

3. **Frontend** (React 18)
   - Voice Detection Dashboard
   - Detailed Analysis Views
   - Developer API Portal
   - Admin Panel

## 📋 Prerequisites

- **Java 21+** and Maven
- **Python 3.11+** and pip
- **Node.js 18+** and npm
- **Docker & Docker Compose** (for containerized deployment)
- **PostgreSQL 15** (or use Docker)
- **Redis 7** (or use Docker)

## 🚀 Quick Start

### Option 1: Docker Compose (Recommended)

```bash
# Clone the repository
git clone <your-repo-url>
cd tribhuj

# Copy environment file
cp .env.example .env

# Edit .env with your configurations
# Then start all services
docker-compose up --build

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:8080
# AI Service: http://localhost:8000
# API Docs: http://localhost:8080/swagger-ui.html
```

### Option 2: Local Development

#### 1. Start Infrastructure

```bash
# Start PostgreSQL and Redis
docker-compose up postgres redis -d
```

#### 2. Run AI Service

```bash
cd ai-service

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Download/prepare models (if not included)
# python scripts/download_models.py

# Start service
uvicorn app.main:app --reload --port 8000
```

#### 3. Run Backend

```bash
cd backend

# Build and run
./mvnw clean install
./mvnw spring-boot:run

# Or on Windows
mvnw.cmd clean install
mvnw.cmd spring-boot:run
```

#### 4. Run Frontend

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

## 📚 API Documentation

Once the backend is running, access interactive API documentation at:

- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **OpenAPI Spec**: http://localhost:8080/v3/api-docs

### Example API Request

```bash
# Login to get JWT token
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "demo@echotruth.ai",
    "password": "demo123"
  }'

# Analyze voice (replace YOUR_JWT_TOKEN)
curl -X POST http://localhost:8080/api/v1/voice/analyze \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -F "audio=@sample_voice.wav"
```

### Response Example

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "classification": "AI_GENERATED",
  "confidence": 0.93,
  "language": "Tamil",
  "explanation": {
    "reasoning": [
      "Pitch variance significantly lower than human baseline",
      "Spectral repetition detected",
      "Matched neural vocoder signature"
    ],
    "model_scores": {
      "wav2vec2": 0.95,
      "acoustic": 0.89,
      "spectral": 0.94
    },
    "pitch_anomaly": true,
    "spectral_artifacts": true,
    "ensemble_agreement": "High"
  },
  "processing_time_ms": 1847,
  "created_at": "2026-01-26T22:30:00Z"
}
```

## 🧪 Testing

### Backend Tests

```bash
cd backend
./mvnw test
```

### AI Service Tests

```bash
cd ai-service
pytest tests/
```

### Frontend Tests

```bash
cd frontend
npm test
```

## 📦 Project Structure

```
echotruth-ai/
├── backend/                    # Spring Boot backend
│   ├── src/
│   │   ├── main/java/com/echotruth/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── service/
│   │   │   ├── repository/
│   │   │   ├── model/
│   │   │   └── security/
│   │   └── resources/
│   ├── pom.xml
│   └── Dockerfile
├── ai-service/                 # Python AI microservice
│   ├── app/
│   │   ├── models/
│   │   ├── services/
│   │   └── main.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/                   # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   └── services/
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

## 🔒 Security

- JWT-based authentication
- Password hashing with BCrypt
- Rate limiting on API endpoints
- CORS configuration
- SQL injection prevention (JPA/Hibernate)
- Input validation and sanitization

## 🎨 UI Pages

1. **Landing Page** - Product showcase and live demo
2. **Detection Dashboard** - Upload and analyze voices
3. **Detailed Analysis** - Spectrograms, graphs, AI insights
4. **Detection History** - Past analyses with export
5. **Developer API** - API keys and documentation
6. **Admin Panel** - System health and metrics

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, ShadCN UI, Tailwind CSS, Redux Toolkit |
| Backend | Spring Boot 3, Java 21, Spring Security, JPA |
| AI/ML | Python, PyTorch, FastAPI, Librosa, SHAP |
| Database | PostgreSQL 15 |
| Cache | Redis 7 |
| Containerization | Docker, Docker Compose |

## 📊 Performance Targets

- **Latency**: < 2 seconds for 10-second audio
- **Accuracy**: > 90% detection rate
- **Availability**: 99.9% uptime
- **Scalability**: Horizontal scaling support

## 🤝 Contributing

This is a hackathon/educational project. Contributions welcome!

## 📄 License

MIT License - see LICENSE file for details

## 👥 Team

Built for [Your Hackathon/Competition Name]

---

**EchoTruth AI** - Because authenticity matters. 🎙️✨
