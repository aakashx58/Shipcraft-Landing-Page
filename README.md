# Shipcraft Landing Page

A single-file product landing page for **Shipcraft**, built with plain HTML, CSS, and vanilla JavaScript inside `index.html` with no framework or build step required.

<img width="2608" height="1496" alt="Macbook-Air-localhost (5)" src="https://github.com/user-attachments/assets/dbfd5268-752b-4e9e-99b1-14bea1963e81" />

## Sections

- **Header**: Sticky three-zone navigation bar with the amber sail mark, section links, and primary CTA.
- **Hero**: "Ship Your Idea" pill, "Your next app starts now." headline, glossy amber-glass CTA button, and the perspective-tilted `Widget Tree / Code` editor panel.
- **Social Proof**: Fictional product team marks, performance/workflow metrics, and customer testimonials.
- **Problem Statement**: Three-column breakdown covering design handoff drift, parallel platform rewrites, and hybrid wrapper lock-in.
- **Solution & Value**: Interactive studio workbench (`Home Screen`, `Checkout Flow`, `Profile` across mobile/web targets) plus a capability bento grid with a live corner-radius token slider.
- **How It Works**: Interactive three-step workflow switcher (`Describe or Sketch`, `Refine Tree & Bind Data`, `Ship to Every Surface`).
- **Pricing**: Starter, Studio, and Team plans with a monthly/annual billing toggle.
- **FAQ**: Expandable accordion covering code ownership, AST sync, local SDK requirements, store publishing, and free tier limits.
- **Closing CTA & Footer**: Final launch call to action, four-part footer with newsletter validation, sculpted marble hands reaching over the copyright lockup, and the bottom "Shipcraft" wordmark.

## Running Locally

### Option 1: Open directly (zero build step)

Open `index.html` directly in any modern browser, or serve the root directory with any static HTTP server:

```bash
npx serve .
```

### Option 2: Run with Vite dev server

```bash
npm install
npm run dev
```

The server starts on `http://localhost:3000`.

### Production build check

```bash
npm run build
npm run lint
```

## VS Code Launch Configurations

Debug profiles are included in `.vscode/launch.json`:

- **Launch Chrome (Dev Server)** — opens `http://localhost:3000`
- **Launch Chrome (Static index.html)** — opens `${workspaceFolder}/index.html` directly without a server
- **Launch Edge (Dev Server)** — opens `http://localhost:3000` in Microsoft Edge
