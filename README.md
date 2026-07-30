
# 🏥 Delhi NCR Smart Hospital Bed Tracker

## Real-Time Hospital Bed Availability, Emergency Healthcare Locator & Citizen Support Platform

<p align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge\&logo=tailwindcss\&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)
![Google Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-34A853?style=for-the-badge\&logo=google)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20First-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

</p>

---

# 🌍 Overview

**Delhi NCR Smart Hospital Bed Tracker** is a modern web-based emergency healthcare platform designed to help citizens quickly locate hospitals with available ICU beds across Delhi NCR.

The platform provides real-time hospital information, intelligent search capabilities, multilingual support, emergency contact options, navigation assistance, and accessibility features through a clean and responsive interface.

Built entirely with modern frontend technologies, the application offers an intuitive experience for citizens, healthcare workers, emergency responders, and public authorities.

Whether someone needs immediate medical assistance or wants to locate the nearest available hospital, this platform significantly reduces the time required to access critical healthcare information.

---

# 🎯 Vision

During medical emergencies, every second matters.

Finding an available hospital with vacant ICU beds is often stressful and time-consuming.

This project aims to simplify emergency healthcare access by providing:

* 🏥 Live Hospital Directory
* 🛏 ICU Bed Availability
* 📍 Nearest Hospital Recommendation
* 📞 One-Tap Emergency Calling
* 🗺 Instant Navigation
* 🌐 Multilingual Support
* ♿ Accessibility for Everyone

The goal is to make emergency healthcare information faster, smarter, and more accessible.

---

# ✨ Features

## 🏥 Live Hospital Directory

Browse hospitals across Delhi NCR with detailed information including:

* Hospital Name
* District
* Hospital Type
* Medical Speciality
* Contact Number
* ICU Bed Availability
* Verification Status

---

## 🛏 Live ICU Bed Availability

Instantly view:

* Total ICU Beds
* Vacant ICU Beds
* Availability Status

Color-coded availability indicators help users quickly identify hospitals with available beds.

---

## 🔍 Smart Search

Powerful live search allows users to search hospitals by name.

Features include:

* Instant Search
* Partial Matching
* Dynamic Filtering

---

## 🎤 Voice Search

Search hospitals using voice commands.

Supports:

* English
* Hindi

Powered by the browser's Speech Recognition API.

---

## 📍 Intelligent Nearest Hospital Finder

Using the browser's Geolocation API, the application recommends the nearest hospital with available ICU beds.

Includes:

* Distance Calculation
* Smart Recommendation
* One-Click Navigation

---

## 🏛 Advanced Filters

Filter hospitals based on:

* District
* Medical Speciality
* Hospital Type

This helps users quickly narrow down relevant healthcare facilities.

---

## 🚑 Emergency SOS

Floating emergency button instantly dials:

```
102
```

Providing immediate access to emergency ambulance services.

---

## 🗺 Google Maps Navigation

Navigate directly to the selected hospital using Google Maps with a single click.

---

## 📤 WhatsApp Sharing

Share hospital details instantly with family members or caregivers.

Shared information includes:

* Hospital Name
* Bed Availability
* Contact Number
* Google Maps Location

---

## 🚖 Ride Booking

Integrated ride-booking support through Uber Deep Links enables users to quickly arrange transportation during emergencies.

---

## 🌍 Bilingual Support

Users can instantly switch between:

* 🇬🇧 English
* 🇮🇳 हिन्दी

The interface dynamically updates without page refresh.

---

## ♿ Accessibility

Designed to be inclusive for all users.

Features include:

* High Contrast Mode
* Large Buttons
* Responsive Layout
* Keyboard Friendly Navigation
* Mobile Optimization

---

# 🏗 System Architecture

```text
                    Citizen
                       │
                       ▼
         HTML + Tailwind CSS Dashboard
                       │
                JavaScript Engine
                       │
                       ▼
        Google Apps Script REST API
                       │
                       ▼
       Google Sheets Hospital Database
                       │
                       ▼
      Real-Time Hospital Information
                       │
                       ▼
     Interactive Healthcare Dashboard
```

---

# 📂 Project Structure

```text
yugalshivaji-hospitals/
│
└── index.html
```

---

# 🛠 Technology Stack

## Frontend

* HTML5
* Tailwind CSS
* JavaScript (ES6)
* Lucide Icons
* Google Fonts

---

## APIs & Services

* Google Apps Script API
* Google Sheets
* Browser Geolocation API
* Web Speech API
* Google Maps
* WhatsApp Share API
* Uber Deep Linking

---

# 📊 Dashboard Components

The dashboard provides real-time healthcare insights through multiple interactive components.

### Statistics Cards

Displays:

* Total Hospitals
* Total Vacant ICU Beds
* Last Updated Time

---

### Hospital Search

Instant search with dynamic filtering.

---

### Hospital Filters

* District
* Speciality
* Hospital Type

---

### Recommendation Section

Automatically recommends the nearest hospital with available ICU beds.

---

### Hospital Cards

Each card contains:

* Hospital Name
* Government / Private Badge
* District
* ICU Capacity
* Vacant Beds
* Contact Number
* Government Schemes
* Verification Badge

Quick Actions:

* 📞 Call
* 🗺 Directions
* 📤 Share
* 🚖 Ride

---

# 🔄 Application Workflow

```text
User Opens Website
        │
        ▼
Fetch Live Hospital Data
        │
        ▼
Load Dashboard
        │
        ▼
Search or Filter Hospitals
        │
        ▼
Display Matching Hospitals
        │
        ▼
Call • Navigate • Share • Book Ride
```

---

# 🌐 Data Source

Hospital information is retrieved through a Google Apps Script API connected to a centralized Google Sheets database.

Available information includes:

* Hospital Name
* District
* Speciality
* Contact Number
* ICU Bed Capacity
* Vacant ICU Beds
* Coordinates
* Navigation Links

---

# 📱 Mobile First Design

The application is fully optimized for:

* Android
* iPhone
* Tablets
* Desktop Browsers

Responsive layouts ensure seamless usability across all devices.

---

# ⚙ Installation

## Clone Repository

```bash
git clone https://github.com/YugalOfficial/yugalshivaji-hospitals.git

cd yugalshivaji-hospitals
```

---

## Run Locally

Simply open:

```
index.html
```

Or start a local server:

```bash
python -m http.server
```

Visit:

```
http://localhost:8000
```

---

# 🚀 Deployment

The project is completely frontend-based and can be deployed easily on:

* GitHub Pages
* Netlify
* Vercel
* Firebase Hosting
* Cloudflare Pages

No backend server configuration is required.

---

# 🔒 Error Handling

The application gracefully manages:

* Network Failures
* API Connection Errors
* Empty Search Results
* Invalid Hospital Data
* Browser Geolocation Denial
* Unsupported Voice Search
* Missing Internet Connectivity

Users receive informative messages to ensure a smooth experience.

---

# 🌟 Future Enhancements

* 🗺 Interactive GIS Hospital Maps
* 🚑 Live Ambulance Tracking
* 🛏 General Bed Availability
* 🩸 Blood Bank Finder
* 💊 Nearby Pharmacy Locator
* 👨‍⚕ Doctor Availability
* 📅 Appointment Booking
* 🤖 AI Hospital Recommendation Engine
* 📊 Healthcare Analytics Dashboard
* 📱 Progressive Web App (PWA)
* 🔔 Emergency Notifications
* 🌍 Multi-City Expansion

---

# 💡 Project Highlights

* 🏥 Live Hospital Bed Tracking
* 🛏 ICU Bed Availability Dashboard
* 📍 Nearest Hospital Recommendation
* 🎤 Voice Search Support
* 🌍 English & Hindi Interface
* ♿ Accessibility Features
* 📱 Fully Responsive Design
* ☁ Google Apps Script Integration
* 🗺 Google Maps Navigation
* 📞 Emergency SOS Calling
* 📤 WhatsApp Sharing
* 🚖 Ride Booking Integration

---

# 🤝 Contributing

Contributions are welcome and greatly appreciated.

1. Fork the repository.

2. Create a feature branch.

```bash
git checkout -b feature/NewFeature
```

3. Commit your changes.

```bash
git commit -m "Add New Feature"
```

4. Push your branch.

```bash
git push origin feature/NewFeature
```

5. Submit a Pull Request.

---

# 📜 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project with appropriate attribution.

---

# 👨‍💻 Author

# **Yugal**

**AI Developer • Full Stack Developer • Software Engineer**

Passionate about building AI-powered applications, smart public-service platforms, and scalable web solutions that create meaningful real-world impact through technology.

---

# 🙏 Acknowledgements

Special thanks to the technologies and services that power this project:

* Google Apps Script
* Google Sheets
* Tailwind CSS
* Lucide Icons
* Google Fonts
* Google Maps
* Web Speech API
* Browser Geolocation API

---

# ⭐ Support the Project

If you found this project useful, please consider giving it a **⭐ Star** on GitHub.

Your support motivates the development of more innovative open-source applications focused on healthcare, artificial intelligence, and digital public services.

---

<p align="center">

## ❤️ Empowering Emergency Healthcare Through Technology

### Built with dedication and innovation by **Yugal**

**"Technology saves time. In emergencies, time saves lives."**

</p>
