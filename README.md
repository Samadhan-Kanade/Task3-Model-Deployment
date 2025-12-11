# ML Model Deployment - Task 3

## Project Overview
This project deploys an Iris flower classification model using Flask API and Docker containerization.

## Files Included
- `train_model.ipynb` - Jupyter notebook for training the model
- `model.pkl` - Trained Random Forest model
- `app.py` - Flask API application
- `requirements.txt` - Python dependencies
- `Dockerfile` - Docker configuration

## Setup Instructions

### Local Setup
1. Install dependencies:
pip install -r requirements.txt

text

2. Run the Flask API:
python app.py

text

3. API will be available at: `http://localhost:5000`

### Docker Setup
1. Build the Docker image:
docker build -t ml-model-api .

text

2. Run the container:
docker run -p 5000:5000 ml-model-api

text

## API Endpoints

### GET /
Returns welcome message

### POST /predict
Make predictions using the trained model.

**Request Example:**
{
"features": [5.1, 3.5, 1.4, 0.2]
}

text

**Response Example:**
{
"prediction": 0,
"status": "success"
}

text

## Testing the API
curl -X POST http://localhost:5000/predict -H "Content-Type: application/json" -d "{"features": [5.1, 3.5, 1.4, 0.2]}"

text

## Model Details
- **Algorithm:** Random Forest Classifier
- **Dataset:** Iris flower dataset
- **Accuracy:** ~100%
- **Features:** Sepal length, Sepal width, Petal length, Petal width
- **Classes:** 0 (Setosa), 1 (Versicolor), 2 (Virginica)