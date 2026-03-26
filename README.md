#  Modern Weather App

A sleek, responsive weather dashboard built with **HTML5, CSS3, and Vanilla JavaScript**. This app fetches real-time data from the [WeatherAPI](https://www.weatherapi.com/).

##  Features
- Real-time temperature and weather conditions.
- Search by city name.
- **Glassmorphism UI** for a premium, modern aesthetic.
- **Security First:** API keys are protected using a local configuration file.

## Installation & Setup
To run this project locally, you will need your own API key.

1. Clone the repository:
   `git clone https://github.com/AliHamza-codes/my-weather-app.git`

2. Create a file named `config.js` in the root directory.
3. Add your API key inside `config.js`:
   ```javascript
   const CONFIG = {
       API_KEY: "YOUR_FREE_WEATHER_API_KEY_HERE"
   };
