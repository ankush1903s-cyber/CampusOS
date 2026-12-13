# CampusOS — React Prototype

A responsive CampusOS application prototype based on the 7-page **CampusOS Partner Pitch**.

## Features
- Student dashboard with task progress, upcoming deadlines and campus pulse
- Notices feed with search and category filters
- Assignment manager: add, complete, filter and delete tasks
- Study-material library: upload local files into the browser prototype and remove them
- CampusOS AI assistant demo with workspace-aware answers and explicit uncertainty
- Student / Teacher / Admin role preview
- Settings and demo-data reset
- Responsive glassmorphism UI with animated transitions

## Run locally
```bash
npm install
npm run dev
```

## Build for Vercel
```bash
npm run build
```
Vercel settings: Framework Preset **Vite**, Build Command `npm run build`, Output Directory `dist`.

## Important prototype notes
This is a front-end prototype. Tasks, notices and material metadata persist in browser `localStorage`. Uploaded file bytes are not sent to a server and are not durable cloud storage. AI replies are deterministic demo responses, not a connected LLM or official college database. Authentication, role permissions, real notifications, verified college data, payments, cloud file storage and production AI/RAG need backend integration before launch.
