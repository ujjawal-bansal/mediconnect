# MediConnect client

See the [project README](../README.md) for the two-tab demo and its limitations. From this directory, run `npm install` and `npm run dev`. Vite requests port 8080.

| Task | Source |
| --- | --- |
| Change a route or provider | [App.tsx](src/App.tsx) |
| Edit the demo accounts, consultation records or message storage | [mockData.ts](src/lib/mockData.ts) |
| Trace the doctor session | [DoctorAuthContext.tsx](src/context/DoctorAuthContext.tsx) |
| Follow the patient flow | [Consultation](src/pages/Consultation.tsx) and [chat](src/pages/ConsultationChat.tsx) |
| Follow the doctor flow | [Dashboard](src/pages/DoctorDashboard.tsx) and [consultation](src/pages/DoctorConsultation.tsx) |

Run `npm run lint` to check the source. Run `npm run build` followed by `npm run preview` to preview the bundle. A preview on a different port has separate browser storage.

[Original Lovable project](https://lovable.dev/projects/622ec178-0511-4361-99c5-79212cf5e696)
