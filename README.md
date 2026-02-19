# EComm FastAPI — E-Commerce REST API + Car Price Prediction ML API

A full-stack Python backend project built with **FastAPI** that includes two sub-projects:
1. **E-Commerce Product API** — A fully functional REST API for managing products with advanced filtering, validation, and CRUD operations.
2. **Car Price Prediction API** — A machine learning powered API that predicts the resale price of a used car, backed by a trained Random Forest model and a Streamlit frontend.

---

## Table of Contents
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Project 1 — E-Commerce API](#project-1--e-commerce-api)
  - [Features](#features)
  - [API Endpoints](#api-endpoints)
  - [Data Validation Highlights](#data-validation-highlights)
  - [How to Run](#how-to-run)
- [Project 2 — Car Price Prediction API](#project-2--car-price-prediction-api)
  - [Features](#features-1)
  - [API Endpoints](#api-endpoints-1)
  - [How to Train the Model](#how-to-train-the-model)
  - [How to Run](#how-to-run-1)
  - [Streamlit UI](#streamlit-ui)
- [What I Learned](#what-i-learned)

---

## Project Structure

```
EComm_FastAPI/
│
├── FastAPI/
│   └── fastapi-ecommerce/
│       ├── app/
│       │   ├── main.py              # FastAPI app — all route handlers
│       │   ├── schema/
│       │   │   └── product.py       # Pydantic models for request/response
│       │   ├── service/
│       │   │   └── products.py      # Business logic and JSON file operations
│       │   └── data/
│       │       └── products.json    # Local JSON database
│       └── requirements.txt
│
└── model/
    └── car-price-api/
        ├── main.py                  # FastAPI app for ML predictions
        ├── schema.py                # Pydantic input/output schemas
        ├── model.py                 # Model loading and inference logic
        ├── train.py                 # Script to train and save the model
        ├── streamlit_app.py         # Streamlit frontend for predictions
        ├── random_forest_model.pkl  # Saved trained model
        ├── feature_columns.pkl      # Saved feature column names
        ├── cardekho_data.csv        # Training dataset
        └── requirements.txt
```

---

## Tech Stack

| Technology | Usage |
|---|---|
| **FastAPI** | Web framework for building REST APIs |
| **Pydantic v2** | Request/response validation and serialization |
| **Uvicorn** | ASGI server to run FastAPI |
| **Python 3.12** | Core language |
| **Scikit-learn** | Random Forest Regressor for ML model |
| **Pandas** | Data preprocessing and feature engineering |
| **Joblib** | Saving and loading trained model artifacts |
| **Streamlit** | Interactive web UI for car price predictions |
| **python-dotenv** | Managing environment variables |

---

## Project 1 — E-Commerce API

### Features

- Full **CRUD** operations on products (Create, Read, Update, Delete)
- **Search** products by name (case-insensitive partial match)
- **Sort** products by price (ascending or descending)
- **Pagination** with `limit` and `offset` query parameters
- **Dependency Injection** using FastAPI's `Depends` system
- Rich **Pydantic v2** validation including:
  - Field-level validators (SKU format, seller email domain whitelist)
  - Model-level business rule validators (e.g., out-of-stock items cannot be active)
  - Computed fields (`final_price` after discount, `volume_cm3` from dimensions)
- Structured error responses with proper HTTP status codes
- JSON file-based persistent storage

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Health check / welcome route |
| `GET` | `/products` | List all products with search, sort, pagination |
| `GET` | `/products/{product_id}` | Get a single product by its UUID |
| `POST` | `/products` | Create a new product |
| `PUT` | `/products/{product_id}` | Update an existing product (partial update) |
| `DELETE` | `/products/{product_id}` | Delete a product by UUID |

#### Query Parameters for `GET /products`

| Parameter | Type | Description |
|---|---|---|
| `name` | string | Filter by product name (case-insensitive) |
| `sort_by_price` | bool | Enable price-based sorting |
| `order` | string | `asc` or `desc` (used with sort_by_price) |
| `limit` | int | Number of results to return (1–100, default 10) |
| `offset` | int | Skip N results for pagination (default 0) |

### Data Validation Highlights

The `Product` Pydantic model enforces strict rules:

- **SKU Format**: Must contain `-` and end with a 3-digit suffix (e.g., `XIAO-359GB-001`)
- **Seller Email**: Domain must be in an approved whitelist (e.g., `mistore.in`, `samsungindia.in`)
- **Business Rules**:
  - A product with `stock = 0` cannot have `is_active = true`
  - A product with a discount must have a rating greater than 0
- **Computed Fields** (auto-calculated, read-only):
  - `final_price`: `price × (1 - discount_percent / 100)`
  - `volume_cm3`: `length × width × height`

### How to Run

```bash
# Navigate to the project directory
cd FastAPI/fastapi-ecommerce

# Install dependencies
pip install -r requirements.txt

# Run the server
uvicorn app.main:app --reload
```

API will be available at: `http://127.0.0.1:8000`
Interactive docs (Swagger UI): `http://127.0.0.1:8000/docs`

---

## Project 2 — Car Price Prediction API

### Features

- Predicts the **resale/selling price** of a used car in Indian Rupees (lakhs)
- Trained on real-world car data from **CarDekho**
- Uses a **Random Forest Regressor** model with 500 estimators
- Input features include car name, year, present price, kilometers driven, fuel type, seller type, transmission, and number of previous owners
- **One-hot encoding** applied consistently at training and inference time to avoid feature mismatch
- FastAPI backend with **CORS middleware** enabled for cross-origin requests
- Deployed backend on **Render** with a **Streamlit** frontend

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Health check route |
| `POST` | `/predict` | Predict car resale price |

#### `POST /predict` — Request Body

```json
{
  "Car_Name": "swift",
  "Year": 2015,
  "Present_Price": 6.5,
  "Kms_Driven": 40000,
  "Fuel_Type": "Petrol",
  "Seller_Type": "Dealer",
  "Transmission": "Manual",
  "Owner": 0
}
```

#### `POST /predict` — Response

```json
{
  "prediction_price": 4.73
}
```

> Prices are in **Indian Rupees (lakhs)**.

### How to Train the Model

```bash
cd model/car-price-api

# Train the model and save artifacts
python train.py
```

This will generate `random_forest_model.pkl` and `feature_columns.pkl`.

### How to Run

```bash
cd model/car-price-api

# Install dependencies
pip install -r requirements.txt

# Run the FastAPI server
uvicorn main:app --reload
```

API will be available at: `http://127.0.0.1:8000`
Interactive docs: `http://127.0.0.1:8000/docs`

### Streamlit UI

The project includes an interactive Streamlit frontend that connects to the FastAPI backend and lets you fill in car details and see the predicted price instantly.

```bash
# Run the Streamlit app
streamlit run streamlit_app.py
```

The app connects to the deployed backend at `https://car-prediction-lpfl.onrender.com/predict` by default, or you can point it to your local server.

---

## What I Learned

- Designing production-ready REST APIs with **FastAPI** and **Pydantic v2**
- Writing advanced Pydantic validators: `@field_validator`, `@model_validator`, and `@computed_field`
- Implementing **dependency injection** with `Depends` in FastAPI
- Building **pagination**, **search**, and **sorting** logic for list endpoints
- Training a **Random Forest Regressor** with Scikit-learn and serving it via a REST API
- Handling **feature alignment** between training and inference using saved column artifacts
- Integrating a **Streamlit UI** with a FastAPI backend
- Working with **environment variables**, **UUID path parameters**, and **proper HTTP status codes**
