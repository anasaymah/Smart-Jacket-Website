<p align="center"><img src="brand/SafeVest-IoT-logo-light.png" alt="Safe Vest-IoT" width="420"></p>

# Safe Vest-IoT — Smart Safety Vest website

<p align="center"><a href="https://anasaymah.github.io/Smart-Jacket-Website/"><b>🌐 Open the live website → anasaymah.github.io/Smart-Jacket-Website</b></a></p>

Marketing website for **Safe Vest-IoT** (*Design and Implementation of an IoT Smart Safety Vest*), a graduation project from the Faculty of Engineering, Horus University — Electronics & Communications.

The vest monitors a worker's heart rate, SpO2, body temperature, gas levels, falls and GPS location, and sends live readings and alerts to a supervisor dashboard and a worker mobile app.

![Safe Vest-IoT](assets/hero.jpg)

## Features of the site

- Arabic and English, with a one-tap language switch (RTL / LTR)
- Light and dark mode
- Apple-style scroll animations, parallax and animated gradients
- Live-looking dashboard and mobile-app mockups, built in code
- Background night-jazz piano music generated in the browser, with a stop button
- Company contact form that sends requests straight to email (via [FormSubmit](https://formsubmit.co))
- Works on phones, tablets and desktops

## Project structure

```
index.html      the whole website (HTML, CSS and JavaScript in one file)
assets/         website images and icon
brand/          logo files (SVG and PNG, light and dark)
```

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy

Any static host works:

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root
- **Netlify:** drag the folder onto app.netlify.com/drop
- **Firebase Hosting:** use a separate site from the dashboard so it is not overwritten

## Contact form

Requests go to `1221620@horus.edu.eg`. The first time the form is used, FormSubmit sends an activation email to that address; click **Activate** once and every later request arrives automatically.

## Hardware

ESP32 · MAX30102 · MAX30205 · MQ-135 · MPU-6050 · NEO-6M GPS · BMP280 · HC-SR04 · MFRC522 RFID · LiPo 1500 mAh 3.7 V · Firebase Realtime Database

---

Faculty of Engineering, Horus University — Electronics & Communications
