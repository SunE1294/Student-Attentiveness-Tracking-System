# EduTrack AI - Student Attentiveness Tracking System

EduTrack AI is a real-time, browser-based student engagement and attentiveness tracking application. Combining computer vision, deep learning facial landmark detection, and behavioral metrics, EduTrack AI provides immediate visual feedback and post-session reporting on student focus levels during online classes or lectures.

---

## 🌟 Key Features

- **Real-Time Facial Landmark Analysis**: Powered by MediaPipe Face Mesh (`@mediapipe/tasks-vision`), analyzing 468 3D facial landmarks directly in the browser at high FPS.
- **Behavioral & Physical Metrics**:
  - **Eye Aspect Ratio (EAR)**: Detects blinking frequency and prolonged eye closure (drowsiness/micro-sleep).
  - **Head Pose Estimation**: Calculates Pitch (up/down), Yaw (left/right), and Roll (tilt) to detect if a student is looking away at a phone or talking to neighbors.
  - **Mouth Aspect Ratio (MAR)**: Detects yawning and fatigue.
- **Automated State Classification**: Classifies student status into **Attentive**, **Distracted**, **Drowsy**, or **Absent** with a real-time 0–100% Attentiveness Index.
- **Analytics & Reporting**:
  - **Live Engagement Timeline**: Dynamic chart visualizing focus score over time.
  - **Session Summary**: Percentage breakdown of time spent in Attentive, Distracted, and Drowsy states.
  - **PDF Export**: Generates and downloads a clean, printable session summary report (`.pdf`).
- **Privacy-First Architecture**: 100% client-side AI execution — no video frames or biometric data are transmitted or stored on remote servers.
- **Fully Responsive UI**: Modern, dark/light-balanced layout optimized for both desktop monitors and mobile devices.

---

## 🛠️ Tech Stack

- **Framework**: React 19 + TypeScript + Vite
- **Computer Vision Engine**: Google MediaPipe Face Landmarker (`@mediapipe/tasks-vision`)
- **Styling & UI Components**: Tailwind CSS v4, Lucide React Icons, Motion (`motion/react`)
- **Data Visualization**: Recharts
- **PDF Export**: `jsPDF` + `html2canvas`

---

## 🚀 Getting Started in VS Code

### Prerequisites

Ensure you have **Node.js** (v18 or higher) installed on your machine. You can verify your installation by running:

```bash
node -v
npm -v
```

### Installation

1. **Clone or Extract the Project**:
   Open VS Code and load the project directory (`File` > `Open Folder...`).

2. **Open Integrated Terminal in VS Code**:
   Press `Ctrl + ~` (or `Cmd + ~` on macOS) to open the terminal.

3. **Install Dependencies**:
   Run the following command to install all required packages:
   ```bash
   npm install
   ```

4. **Start the Local Development Server**:
   ```bash
   npm run dev
   ```

5. **Open in Browser**:
   Navigate to `http://localhost:3000` (or the URL printed in your terminal).

6. **Grant Camera Permissions**:
   Click **"Start Session"** on the camera card and allow browser webcam access when prompted.

---

## 📜 Available Scripts

In the project directory, you can run:

- `npm run dev`: Starts the Vite development server on `http://localhost:3000`.
- `npm run build`: Compiles and builds the production-ready static assets in the `dist/` directory.
- `npm run preview`: Locally previews the production build.
- `npm run lint`: Runs TypeScript type checking (`tsc --noEmit`).

---

## 🧮 Attentiveness Index Formula

The system calculates the overall **Attentiveness Score ($AI$)** using a weighted combination of normalized metrics:

$$AI = (W_{\text{Pose}} \times \text{PoseScore}) + (W_{\text{EAR}} \times \text{EARScore}) + (W_{\text{Yawn}} \times \text{YawnScore})$$

* **Head Pose Weight ($W_{\text{Pose}}$)**: 60%
* **Eye State Weight ($W_{\text{EAR}}$)**: 30%
* **Yawn Weight ($W_{\text{Yawn}}$)**: 10%

---

## 🛡️ Privacy & Ethics

- **Zero Remote Storage**: All computer vision inference happens locally using WebAssembly and WebGL in the client's web browser.
- **Session Data**: Metrics are held transiently in browser memory for the current session and can be cleared or exported to PDF at any time.

---

#
