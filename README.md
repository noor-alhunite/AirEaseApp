# AirEase

**Your smart airport companion** — a mobile app that helps travelers stay oriented at the airport with flight information, optional luggage awareness, accessibility-minded features, and hands-free navigation cues.

## The idea

Air travel is stressful: gates change, updates arrive from many sources, and not everyone experiences the terminal the same way. AirEase brings common airport needs into one place:

- **Know your flight** — Look up a flight by number and see status, gate, terminal, and scheduled times (via flight data API integration).
- **Stay aware of bags** — Explore Bluetooth Low Energy (BLE) scanning to discover nearby tags or beacons (prototype / lab screen for hardware pairing and experiments).
- **Communicate** — A sign-language helper demo pairs short phrases with animations and spoken feedback so travelers can show or hear basic messages.
- **Find your way** — An airport map demo highlights how the app can guide users to a gate with visual and audio cues.
- **Use it your way** — Text-to-speech for guidance, a floating voice control that jumps between key sections (demo flow), and settings for **high contrast** and **large text** to support readability.

The goal is a **single, calmer surface** for “what’s my flight?”, “where do I go?”, and “how do I ask for help?” — especially for users who benefit from voice, larger type, or visual communication aids.

## What’s in this repository

- **Expo / React Native** app (`App.tsx` as the main UI) with tab navigation: Home, Flight, Luggage (BLE test), Sign Language, Airport Map, and Settings.
- **Firebase** wiring for extended scenarios (see `src/firebase.ts`, `src/services/flightService.ts`, `src/services/db.ts`, and screens under `src/screens/` for live flight or luggage patterns used in development).
- **Backend / automation** — `functions/` (Firebase Cloud Functions) and `vercel-functions/` for scheduled or API-driven flight updates (see `CRON_SETUP_GUIDE.md` and `DEPLOYMENT.md` for operational detail).


