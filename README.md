# CPH-House-Price-Prediction
CPH House Price Prediction is a client–model–server web app that estimates Copenhagen housing prices. The client uses HTML/CSS/JS for user input and UI, the Flask server handles requests, and a regression model processes features to deliver fast, real-time price predictions.

**Overview**

The CPH House Price Prediction project is a complete client–model–server web application designed to estimate housing prices in Copenhagen using machine-learning regression techniques. The system provides an interactive user interface for entering property features, sends the data to a backend service, and returns a model-generated price prediction in real time.

This project demonstrates a practical end-to-end workflow that integrates a web-based client, a Flask-powered server, and a trained regression model.

**System Architecture**
**1. Client (HTML/CSS/JavaScript Web App)**

The client is a lightweight, responsive web application built using HTML, CSS, and JavaScript.
Key responsibilities include:

Displaying input fields for property attributes (e.g., size, location, number of rooms, condition).

Validating and packaging user input.

Sending requests to the server via AJAX / Fetch API.

Displaying the model’s predicted house price dynamically without reloading the page.

This layer provides an intuitive and user-friendly interface for interacting with the prediction model.

**2. Server (Flask Application)**

The backend is implemented using Flask, a Python micro-framework, responsible for:

Hosting endpoints that receive client requests.

Loading and managing the machine-learning regression model.

Preprocessing incoming data to match the model’s input format.

Returning prediction results as JSON.

Flask acts as the communication gateway between the client and the ML model, ensuring fast and reliable responses.

**3. Model (Regression Algorithm)**

At the core of the application is a trained regression model that predicts Copenhagen house prices.
Main components include:

Feature engineering and preprocessing (e.g., normalization, encoding).

A regression algorithm selected based on performance and interpretability.

A serialized model file (e.g., .pkl) loaded by the Flask server at runtime.

The model uses relationships in historical housing data to estimate market prices with high accuracy.

**Workflow**

The user enters property details through the client UI.

The client sends the data to the Flask server via a POST request.

The server processes the data and feeds it to the regression model.

The model computes the predicted price.

The server returns the result to the client.

The prediction is displayed immediately on the web page.

**Key Features**

Fully functional end-to-end web application.

Clean separation of client, server, and model logic.

Real-time house price prediction for Copenhagen.

Lightweight deployment-ready architecture.

Easily extendable for more advanced models or additional features.
