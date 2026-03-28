# AKILI — Epidemic Tracker

AKILI is an AI-powered Rapid Diagnostic Test (RDT) analysis and real-time epidemic outbreak mapping platform designed for field health workers in Rwanda. This project was finalized as a high-performance offline web application for a HealthTech Hackathon.

## Features

- **RDT Scanner Module:** Upload Rapid Diagnostic Test photos, select the suspected pathogen (Malaria, Cholera, Typhoid), and run a simulated AI Vision analysis.
- **Spatial Dashboard:** Real-time interactive map (powered by Leaflet.js with CartoDB Dark Matter tiles) displaying active outbreak zones, historical case data, and live case logging in Kigali.
- **AKILI Live Agent:** A floating, personalized AI chat assistant providing mock tele-consultation routing, feedback submission, and authority alerts tailored for field workers (Nurse Claudine).
- **Voice Mode:** Integrated browser `SpeechSynthesis` providing audio feedback when audio reporting is activated.

## Tech Stack

- **HTML5** (Structure)
- **Tailwind CSS** (Styling & Animations)
- **Leaflet.js** (Mapping & Geographic Data)
- **Vanilla JavaScript** (Logic Flow & DOM Manipulation)

## Usage

Since this is a fully client-side single-page application, you can simply open `index.html` in any modern web browser to run the application offline. 

For local development or previewing over a Local Area Network:
```bash
npx http-server .
```

## Demo Flow

1. **Historical Data:** Upon loading, view pre-existing case markers glowing orange in Nyamirambo, Kimironko, Gisozi, and Remera.
2. **Scanner:** Upload an mock RDT image and click **Run AI Analysis**. Wait for the visually simulated progress bars.
3. **Alert:** A red alert card appears, and a glowing red marker is successfully plotted at Kacyiru Career Building Center `[-1.944, 30.089]`.
4. **Agent:** Open the AKILI Live Agent in the bottom right corner, send a message to trigger Nurse Claudine's mock personalized response, or trigger the 🎙️ Voice button to hear actual text-to-speech audio playback.
5. **Reset:** Use the **🔄 Reset System** button below the scanner to elegantly reset the UI state and map markers for the next demo presentation loop without ever reloading the browser.

---
*© 2026 AKILI HealthTech — Kigali, Rwanda*
