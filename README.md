# HydroSync Servo System

A React Native app that turns a servo on and off over Bluetooth Low Energy, and warns you when a sensor detects rain.

## What it does

- Finds the Bluetooth module by its name, `BT05`, and connects, with two retries
- Switches the servo between 0° and 270° with one button
- Shows an alert when the board reports rain
- Shows a log of every step, which helps when a connection fails

## What the board has to do

The board's own code isn't in this repo. The app talks to a BLE serial module named `BT05`, on service `FFE0` and characteristic `FFE1`:

| Direction | Text | Meaning |
| --- | --- | --- |
| App to board | `ON` + newline | Turn the servo on |
| App to board | `OFF` + newline | Turn it back |
| Board to app | anything with `RAIN` in it | The sensor detected rain |

Moving the servo when it rains is up to the board. The app only shows the alert.

## Run it

You need Node.js, a phone with Bluetooth, and Android Studio or Xcode. Bluetooth doesn't work in Expo Go or a simulator, so the app has to be built for the phone.

```bash
git clone https://github.com/TanishSen/HydroSync-Servo-System.git
cd HydroSync-Servo-System
npm install
npx expo run:android --device
```

For an iPhone, use `npx expo run:ios --device`. On the phone, the app is called "tip-tip".

## Built with

Expo 52, React Native 0.76 and [react-native-ble-plx](https://github.com/dotintent/react-native-ble-plx). Everything is in [App.js](App.js).
