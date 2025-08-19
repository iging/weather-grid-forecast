# Weather Grid Forecast

A clean, easy-to-use weather app that shows current conditions and 5-day forecasts. Built with Next.js and React, it displays temperature, wind, humidity, UV index, and air quality. Features include an interactive map and dark/light mode. Works on all devices with a simple interface that's perfect for everyone.

## 🌟 Features

- **Real-time Weather Data**: Get current weather conditions for any location
- **5-Day Forecast**: Plan ahead with detailed 5-day weather predictions
- **Interactive Map**: Visualize weather patterns with an interactive map
- **Comprehensive Metrics**: View detailed weather information including:
  - Temperature (Current, Feels Like, Min/Max)
  - Wind Speed & Direction
  - Humidity Levels
  - UV Index
  - Air Quality Index (AQI)
  - Atmospheric Pressure
  - Visibility
  - Sunset/Sunrise Times
  - Population Data
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Dark/Light Mode**: Toggle between themes for comfortable viewing in any lighting condition
- **Search Functionality**: Quickly find weather for any city or location

## 🚀 Getting Started

### Prerequisites

- Node.js 18.0 or later
- npm or yarn
- OpenWeather API key (free tier available)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/iging/weather-grid-forecast.git
   cd weather-grid-forecast
   ```

2. Install dependencies:

   ```bash
   npm install
   # or
   yarn
   ```

3. Create a `.env.local` or `.env` file in the root directory and add your OpenWeather API key:

   ```
   OPENWEATHER_API_KEY=your_api_key_here
   ```

4. Run the development server:

   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## 🛠️ Built With

<div align="center">
  <img src="./public/icons/next.png" alt="Next.js" width="40" height="40"/>
  <img width="12" />
  <img src="./public/icons/react.png" alt="React" width="40" height="40"/>
  <img width="12" />
  <img src="./public/icons/ts.png" alt="TypeScript" width="40" height="40"/>
  <img width="12" />
  <img src="./public/icons/js.png" alt="JavaScript" width="40" height="40"/>
  <img width="12" />
  <img src="./public/icons/tailwind.png" alt="Tailwind CSS" width="40" height="40"/>
  <img width="12" />
  <img src="./public/icons/openweather.png" alt="OpenWeather" width="40" height="40"/>
  <img width="12" />
  <img src="./public/icons/shadcn.png" alt="shadcn/ui" width="40" height="40"/>
</div>

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Weather data provided by OpenWeather
- Icons by [Lucide](https://lucide.dev/)
- Built with [shadcn/ui](https://ui.shadcn.com/) components
- [Meteo-nix](https://github.com/DariusLukasukas/nextjs-weather-app) by Darius Lukasukas as an inspiration for modern weather app design and implementation
