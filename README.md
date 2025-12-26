# Financial News Entity Extraction

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![spaCy](https://img.shields.io/badge/spaCy-3.5+-09a3d5.svg)](https://spacy.io)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688.svg)](https://fastapi.tiangolo.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A sophisticated AI-powered web application for extracting and analyzing named entities from financial news articles. Built with state-of-the-art NLP technology using spaCy's custom Named Entity Recognition (NER) model, this tool identifies key financial entities such as organizations, monetary values, dates, and market-specific terminology.

## 🌟 Features

- **Real-time Entity Extraction**: Instantly identify and classify entities in financial text
- **Custom Financial NER Model**: Trained specifically for financial domain terminology
- **Interactive Web Interface**: Modern, responsive UI with real-time visualization
- **RESTful API**: FastAPI-powered backend for seamless integration
- **Entity Highlighting**: Visual representation of detected entities with color-coded labels
- **Multiple Entity Types**: Support for organizations, monetary values, dates, persons, locations, and more
- **Cross-Origin Support**: CORS-enabled API for flexible frontend deployment

## 🏗️ Architecture

```
Financial-News-Entity-Extraction/
├── backend/                    # FastAPI server
│   ├── main.py                # API endpoints and model serving
│   ├── requirements.txt       # Python dependencies
│   └── README.md             # Backend documentation
├── frontend/                  # Web interface
│   ├── index.html            # Main HTML page
│   ├── script.js             # Frontend logic
│   ├── style.css             # Styling
│   └── images/               # UI assets
├── financial_ner_model/       # Trained spaCy NER model
│   ├── config.cfg            # Model configuration
│   ├── meta.json             # Model metadata
│   └── [model components]    # NER, tokenizer, etc.
└── README.md                 # Project documentation
```

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Paddu909/Financial-News-Entity-Extraction.git
   cd Financial-News-Entity-Extraction
   ```

2. **Set up a virtual environment** (recommended)
   ```bash
   python -m venv venv
   
   # On Windows
   .\venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r backend/requirements.txt
   ```

4. **Download required spaCy model**
   ```bash
   python -m spacy download en_core_web_md
   ```

### Running the Application

1. **Start the backend server**
   ```bash
   cd backend
   uvicorn main:app --host 0.0.0.0 --port 8000 --reload
   ```
   
   The API will be available at `http://localhost:8000`
   - API Documentation: `http://localhost:8000/docs`
   - Alternative Docs: `http://localhost:8000/redoc`

2. **Launch the frontend**
   
   Open `frontend/index.html` in your web browser, or serve it using a local server:
   ```bash
   # Using Python's built-in server
   cd frontend
   python -m http.server 3000
   ```
   
   Access the application at `http://localhost:3000`

## 📡 API Endpoints

### Health Check
```http
GET /health
```
Returns the API health status.

**Response:**
```json
{
  "status": "ok",
  "model_loaded": true
}
```

### Get Available Labels
```http
GET /labels
```
Returns all entity labels supported by the model.

**Response:**
```json
{
  "labels": ["ORG", "MONEY", "DATE", "PERSON", "GPE", ...]
}
```

### Predict Entities
```http
POST /predict
```
Extracts entities from the provided text.

**Request Body:**
```json
{
  "text": "Apple announced a $50 million acquisition of a startup in San Francisco."
}
```

**Response:**
```json
{
  "entities": [
    {
      "text": "Apple",
      "label": "ORG",
      "start": 0,
      "end": 5
    },
    {
      "text": "$50 million",
      "label": "MONEY",
      "start": 18,
      "end": 29
    },
    {
      "text": "San Francisco",
      "label": "GPE",
      "start": 56,
      "end": 69
    }
  ]
}
```

### Reload Model
```http
POST /reload
```
Reloads the NER model from disk (development only).

## 🎯 Use Cases

- **Financial News Analysis**: Extract key entities from financial articles and reports
- **Market Research**: Identify companies, monetary values, and dates in market data
- **Compliance Monitoring**: Detect relevant entities in regulatory documents
- **Investment Analysis**: Extract entities from earnings reports and analyst notes
- **Automated Tagging**: Categorize and tag financial content automatically

## 🛠️ Technology Stack

### Backend
- **FastAPI**: Modern, high-performance web framework
- **spaCy**: Industrial-strength NLP library
- **Uvicorn**: Lightning-fast ASGI server
- **Pydantic**: Data validation using Python type annotations

### Frontend
- **HTML5/CSS3**: Modern web standards
- **Vanilla JavaScript**: Lightweight, no-framework approach
- **Bootstrap Icons**: Professional icon library
- **Google Fonts**: Typography (Inter, Poppins)

### Machine Learning
- **Custom NER Model**: Trained on financial domain text
- **spaCy Pipeline**: Complete NLP processing pipeline
- **Entity Recognition**: Multi-class classification

## 📊 Supported Entity Types

| Label | Description | Example |
|-------|-------------|---------|
| `ORG` | Organizations, companies | Apple Inc., Goldman Sachs |
| `MONEY` | Monetary values | $50 million, €100K |
| `DATE` | Dates and time periods | Q3 2024, January 15 |
| `PERSON` | People's names | Elon Musk, Janet Yellen |
| `GPE` | Geopolitical entities | New York, United States |
| `PRODUCT` | Products and services | iPhone, Tesla Model 3 |
| `PERCENT` | Percentages | 15%, 2.5 percent |
| `CARDINAL` | Numbers | 100, three million |

## 🔧 Development

### Project Structure

- **Backend**: RESTful API built with FastAPI, serving the spaCy model
- **Frontend**: Single-page application with real-time entity visualization
- **Model**: Custom-trained spaCy NER model for financial text

### Running in Development Mode

```bash
# Backend with auto-reload
uvicorn backend.main:app --reload --port 8000

# Frontend (any static server)
python -m http.server 3000 --directory frontend
```

### Testing the API

Using curl:
```bash
curl -X POST "http://localhost:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{"text": "Microsoft announced quarterly earnings of $2.5 billion."}'
```

Using Python:
```python
import requests

response = requests.post(
    "http://localhost:8000/predict",
    json={"text": "Tesla stock rose 5% after Elon Musk's announcement."}
)
print(response.json())
```

## 📝 Configuration

### Model Configuration

The NER model configuration is stored in `financial_ner_model/config.cfg`. Key components:
- **tok2vec**: Token-to-vector transformation
- **ner**: Named Entity Recognition pipeline
- **tagger**: Part-of-speech tagging
- **parser**: Dependency parsing

### Backend Configuration

Modify `backend/main.py` to customize:
- CORS settings
- Model path
- API metadata
- Logging configuration

## 🚀 Deployment

### Production Considerations

1. **Backend Deployment**
   ```bash
   # Remove --reload flag
   uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 4
   ```

2. **Docker Deployment**
   ```dockerfile
   FROM python:3.9-slim
   WORKDIR /app
   COPY backend/requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   RUN python -m spacy download en_core_web_md
   COPY . .
   CMD ["uvicorn", "backend.main:app", "--host", "0.0.0.0", "--port", "8000"]
   ```

3. **Frontend Deployment**
   - Deploy to static hosting (Netlify, Vercel, GitHub Pages)
   - Update API endpoint in `script.js` to production URL
   - Configure CORS on backend for production domain

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.



## 🙏 Acknowledgments

- [spaCy](https://spacy.io/) for the excellent NLP framework
- [FastAPI](https://fastapi.tiangolo.com/) for the modern web framework
- The open-source community for continuous inspiration

## 📧 Support

For questions, issues, or feature requests, please open an issue on the [GitHub repository](https://github.com/Paddu909/Financial-News-Entity-Extraction/issues).

---

<div align="center">
  <strong>Built with ❤️ for the Financial NLP Community</strong>
</div>
