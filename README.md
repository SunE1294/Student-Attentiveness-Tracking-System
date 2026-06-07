Apnar provide kora EduTrack AI - Student Attentiveness System codebase   EduTrack AI — Student Attentiveness SystemA real-time student engagement and attentiveness tracking web platform designed using cutting-edge edge-computing frameworks. Powered by React 19, Vite, TypeScript, and Google MediaPipe Tasks Vision, this system performs hardware-accelerated facial landmark and gaze analysis directly within the browser ecosystem to assess spatial attention zones securely and without backend overhead.

🚀 Core FeaturesReal-Time Computer Vision Logic: Native in-browser multi-face tracking and landmark registration powered by @mediapipe/tasks-vision. 

Gemini Ecosystem Connected: Leverages the advanced @google/genai integration architecture for deeper telemetry evaluation and insight aggregation.  Analytical Telemetry Dashboards: Implements beautiful dynamic engagement visualization graphs natively rendered via Recharts.  

Automated Report Generation: Built-in data serialization pipeline using jspdf and html2canvas to instantly export comprehensive student engagement audits.  Fluid Interface Mechanics: Implements a fully responsive glassmorphic UI blueprint crafted with Tailwind CSS v4 and smooth physical interaction boundaries powered by Motion (Framer Motion v12). 

🛠️ System Tech StackFrontend Infrastructure: React 19 (Strict Module Architecture), TypeScript (~5.8), Vite v6  Styling & Motion Engine: Tailwind CSS v4, Motion (Framer Motion v12), Lucide React  AI Ecosystem Integrations: @google/genai (Google AI Studio Sync), @mediapipe/tasks-vision  

Data Layout Analytics: Recharts, Html2canvas, jsPDF  Local Backend/Proxy Mocking: Express Framework integration included  📦 Installation & Local ConfigurationPrerequisitesMake sure you have Node.js (v20+ recommended) installed globally on your machine[cite: 7].

Clone the Repository:git clone https://github.com/your-username/edutrack-ai.gitcd edutrack-ai
2.  **Install Dependencies:**
    ```bash
npm install
Environment Setup (.env Config):Create a .env.local file inside the root directory and append your authentic structural API key[cite: 7]:GEMINI_API_KEY=your_actual_gemini_api_key_here
4.  **Launch the Local Development Server:**
    ```bash
npm run dev
Once compiled, open your browser and navigate to the safe staging portal: `http://localhost:3000`.
⚙️ Available Lifecycle ScriptsIn the project directory, you can safely execute the following environment automation blocks:  npm run dev — Launches the application locally on port 3000 with hot-module reloading (HMR) enabled.  npm run build — Validates file types and bundles optimized static assets into the dist/ directory for production deployment[cite: 2, 5].npm run preview — Configures a localized test cluster to preview your final optimized production builds.  npm run lint — Runs the TypeScript compiler (tsc --noEmit) to parse static structural bugs.  npm run clean — Safe sweep module to instantly purge building cache structures (rm -rf dist)[cite: 5].🔒 Security & Hardware PermissionsThe platform adheres to strict, sandboxed Web API architecture guidelines. Upon loading the canvas interface, the browser will request user verification for:  Camera Frame Stream Capture (requestFramePermissions: ["camera"])  💡 All visual image tensor tracking is processed entirely locally on the hardware client-side layer. No biometric face datasets or active video feeds are ever distributed or recorded onto foreign cloud endpoints.📂 Structural OverviewPlaintext├── src/
│   ├── main.tsx           # Application entry mount point[cite: 3]
│   └── ...                # Core application interfaces & ML components
├── index.html             # Global HTML root layout configuration[cite: 3]
├── package.json           # Active dependency resolution matrix[cite: 5]
├── tsconfig.json          # Experimental ESNext compilation rules[cite: 8]
└── .env.example           # Shared layout blueprint file
UN Sustainable Development Goals (SDG 4 Alignment): By creating localizable, zero-cost client-side automation layers, EduTrack AI directly empowers institutions to map attention metrics and support SDG 4: Quality Education on a global decentralized scale.
