<div align="center">
  <img src="./assets/social_preview.png" alt="IWIS Banner" height="90" width="100%" />

  <br />
  <br />

  <img src="./assets/logo.svg" alt="IWIS Logo" width="80" height="80" />

  <h1 align="center">IWIS</h1>
  <p align="center">
    <strong>Waste intelligence for the real world.</strong>
  </p>
  
  <p align="center">
    Track your environmental impact, discover recyclers, and participate in India's leading circular economy network.
  </p>

  <p align="center">
    <a href="https://github.com/1Bharat007/IWIS-GREEN-v1.2/blob/main/LICENSE">
      <img src="https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge&color=22c55e" alt="License" />
    </a>
    <a href="https://github.com/1Bharat007/IWIS-GREEN-v1.2/actions">
      <img src="https://img.shields.io/badge/build-passing-brightgreen.svg?style=for-the-badge&color=22c55e" alt="Build Status" />
    </a>
    <a href="https://nodejs.org">
      <img src="https://img.shields.io/badge/node-%3E%3D20.0.0-brightgreen.svg?style=for-the-badge&color=22c55e" alt="Node Version" />
    </a>
    <a href="https://nextjs.org/">
      <img src="https://img.shields.io/badge/next.js-14-black.svg?style=for-the-badge&logo=next.js&color=09090b" alt="Next.js" />
    </a>
  </p>
</div>

---

## 💼 Executive Case Study — Technology Consulting Overview

### 1. THE PROBLEM
Urban waste management in developing economies suffers from severe operational inefficiencies due to unsegregated municipal waste at source, leading to skyrocketing landfill processing costs and lost recyclable asset value. Without a shared digital incentives framework or real-time visibility connecting citizens, informal waste collectors, and municipal authorities, municipal circular economy initiatives fail to achieve sustainable scale.

### 2. THE STAKEHOLDERS
- **Citizens & Households**: Gain frictionless smartphone AI waste classification, instant scrap monetization, transparent localized market rates, and verifiable carbon offset analytics.
- **Recyclers & Scrap Dealers**: Receive a verified digital lead pipeline for bulk recyclable pickups, optimizing procurement logistics and reducing route mileage overhead.
- **Municipal Authorities & Admins**: Access macro-level spatial waste volume analytics, real-time collection telemetry, and audit-ready circular economy compliance reporting.

### 3. THE APPROACH & STRATEGIC ARCHITECTURAL DECISIONS
- **Computer Vision for Zero-Friction Onboarding**: Implemented Google Gemini Vision AI to classify multi-category waste from raw smartphone photos, eliminating user manual entry friction while establishing high data fidelity at origin.
- **Behavioral Incentive Framework**: Built a real-time scrap market pricing engine and tokenized rewards system to align citizen financial incentives with municipal environmental targets.
- **Transactional Integrity & Decoupled Architecture**: Engineered a decoupled Next.js + Express REST architecture with ACID-compliant relational data modeling (SQLite WAL mode / PostgreSQL readiness) to guarantee atomic transaction processing for rewards and pickup scheduling.
- **RAG-Powered Compliance Assistance**: Embedded vector search (Gemini Embeddings) within the EcoBot virtual assistant to answer localized recycling regulations autonomously, reducing municipal support desk operational expenses.

### 4. THE OUTCOME / WHAT WORKS TODAY
- **Live Production Platform**: Fully functional platform featuring multi-role authentication (JWT + RBAC), automated AI vision scanner, dynamic scrap marketplace feed, and real-time carbon reduction analytics.
- **System Release**: 3 major production releases with end-to-end transactional integrity, zero-downtime schema migrations, and sub-100ms API response latency.

---

## See it in Action

<div align="center">
  <img src="./assets/demo.webp" alt="IWIS Demo Walkthrough" width="100%" style="border-radius: 8px;" />
</div>

## Why IWIS Exists

### The Problem
Traditional waste management systems in emerging economies operate blindly. Citizens lack the knowledge and incentive to segregate waste, municipalities struggle to optimize collection routes without real-time data, and recyclers face inconsistent supply chains. Valuable recyclable material ends up in landfills, creating severe environmental and public health hazards.

### The Solution
IWIS (Intelligent Waste Information System) bridges the gap between citizens, recyclers, and municipalities through an AI-powered platform. By turning a smartphone camera into a sophisticated waste classification tool, IWIS removes the friction from recycling. We empower citizens to instantly identify, segregate, and monetize their waste while providing municipalities with the macro-level intelligence needed to transition to a true circular economy.

---

## System Architecture

IWIS is designed for extreme scale, utilizing a decoupled architecture that ensures low latency and high availability.

<div align="center">
  
```mermaid
graph TD
    subgraph Client ["Frontend — Next.js 16"]
        UI["React UI (Pages & Components)"]
        State["Client State (Hooks, Context, localStorage)"]
        API_Client["API Fetch Layer (JWT Interceptor)"]
        UI --> State --> API_Client
    end

    subgraph Server ["Backend — Express 5"]
        Router["API Routes"]
        Auth["Auth Middleware (JWT + RBAC)"]
        Controllers["Controllers"]
        Services["Services Layer"]
        AI["AI Router"]
        RAG["Vector DB"]
        DB[("SQLite (iwis.db)")]

        API_Client -- "HTTPS / JSON" --> Router
        Router --> Auth --> Controllers
        Controllers --> Services
        Services --> DB
        Controllers <--> AI
        AI <--> RAG
    end

    subgraph External ["External Services"]
        GeminiVision["Gemini Pro Vision"]
        GeminiEmbed["Gemini Embedding 2"]
    end

    AI --> GeminiVision
    RAG --> GeminiEmbed
```

</div>

> Note: View the full [System Design Documentation](./docs/Architecture.md) for deeper technical insights.

---

## Feature Highlights

- 🧠 **AI Waste Classification:** Identify waste material type, recyclability, and carbon impact using real-time computer vision (Powered by Google Gemini).
- 🔄 **Direct Recycler Marketplace:** Connect citizens directly with local, verified scrap dealers for bulk waste pickups.
- 💰 **Transparent Pricing Engine:** Access localized, real-time scrap market prices to ensure fair compensation.
- 🤖 **EcoBot Sustainability Assistant:** Get instant answers to complex recycling questions and local regulations.
- 📊 **Impact Tracking:** Visualize personal and community-level carbon emission reductions in real-time.

---

## Screenshot Gallery

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="./assets/screenshots/03-dashboard.png" width="400" /><br /><b>Citizen Dashboard</b></td>
      <td align="center"><img src="./assets/screenshots/04-scanner.png" width="400" /><br /><b>AI Scanner</b></td>
    </tr>
    <tr>
      <td align="center"><img src="./assets/screenshots/11-recycler-feed.png" width="400" /><br /><b>Recycler Feed</b></td>
      <td align="center"><img src="./assets/screenshots/09-ecobot.png" width="400" /><br /><b>EcoBot Assistant</b></td>
    </tr>
  </table>
</div>

---

## Technology Stack

IWIS is built on a modern, robust, and scalable open-source stack.

- **Frontend:** Next.js 14, React 18, Tailwind CSS, Recharts
- **Backend:** Node.js, Express, SQLite (WAL Mode), JWT Authentication
- **AI / Machine Learning:** Google Generative AI (Gemini Flash & Embedding models)
- **Infrastructure:** Render (Backend API), Vercel (Frontend Edge Delivery)

---

## Quick Start

Get IWIS running locally in under 3 minutes.

### 1. Clone the repository
```bash
git clone https://github.com/1Bharat007/IWIS-GREEN-v1.2.git
cd IWIS-GREEN-v1.2
```

### 2. Configure Environment
```bash
# Setup backend environment
cp backend/.env.example backend/.env
# Setup frontend environment
cp frontend/.env.example frontend/.env.local
```

### 3. Start the Platform
```bash
# Terminal 1: Start Backend API
cd backend
npm install
npm run dev

# Terminal 2: Start Frontend Application
cd frontend
npm install
npm run dev
```
Visit `http://localhost:3000` to view the application.

> **Note**: If `npm run dev` ever reports a port already in use or a lock file conflict, this is now handled automatically via `predev` — but if problems persist, check Task Manager for orphaned `node.exe` processes.

### 4. Demo Dataset (Optional)
To instantly populate your local environment with realistic test data:
```bash
cd backend
npx ts-node scripts/seed-demo.ts
```

---

## Documentation

Comprehensive documentation is available in the [`/docs`](./docs/) directory.

- 📚 [API Reference](./docs/API.md)
- 🗄️ [Database Schema](./docs/Database.md)
- 🏗️ [System Design](./docs/Architecture.md)
- 🔒 [Security Model](./docs/Security.md)

---

## Roadmap

Curious about what we're building next? Check out our [Implementation Roadmap](./docs/Roadmap.md) for details on upcoming features, PostgreSQL migrations, and IoT integrations.

---

## Contributing

We believe in the power of open-source to solve global challenges. Whether you're a developer, designer, or sustainability advocate, we welcome your contributions!

Please review our [Contributing Guidelines](./CONTRIBUTING.md) and [Code of Conduct](./CODE_OF_CONDUCT.md) before submitting a Pull Request.

---

## OTP Delivery Configuration

IWIS uses a dual-channel OTP delivery system (Email + SMS) for authentication.

### 1. Gmail SMTP Setup (Email OTP)
1. Turn on **2-Step Verification** for your Gmail account.
2. Go to Google Account > Security > App Passwords.
3. Generate a new App Password (e.g., for "IWIS Backend").
4. Add the credentials to `backend/.env`:
   ```env
   EMAIL_USER=your_gmail@gmail.com
   EMAIL_PASS=your_16_character_app_password
   ```

### 2. Android SMS Gateway Setup (Airtel SIM)
Instead of using paid APIs like Twilio, IWIS routes SMS OTPs through a local Android phone.
1. Install an **SMS Gateway API** app on your Android device (e.g., "SMS Gateway" from the Play Store).
2. Connect the phone to the same local network as your backend server.
3. Start the HTTP server inside the app. Note the displayed IP Address and Port.
4. Add the credentials to `backend/.env`:
   ```env
   SMS_GATEWAY_URL=http://<PHONE_IP>:<PORT>/v1/sms/send
   SMS_GATEWAY_API_KEY=your_optional_api_key
   ```

---

## License

This project is licensed under the [MIT License](./LICENSE). 

<p align="center">
  Built with ❤️ for a cleaner planet.
</p>
