# Setup For Friend

This guide is for running the project on another Windows PC.

## What your friend needs first

- Node.js installed
- Python installed
- Git installed if they want to clone the repo

Optional for Android:

- Android Studio
- Android SDK
- USB debugging or an Android emulator

## 1. Get the project

Either:

- clone the repo, or
- download the project ZIP from GitHub and extract it

## 2. Open a terminal in the project root

Open PowerShell in the folder that contains:

- `package.json`
- `backend/`
- `client/`
- `android/`

## 3. Create the Python virtual environment

Run:

```powershell
py -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
```

Why this matters:

- the backend expects Python at `venv\Scripts\python.exe`
- the ML prediction script uses this environment

## 4. Install Node packages

Run:

```powershell
npm install
npm install --prefix backend
npm install --prefix client
```

## 5. Start the project

Run:

```powershell
npm run dev
```

This starts:

- frontend at `http://localhost:5173`
- backend at `http://localhost:4000`

## 6. Check that it is working

Open these in a browser:

- frontend: `http://localhost:5173`
- backend health: `http://localhost:4000/api/health`

The backend health page should show JSON like:

```json
{"status":"ok","repositoryMode":"local"}
```

## 7. Upload and test

- open the frontend in the browser
- upload a sample report image or PDF
- the backend will extract text, classify it, and save the result

## Where the data is stored

By default this project works without MongoDB.

- uploaded files go to `backend/uploads`
- report records go to `backend/data/reports.json`

## Important notes

- the trained model is already included in `backend/python/model_assets`
- your friend does not need to retrain the model just to run the app
- if `npm` is not recognized, they should reopen the terminal after installing Node.js
- if Python is not recognized, they should reopen the terminal after installing Python

## Optional environment files

These are optional:

- `backend/.env.example`
- `client/.env.example`

For normal browser use on the same PC, no extra frontend API config is needed because Vite proxies `/api` to the backend during development.

## Android setup

Android is extra setup. The easiest first run is the web version on PC.

If your friend also wants Android:

1. Install Android Studio and Android SDK
2. Copy `android/local.properties.example` to `android/local.properties`
3. Put their SDK path in that file, for example:

```properties
sdk.dir=C:\\Users\\theirname\\AppData\\Local\\Android\\Sdk
```

4. Set the frontend API URL depending on device type:

- emulator:

```env
VITE_API_BASE_URL=http://10.0.2.2:4000/api
```

- real phone over USB:

```env
VITE_API_BASE_URL=http://localhost:4000/api
```

5. Sync Android:

```powershell
npm run android:sync
```

6. For a real phone over USB, also run:

```powershell
adb reverse tcp:4000 tcp:4000
```

7. Open Android Studio:

```powershell
npm run android:open
```

## Common problems

### `Failed to fetch`

Usually means the frontend cannot reach the backend.

Check:

- is `npm run dev` still running
- does `http://localhost:4000/api/health` open in the browser
- for Android, is the API URL correct
- for a USB phone, was `adb reverse tcp:4000 tcp:4000` run

### `npm is not recognized`

- reinstall Node.js if needed
- open a new terminal window

### `python` or `py` is not recognized

- reinstall Python if needed
- open a new terminal window

### Android build fails

Check:

- Android Studio is installed
- Android SDK is installed
- `android/local.properties` exists
- `sdk.dir` points to the correct SDK path

## Quick summary

For most people, the shortest path is:

```powershell
py -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
npm install
npm install --prefix backend
npm install --prefix client
npm run dev
```

Then open:

- `http://localhost:5173`

