# React Weather Application

## Overview

React Weather Application - Provides current weather data, 5 pre-set city forecasts, Celsius/Fahrenheit
options,GPS-based local weather, and global city search functionality. It also provides a variety of weather statistics.

## Project Structure

```text
ReactWeatherApp-master/
├── public/                 # Static assets and HTML template
├── src/
│   ├── components/
│   │   ├── Inputs.jsx
│   │   ├── TemperatureAndDetails.jsx
│   │   ├── TimeAndLocation.jsx
│   │   └── TopButtons.jsx
│   ├── services/
│   │   └── weatherService.js
│   ├── App.css
│   ├── App.js
│   ├── index.css
│   └── index.js
├── package.json
├── postcss.config.js
└── tailwind.config.js
```


## Installation Guide

#### 1. Clone the Repository
```
https://github.com/IKaramitsos/ReactWeatherApp.git
```
#### 2. Navigate to the Project Directory
```
cd ReactWeatherApp
```
#### 3. Navigate to weatherService.js and add your OpenWeatherMap API key
```
const API_KEY = '';
```
#### 4. Install Dependencies
```
npm install
```
#### 5. Run the Application
```
npm start
```

## Features

- **Current Weather**: Get real-time weather updates.
- **City Buttons**: Access weather forecasts for 5 selected cities.
- **Unit Conversion**: Easily switch between Celsius and Fahrenheit.
- **GPS Integration**: Retrieve your local weather forecast.
- **Global City Search**: Search and view weather data for any city worldwide.
- **Weather Details**: Discover weather details.

## Dependencies

- [React](https://reactjs.org/)
- [OpenWeatherMap API](https://openweathermap.org/api)
- [Tailwind CSS](https://tailwindcss.com/docs/guides/create-react-app)
- [Icons](https://iconscout.com/unicons)
- [Luxon](https://www.npmjs.com/package/luxon)
- [React-Toastify](https://www.npmjs.com/package/react-toastify)

## Screenshot

![Screenshot_1-removebg](https://github.com/IKaramitsos/ReactWeatherApp/assets/63364209/7ea1d502-14b0-4e0e-a271-e58faf4f9c2d)
