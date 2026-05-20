# Weather API Python Project

![Python](https://img.shields.io/badge/Python-3.14-blue)
![API](https://img.shields.io/badge/API-WeatherAPI-green)
![Status](https://img.shields.io/badge/Status-Active-success)

A simple Python project that fetches real-time weather information using the WeatherAPI service.

---

## Features

### 1. Get Real-Time Weather

- Fetch weather using city name
- Display:
  - City Name
  - Country
  - Temperature
  

### 2. API Integration

- Uses WeatherAPI
- Sends HTTP requests using `requests` module
- Fetches live JSON weather data

### 3. Environment Variable Support

- Hide API key using `.env`
- Secure project configuration
- Prevent API key exposure on GitHub

### 4. Exception Handling

- Handle invalid city names
- Handle internet/API errors
- Prevent program crashes

---

## Technologies Used

- Python
- Requests Module
- Dotenv Module
- WeatherAPI

---

## Project Structure

```bash
Weather-API-Python/
│
├── main.py
├── .env
├── .gitignore
└── README.md