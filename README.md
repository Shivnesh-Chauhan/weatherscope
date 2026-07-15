#  WeatherScope

A clean, responsive weather search app built with React and Material UI. Enter any city name to get real-time weather data — temperature, humidity, min/max temps, and current conditions — powered by the OpenWeatherMap API.


## Features
-  Search weather by city name
-  Displays temperature, feels-like, min/max, and humidity
-  Graceful error handling for invalid city names
-  Dynamic background imagery based on weather conditions (hot/cold/rainy)
-  Responsive UI built with Material UI components

## Tech Stack
- **React** (Vite)
- **Material UI (MUI)** — TextField, Button, Card components
- **OpenWeatherMap API** — live weather data
- **JavaScript (ES6+)** — async/await, fetch API

## How It Works
1. User enters a city name in a controlled MUI `TextField`
2. On submit, an async fetch call hits the OpenWeatherMap API
3. Response data is parsed and passed up to the parent component via props
4. Weather details render in a Material UI `Card`, with error handling for invalid city names

## Getting Started

### Prerequisites
- Node.js installed
- A free API key from [OpenWeatherMap](https://openweathermap.org/api)

### Installation
\`\`\`bash
git clone https://github.com/Shivnesh-Chauhan/weatherscope.git
cd weatherscope
npm install
\`\`\`

### Environment Setup
Create a \`.env\` file in the root directory:
\`\`\`
VITE_API_KEY=your_openweathermap_api_key_here


### Run Locally
\``bash
npm run dev
\`\`\`

## Author
**Shivnesh Chauhan**
[GitHub](https://github.com/Shivnesh-Chauhan)