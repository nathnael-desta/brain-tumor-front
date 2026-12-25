# NeuroScopeAI — Neurological MRI & CT Classification Frontend

Next.js 15 + TypeScript web interface for uploading brain MRI and CT scans and running multi-condition inference against the [`nathnael-desta/brain-tumor`](https://github.com/nathnael-desta/brain-tumor) FastAPI + PyTorch backend.

![NeuroScopeAI Live Inference Results](docs/assets/inference-results.png)

---

## Supported Diagnostic Modes

| Mode (`selectedModel`) | Category | Target Classes |
| :--- | :--- | :--- |
| `brain-tumor` | Neurological | `Glioma`, `Meningioma`, `Pituitary Tumor`, `No Tumor` |
| `stroke` | Vascular | `Bleeding`, `Ischemia`, `Normal` |
| `parkinson` | Movement Disorders | `Normal`, `Parkinson's` |
| `hemorrhagic` | Emergency | `Hemorrhagic`, `Normal` |

---

## Architecture & Request Flow

```mermaid
flowchart LR
    User["Clinician / Researcher"] --> Selector["ModelSelector<br/>(4 Diagnostic Modes)"]
    User --> Uploader["ImageUploader<br/>(Drag & Drop / File Picker)"]
    Uploader -->|"POST http://localhost:8000/predict/{model_type}<br/>FormData(file)"| Backend["FastAPI Backend<br/>(nathnael-desta/brain-tumor)"]
    Backend -->|"{ prediction, confidence }"| Results["AnalysisResults<br/>(Badge + Progress Bar)"]
    Results --> Feedback["Feedback Controls<br/>(Correct / Incorrect + Training Hook)"]
    Selector --> Info["DiseaseInfo Tabs<br/>(Description, Symptoms, Treatment)"]
```

![Dual-Branch ResNet18 and Custom CNN Fusion Architecture](docs/assets/model-architecture.png)

---

## Key Features

- **4-Model Switcher ([`components/ModelSelector.tsx`](components/ModelSelector.tsx)):** Switch between Brain Tumor, Stroke, Parkinson's, and Hemorrhagic classifiers with per-model class badges.
- **Drag-and-Drop MRI Upload ([`components/ImageUploader.tsx`](components/ImageUploader.tsx)):** Accepts image files (`accept="image/*"`, JPG/PNG), renders an inline preview, and supports one-click clearing.
- **Confidence & Feedback Panel ([`components/AnalysisResults.tsx`](components/AnalysisResults.tsx)):** Displays predicted class, softmax confidence percentage bar, and client-side feedback hooks (`Correct` / `Incorrect` + `Send for Training`).
- **Clinical Reference Cards ([`components/DiseaseInfo.tsx`](components/DiseaseInfo.tsx)):** Tabbed overview of condition descriptions, symptoms, and typical treatment pathways from [`lib/data.ts`](lib/data.ts).
- **Onboarding & Safety ([`components/Header.tsx`](components/Header.tsx), [`components/MedicalDisclaimer.tsx`](components/MedicalDisclaimer.tsx)):** Getting-started modal dialog and prominent research-only medical disclaimer.

---

## Tech Stack

- **Framework:** Next.js `15.3.1` (App Router, Turbopack) + React `19` + TypeScript `5`
- **Styling & UI:** Tailwind CSS `4`, shadcn/ui (Radix UI Dialog, Tabs, Progress, Separator, Slot), `lucide-react`, `sonner`
- **Backend API:** [`nathnael-desta/brain-tumor`](https://github.com/nathnael-desta/brain-tumor) (FastAPI + PyTorch ResNet18)

---

## Getting Started

### Prerequisites

- Node.js 18+ (npm or pnpm)
- Running instance of [`nathnael-desta/brain-tumor`](https://github.com/nathnael-desta/brain-tumor) at `http://localhost:8000` by default (configurable via `NEXT_PUBLIC_API_URL`; see [`app/page.tsx`](app/page.tsx))

### Installation & Local Development

```bash
git clone https://github.com/nathnael-desta/brain-tumor-front.git
cd brain-tumor-front

# Install dependencies (using npm or pnpm)
npm install
# or: pnpm install

# Start the Next.js development server (Turbopack)
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Project Structure

```text
brain-tumor-front/
├── app/
│   ├── globals.css
│   ├── layout.tsx                   # Root layout & fonts (Geist / Geist Mono)
│   └── page.tsx                     # Main dashboard & FastAPI /predict/{model_type} integration
├── components/
│   ├── AnalysisResults.tsx          # Prediction badge, confidence bar, feedback actions
│   ├── DiseaseInfo.tsx              # Tabbed medical reference cards
│   ├── Header.tsx                   # NeuroScopeAI header & Getting Started modal
│   ├── ImageUploader.tsx            # Drag-and-drop MRI uploader
│   ├── MedicalDisclaimer.tsx        # Research/educational disclaimer alert
│   ├── ModelSelector.tsx            # 4-card diagnostic model picker
│   ├── SelectedModelInfo.tsx        # Active model summary & class badges
│   └── ui/                          # shadcn/ui primitives
├── docs/
│   └── assets/
│       ├── inference-results.png      # Live MRI inference screenshot
│       ├── model-architecture.png     # Dual-branch CNN/ResNet18 diagram
│       └── neuroscope-dashboard.png   # Desktop landing UI screenshot
├── lib/
│   ├── data.ts                      # Model definitions & medical reference data
│   └── utils.ts
├── LICENSE                          # MIT License
├── package.json
└── README.md
```

---

## Medical Disclaimer

This application is for **educational and research purposes only**. Always consult qualified healthcare professionals for medical diagnosis and treatment decisions.

---

## License

Licensed under the [MIT License](LICENSE).
