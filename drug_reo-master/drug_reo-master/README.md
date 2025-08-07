# Drug Effectiveness Prediction with XAI

A Django-based web application that predicts drug effectiveness using explainable AI (XAI) techniques.

## Features

- Drug effectiveness prediction based on patient characteristics, conditions, drugs, and symptoms
- Explainable AI (XAI) visualizations using SHAP values
- Interactive dashboard for monitoring predictions
- RESTful API for integrations
- Containerized deployment using Docker

## Tech Stack

- **Backend**: Django
- **ML Framework**: Scikit-learn, XGBoost
- **Explainability**: SHAP
- **Frontend**: Bootstrap
- **Containerization**: Docker
- **Database**: SQLite (development), PostgreSQL (production)

## Installation

### Development Environment

1. Clone the repository:
   ```
   git clone https://github.com/yourusername/drug_effectiveness_xai.git
   cd drug_effectiveness_xai
   ```

2. Create a virtual environment:
   ```
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

4. Run migrations:
   ```
   python manage.py migrate
   ```

5. Start the development server:
   ```
   python manage.py runserver
   ```

### Docker Deployment

1. Build and run with Docker Compose:
   ```
   docker-compose up -d
   ```

## Usage

### Web Interface

Visit http://localhost:8000 in your browser to access the web interface.

### API

Make predictions via the API:

```bash
curl -X POST \
  http://localhost:8000/predict/api/predict/ \
  -H 'Content-Type: application/json' \
  -d '{
    "age": "25-34",
    "gender": "Female",
    "condition": "Anxiety",
    "drugs": "Escitalopram, Propranolol",
    "symptoms": "Nervousness, Insomnia, Palpitations"
}'
```

## License

[MIT License](LICENSE)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.