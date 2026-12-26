# MediConnect

MediConnect is a browser-based prototype of patient and doctor workflows. It uses React 18, TypeScript, React Router, Vite, Tailwind CSS and shadcn/ui. The application lives in [client/](client/).

> **Demo only.** Use fictional information. Consultation details and messages persist in browser storage. Avoid activating phone links during testing. The prototype cannot connect you to emergency services through chat or provide a clinical consultation.

## Run locally

With Node.js and cd client
npm installed, run these commands from the repository root.

```bash
npm install
npm run dev
```

Open [localhost:8080](http://localhost:8080) or the URL printed by Vite. Use `npm run lint` for ESLint and `npm run build` for a production bundle.

The app runs without a separate server, database or API key.

## Try both sides of a consultation

1. In one tab, open `/consultation`, enter fictional details and select a sample doctor. Keep the consultation page open.
2. In a second tab **in the same browser profile and on the same origin**, open `/doctor/login`. Use the matching demo account defined in [mockData.ts](client/src/lib/mockData.ts).
3. Open the doctor's dashboard and inspect the consultation. The dashboard reads browser storage every three seconds. The chat views check it every two seconds.
4. Clear the site's local storage after testing to remove demo data and the mock doctor session.

The tabs share `localStorage`. A separate browser or device has its own data. Doctor login is simulated, and the audio/video controls can request local media permissions without establishing a remote call.

## Other features

- **First aid** — Browse guides under `/first-aid`. The [assistant](client/src/components/AIFirstAidChatbot.tsx) matches keywords to predefined replies.
- **Nearby help** — Filter a [static list](client/src/pages/NearbyHelp.tsx) for Crossing Republik, Ghaziabad. The list does not track your location or verify availability.
- **Navigation** — [App.tsx](client/src/App.tsx) defines the patient and doctor routes. The [client README](client/README.md) maps them to the source files.
