# Respiratory Dataset · Clinical Reference Dashboard

Interactive reference dashboard for the ICBHI 2017 Respiratory Sound Database.
Built for the Edge-AI Smart COPD Mask project.

## Contents

- **126 patients** (IDs 101–226) with diagnoses
- **91 non-standard filenames** from `filename_differences.txt`
- Charts: diagnosis distribution, equipment breakdown, chest locations, acquisition modes
- Searchable & filterable patient/filename table
- Filename format guide with colour-coded decomposition

## Deploy on Railway

1. Push this folder to a GitHub repo
2. Go to [railway.app](https://railway.app) → New Project → Deploy from GitHub
3. Select the repo — Railway auto-detects `package.json` and runs `npm start`
4. Done. Your dashboard is live at the Railway-provided URL.

## Local dev

```bash
npm install
npm run dev
# → http://localhost:3000
```

## Data sources

| File | Description |
|------|-------------|
| `patient_diagnosis.csv` | Patient ID → diagnosis mapping (126 patients) |
| `filename_differences.txt` | 91 filenames deviating from standard channel |
| `filename_format.txt` | Filename element legend |
