# 🌤️ Weather App (OpenWeatherMap API)

A simple and responsive **Weather App** built using **HTML, CSS, and JavaScript**.  
It uses the **OpenWeatherMap API** to fetch real-time weather data for any city worldwide.

---

## 🚀 Features

- Search weather by city name
- Real-time weather data using OpenWeatherMap API
- Displays:
  - Temperature 🌡️
  - Weather condition 🌦️
  - Humidity 💧
  - Wind speed 🌬️
- Dynamic weather icons
- Responsive design for all devices
- Clean and simple UI

---

## 🛠️ Tech Stack

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- OpenWeatherMap API

---

## 📁 Project Structure

```

weather-app/
│── index.html
│── style.css
│── script.js
│── images/
│   ├── screenshot1.png
│   ├── screenshot2.png
│── README.md

````id="structure02"

---

## 🖼️ Screenshots

### Home Page
![Home Page](images/screenshot1.png)

### Weather Display
![Weather Display](images/screenshot2.png)

---

## 🌐 API Used

This project uses the **OpenWeatherMap API**.

🔗 Website: https://openweathermap.org/

### How it works:
- User enters city name
- App sends request to OpenWeatherMap API
- API returns weather data in JSON format
- JavaScript updates UI with live data

---

## 🔑 API Key Setup

To run this project, you need an API key:

1. Sign up at OpenWeatherMap
2. Get your API key
3. Add it inside `script.js`:

```javascript id="apiKeyWeather"
const apiKey = "YOUR_API_KEY_HERE";
````

---

## ▶️ How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/weather-app.git
   ```

2. Navigate to project folder:

   ```bash
   cd weather-app
   ```

3. Open `index.html` in your browser.

---

## 💡 How It Works

1. User enters a city name
2. JavaScript sends API request:

   ```javascript
   https://api.openweathermap.org/data/2.5/weather?q={city}&appid={API_KEY}
   ```
3. API returns weather data
4. Data is displayed dynamically on screen

---

## 🎯 Future Improvements

* 5-day weather forecast
* Auto-detect location (GPS)
* Dark/light mode toggle
* Weather animations (rain, clouds, sun)
* Save recent searched cities

---

## ⚠️ Note

Make sure to keep your API key private and do not expose it in public repositories.

---

## 👨‍💻 Author

Built with ❤️ using HTML, CSS, and JavaScript.

---

## 📜 License

This project is open-source and free to use.

