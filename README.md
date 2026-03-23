# Medical Report Timeline App

React + Express + Python ML project for uploading medical reports, extracting text, classifying blood-test reports as normal or abnormal, storing report history, and packaging the frontend as an Android app with Capacitor.

## What is included

- React frontend with upload, search, timeline, and report detail view
- Node.js + Express backend API
- OCR pipeline using `tesseract.js` for images and PDF text extraction for digital PDFs
- Python prediction bridge that loads a trained blood-test model
- MongoDB-ready persistence with automatic local JSON fallback for demo mode
- Capacitor configuration for Android packaging

## Quick start

1. Install dependencies:

```powershell
npm install
npm install --prefix backend
npm install --prefix client
```

2. Train the model artifact:

```powershell
npm run model:train
```

3. Start the app:

```powershell
npm run dev
```

Frontend: `http://localhost:5173`

Backend: `http://localhost:4000`

## Demo behavior

- Images are OCR'd with `tesseract.js`
- PDFs are read through text extraction first, which works best for digital PDFs
- If `MONGODB_URI` is missing, reports are stored in `backend/data/reports.json`
- Uploaded files are stored locally in `backend/uploads`

## Android build

1. Build the web app:

```powershell
npm run build
```

2. Create the Android project once:

```powershell
npm run android:add
```

3. Sync the latest frontend build:

```powershell
npm run android:sync
```

4. Open Android Studio:

```powershell
npm run android:open
```

## Native Android prerequisites

To produce an APK or run the native Android build, you still need an Android SDK installation on the machine that builds the app.

- Common Windows SDK path: `C:\Users\user\AppData\Local\Android\Sdk`
- Copy `android/local.properties.example` to `android/local.properties` and update `sdk.dir`
- Or set `ANDROID_HOME` to your Android SDK folder before running `.\gradlew.bat assembleDebug`

## Android API note

The Android app wraps the React frontend. The Express backend still needs to be reachable from the device or emulator.

- Emulator example: set `client/.env` to `VITE_API_BASE_URL=http://10.0.2.2:4000/api`
- Real device example: use your computer's LAN IP, such as `http://192.168.1.20:4000/api`

## Optional environment files

See:

- `backend/.env.example`
- `client/.env.example`
