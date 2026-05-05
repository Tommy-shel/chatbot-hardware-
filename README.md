# 🤖 ESP32 AI Assistant using Gemini API

## 📌 Description

This project is an **ESP32-based AI assistant** that connects to WiFi and allows users to ask questions via the Serial Monitor. The ESP32 sends the query to the **Google Gemini API** and displays the AI-generated response back on the Serial Monitor.

It demonstrates how embedded systems can interact with modern AI APIs over HTTP.

---

## ⚙️ Components Used

* ESP32 Microcontroller
* WiFi Connection (Wokwi / Real Network)
* Serial Monitor (for input/output)

---

## 🔧 Features

* Connects ESP32 to WiFi
* Takes user input from Serial Monitor
* Sends HTTP POST request to Gemini API
* Parses JSON response using ArduinoJson
* Displays filtered AI response
* Removes special characters for clean output

---

## 🧠 How It Works

1. ESP32 connects to WiFi network
2. User enters a question in Serial Monitor
3. The question is sent to Gemini API via HTTPS request
4. API returns a JSON response
5. ESP32 extracts and filters the answer
6. Clean response is printed on Serial Monitor

---

## 🖼️ Circuit Diagram

> No external components required — only ESP32 is used.

(Add your circuit image here if needed)

---

## 🚀 How to Run

1. Open the project in Arduino IDE / PlatformIO
2. Install required libraries:

   * WiFi
   * HTTPClient
   * ArduinoJson
3. Replace:

   ```cpp
   const char* ssid = "YOUR_WIFI";
   const char* password = "YOUR_PASSWORD";
   ```
4. (Optional but recommended) Replace your Gemini API key:

   ```cpp
   const char* Gemini_Token = "YOUR_API_KEY";
   ```
5. Upload code to ESP32
6. Open Serial Monitor (115200 baud)
7. Type your question and press Enter

---

## 📦 Libraries Used

* WiFi.h
* HTTPClient.h
* ArduinoJson.h

---

## ⚠️ Important Notes

* Do NOT expose your API key publicly in GitHub
* Use environment variables or config files for security
* Ensure stable WiFi connection for API requests

---

## 📚 Skills Demonstrated

* Embedded C / Arduino Programming
* ESP32 WiFi Communication
* HTTP/HTTPS Requests
* JSON Parsing
* API Integration in Embedded Systems

---

## 💡 Future Improvements

* Add OLED display for output
* Voice input using microphone
* Mobile app integration
* Secure API key storage

---

## 👨‍💻 Author

Tommy-shel