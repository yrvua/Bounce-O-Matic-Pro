# 🏓 Bounce-O-Matic Pro
### Distributed IoT Ping-Pong Toss Challenge with Intelligent System Integration

Bounce-O-Matic Pro is an IoT-based ping-pong toss challenge system integrated with intelligent system features. It uses an ESP32 microcontroller and multiple sensors to detect successful shots, calculate scores, and monitor game activities in real time.

The system also provides a web-based dashboard for displaying game results, tracking player performance, analyzing gameplay data, and generating recommendations based on recorded game information.

This project demonstrates how Internet of Things (IoT) technology and Intelligent Systems can work together to create an interactive and data-driven gaming experience.

---

## 📌 Project Overview

Bounce-O-Matic Pro consists of three major components:

- **IoT Hardware:** Uses an ESP32 and infrared sensors to detect ping-pong ball entries into the target cups.
- **Web Application:** Displays real-time scores, game status, player information, and gameplay history.
- **Intelligent System:** Processes game data, analyzes player performance, and provides insights and recommendations.

The system is designed to make score tracking automatic, reduce manual recording, and provide meaningful information about gameplay performance.

## ✨ Features

### 1. Game Management
- Player name input without requiring account registration.
- 60-second game timer.
- Automatic game session management.
- Automatic recording of completed game results.

### 2. Automated Scoring
- Six target cups with different point values.
- Automatic score detection through IR sensors.
- Real-time score updates.

### 3. Real-Time Dashboard
- Live game status monitoring.
- Current player and score display.
- Game statistics and performance summaries.
- Visual representation of gameplay data.

### 4. Intelligent System Features
- Game performance analysis.
- Identification of player scoring patterns.
- Data-driven recommendations.
- Gameplay history and analytical insights.

### 5. Game History and Analytics
- Recorded game sessions.
- Player performance tracking.
- Historical score comparisons.
- Graphical presentation of game statistics.

## 🎯 Scoring System

The system uses six target cups with the following point values:

| Target Cup | Points |
|---|---:|
| Cup 1 | 10 |
| Cup 2 | 20 |
| Cup 3 | 30 |
| Cup 4 | 40 |
| Cup 5 | 50 |
| Cup 6 | 100 |

The ESP32 detects successful shots through the connected sensors and sends the corresponding game information to the web application.

## 🛠️ Technologies Used

### Hardware
- ESP32 DevKit
- Infrared (IR) Sensors
- LEDs
- Active Buzzer
- Ping-pong balls and target cups

### Software and Development Tools

| Technology | Purpose |
|---|---|
| React | Frontend development |
| TypeScript | Type-safe application development |
| Vite | Development server and build tool |
| Tailwind CSS | User interface styling |
| Recharts | Data visualization |
| Lucide React | Interface icons |
| Node.js | Backend environment |
| Python | Intelligent system / ML services |
| ESP32 | Hardware controller |
| HTTP REST API | Communication between ESP32 and application |

## 🏗️ System Architecture

The system follows a distributed architecture in which the hardware, web application, and intelligent system services work together.

1. **Input Detection:** IR sensors detect whether a ping-pong ball enters a target cup.
2. **Data Processing:** The ESP32 processes sensor signals and determines the corresponding score.
3. **Data Transmission:** The ESP32 communicates game information through Wi-Fi using HTTP requests.
4. **Web Application:** The frontend receives and displays the updated game information.
5. **Intelligent Analysis:** Recorded gameplay data is processed to generate performance insights and recommendations.
6. **Data Recording:** Game results are stored for future reference and analysis.

## 📂 Project Structure

```text
Bounce-O-Matic-Pro/
│
├── backend/
│   └── Backend source files
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
├── ml-service/
│   └── Machine learning source files
│
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed the following:

- Node.js and npm
- Python
- Git
- Arduino IDE or a compatible ESP32 development environment
- ESP32 board and required hardware components

### 1. Clone the Repository

```bash
git clone https://github.com/yrvua/Bounce-O-Matic-Pro.git
```

Navigate to the project directory:

```bash
cd Bounce-O-Matic-Pro
```

### 2. Set Up the Frontend

Navigate to the frontend folder:

```bash
cd frontend
```

Install the required dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local development URL provided by Vite, usually:

```text
http://localhost:5173
```

### 3. Configure the ESP32

1. Open the ESP32 firmware project in Arduino IDE.
2. Select the appropriate ESP32 board.
3. Configure the Wi-Fi credentials.
4. Configure the ESP32 server or API address.
5. Upload the firmware to the ESP32.
6. Ensure that the ESP32 and the computer running the web application are connected to the same network.

### 4. Configure the Intelligent System Services

The backend and ML service setup instructions, including their dependencies, environment variables, and startup commands, will be added once the final configurations are confirmed.

## 🔌 ESP32 Pin Configuration

| Component | ESP32 GPIO |
|---|---:|
| IR Sensor 1 | 13 |
| IR Sensor 2 | 14 |
| IR Sensor 3 | 16 |
| IR Sensor 4 | 17 |
| IR Sensor 5 | 18 |
| IR Sensor 6 | 19 |
| LED 1 | 23 |
| LED 2 | 25 |
| LED 3 | 26 |
| LED 4 | 27 |
| LED 5 | 32 |
| LED 6 | 33 |
| Active Buzzer | 21 |


## 🔗 ESP32 API Endpoints

The web application communicates with the ESP32 through HTTP REST API requests.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/state` | Retrieves the current ESP32 and game state. |
| POST | `/api/reset` | Resets the current hardware game state. |

**Default ESP32 Address:**

```text
http://192.168.1.100
```

The address may need to be changed depending on the network configuration.

## 🎮 How to Use

1. Power on the Bounce-O-Matic Pro hardware.
2. Connect the ESP32 to the configured Wi-Fi network.
3. Open the web application.
4. Enter the player's name.
5. Start the game.
6. Bounce the ping-pong balls toward the target cups.
7. Monitor scores and game progress through the dashboard.
8. Once the timer ends, review the recorded results and available performance insights.

## 🎓 Project Information

**Project Name:** Bounce-O-Matic Pro: Distributed IoT Ping-Pong Toss Challenge

**Project Type:** Academic Project

**Field:** Intelligent Systems and Internet of Things (IoT)

**Development:** Group Project

**Institution:** Cavite State University – Bacoor City Campus

**Program:** Bachelor of Science in Computer Science

---
