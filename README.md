# Mobile Tracker

A real-time mobile location tracking application that enables you to monitor device locations with precision and ease.

## 🎯 Features

- **Real-time Location Tracking** – Monitor device locations in real-time with live updates
- **Device Details** – Display comprehensive device information including:
  - Device name and model
  - Operating System and version
  - GPS coordinates (latitude, longitude)
  - Altitude and accuracy
  - Speed and heading direction
  - Battery level and charging status
  - Signal strength and network type
  - Last location update timestamp
- **Responsive Design** – Works seamlessly on mobile and desktop devices
- **User-Friendly Interface** – Clean and intuitive UI for easy navigation
- **Location History** – Track and review location history over time
- **Multi-device Support** – Monitor multiple devices simultaneously
- **Lightweight** – Minimal dependencies for fast performance

## 📋 Prerequisites

Before you begin, ensure you have the following installed and configured:

### System Requirements
- **Node.js** – v14.x or higher
- **npm** – v6.x or higher (comes with Node.js)
- **Git** – v2.x or higher
- **Modern Web Browser** – Chrome v90+, Firefox v88+, Safari v14+, or Edge v90+

### API Keys & Configuration

#### Google Maps API
- **API Key** – Required for location mapping and visualization
  1. Go to [Google Cloud Console](https://console.cloud.google.com/)
  2. Create a new project
  3. Enable the following APIs:
     - Maps JavaScript API
     - Geolocation API
     - Geocoding API
  4. Create an API key (Restrictions: HTTP referrers)
  5. Copy your API key and save it for later

#### Geolocation Service (Optional)
- **IP Geolocation API Key** – For fallback location services
  1. Sign up at [IP Geolocation](https://ipgeolocation.io/)
  2. Copy your API key

### Development Tools
- **Visual Studio Code** (recommended) or any code editor
- **Live Server Extension** (for local testing)

## 🚀 Installation

1. Clone the repository:
```bash
git clone https://github.com/ramailamoloko22/Mobile-tracker-.git
cd Mobile-tracker-
```

2. Open the project in your preferred code editor:
```bash
code .
```

3. Install dependencies:
```bash
npm install
```

4. Create a `.env` file in the project root and add your API keys:
```env
GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
IP_GEOLOCATION_API_KEY=your_ip_geolocation_api_key_here
```

5. Start the application:
```bash
npm start
```

The application will open in your default browser at `http://localhost:8000`

## 💻 Usage

1. **Launch the Application**
   - Open the application in your web browser
   - Grant location permissions when prompted

2. **View Device Details**
   - Current GPS coordinates and accuracy
   - Device model and OS version
   - Battery level and network status
   - Speed and heading information

3. **Track Location**
   - View real-time location updates on the map
   - Monitor movement history
   - Set location alerts and boundaries

4. **Multi-device Tracking**
   - Add multiple devices to your tracking list
   - Switch between different devices
   - Compare locations side-by-side

### Example Usage
```javascript
// Initialize tracker
const tracker = new MobileTracker({
  apiKey: 'YOUR_GOOGLE_MAPS_API_KEY',
  updateInterval: 5000 // Update every 5 seconds
});

// Start tracking
tracker.startTracking();

// Get device details
const deviceInfo = tracker.getDeviceDetails();
console.log(deviceInfo);
```

## 📁 Project Structure

```
Mobile-tracker-/
├── index.html              # Main HTML file
├── styles/
│   └── style.css          # Main stylesheet
├── js/
│   ├── script.js          # Main application logic
│   ├── tracker.js         # Tracking functionality
│   └── device-details.js  # Device information handler
├── config/
│   └── config.example.js  # Configuration template
├── .env.example           # Environment variables template
├── package.json           # Project dependencies
└── README.md              # This file
```

## 🛠️ Technologies Used

- **HTML5** – Semantic markup
- **CSS3** – Responsive styling and animations
- **JavaScript (ES6+)** – Core application logic
- **Google Maps API** – Location mapping and visualization
- **Geolocation API** – Browser-based location services
- **IP Geolocation API** – Fallback location services
- **Leaflet.js** (optional) – Lightweight mapping library
- **Chart.js** (optional) – For visualizing location history

## ⚙️ Configuration

### Environment Variables
Create a `.env` file in your project root with the following variables:

```env
# Google Maps Configuration
GOOGLE_MAPS_API_KEY=your_api_key_here
GOOGLE_MAPS_REGION=US

# Geolocation Service
IP_GEOLOCATION_API_KEY=your_api_key_here
GEOLOCATION_TIMEOUT=10000

# Application Settings
UPDATE_INTERVAL=5000
MAP_ZOOM_LEVEL=13
ENABLE_LOCATION_HISTORY=true
MAX_HISTORY_ENTRIES=1000
```

### Configuration File
Edit `config/config.example.js` and rename to `config/config.js`:

```javascript
const CONFIG = {
  maps: {
    apiKey: process.env.GOOGLE_MAPS_API_KEY,
    defaultZoom: 13,
    mapType: 'roadmap'
  },
  tracking: {
    updateInterval: 5000,
    enableHistoryTracking: true,
    maxHistoryEntries: 1000
  },
  device: {
    showBatteryStatus: true,
    showNetworkInfo: true,
    showSignalStrength: true
  }
};
```

## 📋 API Documentation

### Tracker Methods

- `tracker.startTracking()` – Start real-time location tracking
- `tracker.stopTracking()` – Stop tracking
- `tracker.getDeviceDetails()` – Retrieve current device information
- `tracker.getLocationHistory()` – Get historical location data
- `tracker.setUpdateInterval(ms)` – Set tracking update frequency

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 📧 Contact & Support

For questions, issues, or suggestions, please contact:
- **Author:** ramailamoloko22
- **GitHub:** [ramailamoloko22](https://github.com/ramailamoloko22)
- **Email:** ramailamoloko@gmail.com

---

Feel free to open an issue or submit a pull request for improvements!
