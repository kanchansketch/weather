<div align="center">
 
# 🌦️ Weather App
 
### A Spring Boot weather dashboard backend with user accounts, saved locations, forecasts and history
 
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.5-6DB33F?logo=springboot&logoColor=white)
![H2](https://img.shields.io/badge/Database-H2-1021FF)
![WeatherAPI](https://img.shields.io/badge/Data-WeatherAPI.com-2B9BF4)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
 
[About](#-about) • [Features](#-features) • [Tech stack](#-tech-stack) • [Getting started](#-getting-started) • [API](#-api-endpoints) • [Roadmap](#-roadmap)
 
</div>
 
---
 
## 📖 About
 
A practice project that builds the backend of a weather dashboard. Users register, log in, save favourite locations and view current weather, forecasts and history, with data pulled from [WeatherAPI.com](https://www.weatherapi.com/) and stored locally.
 
The project also includes a full product brief (`Task.md`) covering a login/registration flow, a weather dashboard, an admin side and system monitoring, which guides the roadmap below.
 
---
 
## ✨ Features
 
- 🔐 **User registration and login** with BCrypt-hashed passwords and HTTP Basic authentication
- 👥 **User management:** list, view, update and delete users
- 📍 **Location search and saved locations** per user
- 🌡️ **Current weather:** temperature, wind speed, humidity, visibility, condition icon
- 📅 **Weather forecast** (high/low temperature per day)
- 🕓 **Weather history** lookup
- 🔄 **Sync endpoints** to fetch fresh data from the weather provider and save it
- 🗺️ **Map types** per user (for weather layers)
- 📊 **Monitoring records** for component load times
- 🩺 **Health endpoint** through Spring Actuator
- 🛢️ **H2 console** for local database inspection
- 🐳 **Docker** multi-stage build and **GitHub Actions** pipeline
 
---
 
## 🧰 Tech stack
 
| Layer | Technology |
|-------|-----------|
| Language | Java 21 |
| Framework | Spring Boot 4.0.5 (Web MVC, Data JPA, Security, Validation, Actuator) |
| Database | H2 (file-based) |
| Weather data | WeatherAPI.com (current, forecast, history) |
| Utilities | Lombok, Spring `RestTemplate` |
| Build | Maven (wrapper included) |
| CI/CD | GitHub Actions → Docker Hub |
 
---
 
## 📁 Project structure
 
```
weather/
├── src/main/java/in/reinventing/user_service/
│   ├── controller/     # Auth, User, Location, Weather, Forecast, MapType
│   ├── service/        # current/, forecast/, history/ providers + business services
│   ├── repository/     # Spring Data JPA repositories
│   ├── entity/         # infa/ (User, Location, MapType, Monitoring), business/ (CurrentWeather, WeatherForecast)
│   ├── config/         # Security, RestTemplate, UserDetailsService
│   ├── dto/ mapper/ util/ exception/
├── src/main/resources/
│   ├── application.yaml
│   └── static/         # sample weather JSON data
├── Task.md             # product requirements
├── request.http        # sample requests
├── Dockerfile
└── pom.xml
```
 
---
 
## 🚀 Getting started
 
### Prerequisites
- Java 21
- A free API key from [weatherapi.com](https://www.weatherapi.com/)
 
### 1. Clone
```bash
git clone https://github.com/kanchansketch/weather.git
cd weather
```
 
### 2. Set your API key
The key is read from the environment, so it is never committed:
 
```bash
# Linux / macOS
export WEATHER_API_KEY=your_key_here
 
# Windows (PowerShell)
$env:WEATHER_API_KEY="your_key_here"
```
 
### 3. Run
```bash
./mvnw spring-boot:run
```
 
The app starts on **http://localhost:8083/weather-app**
 
| Tool | URL |
|------|-----|
| Health check | `/weather-app/actuator/health` |
| H2 console | `/weather-app/h2-console` |
 
### 🐳 Run with Docker
```bash
docker build -t weather-app .
docker run -p 8083:8083 -e WEATHER_API_KEY=your_key_here -v weather-data:/app/data weather-app
```
 
---
 
## 🔌 API endpoints
 
All paths are prefixed with `/weather-app`. `/auth/**` is public; other routes need authentication.
 
| Area | Method & path | Description |
|------|---------------|-------------|
| Auth | `POST /auth/registration` | Register a new user |
| Users | `GET /users`, `GET /users/{id}` | List / fetch users |
| Users | `PUT /users/{id}`, `DELETE /users/{id}` | Update / delete a user |
| Location | `GET /location/search` | Search for a location |
| Current weather | `POST /current_weather/sync` | Fetch and store current weather |
| Current weather | `POST /current_weather/sync_history`, `GET /current_weather/history` | Sync and read history |
| Forecast | `POST /weather_forecast/sync` | Fetch and store forecast |
| Map types | `/map_type` | Manage weather map layers |
 
Sample requests are in [`request.http`](request.http).
 
---
 
## 🗺 Roadmap
 
Planned in [`Task.md`](Task.md):
 
- [ ] Login and registration UI
- [ ] Weather dashboard with 7-day forecast and condition icons
- [ ] Weather map with radar, satellite and temperature layers
- [ ] Weather alerts and notifications per saved location
- [ ] Admin panel: manage users, correct weather data, manage data sources
- [ ] System monitoring dashboard: response times and error logs
 
---
 
## 🤝 Contributing
 
1. Fork the repo
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit and push your changes
4. Open a Pull Request
 
---
 
## 👤 Author
 
**Kanchan**: [@kanchansketch](https://github.com/kanchansketch)
 
---
 
<div align="center">
 
⭐ Star this repo if you find it useful!
 
</div>
 
