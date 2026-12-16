✈️ Indian Flight Price Prediction System

An end-to-end machine learning project that predicts domestic flight ticket prices in India. It includes a trained regression model, a FastAPI backend, a Streamlit frontend, Docker containerization, and deployment on AWS EC2.

🔗 Live Demo: https://tinyurl.com/prince-flight-app

📌 Problem Statement
Flight ticket prices change with airline, route, departure time, number of stops, class, and how early the ticket is booked. This project predicts the ticket price from these inputs so travellers can plan and compare better.

📊 Dataset
Source: Kaggle, Clean_Dataset.csv
Domain: Indian domestic flights (6 major cities)
Target: price
Features:
Feature	Description
airline	Airline name
flight	Flight code
source_city	Departure city
departure_time	Time slot of departure
stops	Number of stops
arrival_time	Time slot of arrival
destination_city	Arrival city
class	Economy / Business
duration	Total travel time (hours)
days_left	Days between booking and departure

🧠 Approach
EDA: price vs airline, class, stops, days_left, duration
Preprocessing: encoding categorical features, scaling, sklearn Pipeline
Modeling: trained and compared regression models (Linear Regression, Random Forest, XGBoost)
Evaluation: R², MAE, RMSE
Deployment: model served via FastAPI, UI in Streamlit, packaged with Docker, hosted on AWS EC2

📈 Results
Model	R²	MAE	RMSE
Linear Regression	add	add	add
Random Forest	add	add	add
XGBoost	add	add	add

🛠️ Tech Stack
Language: Python
ML / Data: Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn
Backend: FastAPI, Uvicorn
Frontend: Streamlit
DevOps: Docker, AWS EC2

📁 Project Structure
flight-price-prediction/
├── data/
│   └── Clean_Dataset.csv
├── notebooks/
│   └── eda_and_model.ipynb
├── backend/
│   ├── main.py            # FastAPI app
│   └── model.pkl          # Trained pipeline
├── frontend/
│   └── app.py             # Streamlit app
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md

🔮 Future Improvements
* Hyperparameter tuning and cross-validation
* Add CI/CD with GitHub Actions
*Add price trend charts in the UI
*Use a domain name with HTTPS

👤 Author

Prince Raj Yadav Aspiring Data Analyst / Business Analyst | Jaipur, India
