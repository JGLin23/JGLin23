### John (Gang) Lin — full-stack developer, Melbourne

I build web apps with **Next.js, TypeScript, PHP and MySQL**. I built **FanDial** for macOS
with **Swift and SwiftUI** and independently shipped an iOS app to the App Store.

| Project | What it does | Links |
| --- | --- | --- |
| **[FanDial for Mac](https://fandial.pages.dev/)** | Monitor temperatures and adjust fan speeds from the Mac menu bar. Signed, notarized by Apple and distributed through GitHub Releases with one-click updates. | [GitHub](https://github.com/JGLin23/FanDial) · [Download](https://github.com/JGLin23/FanDial/releases/latest) |
| **Store ops console** | Back-office demo for a multi-store food business. Covers HACCP records, cash reconciliation, supplier orders, rostering and role-based access. Next.js 16, React 19, 96 tests, CI. | [demo](https://management-demo-opal.vercel.app) · [code](https://github.com/JGLin23/store-ops-console) |
| **Studio portal demo** | A Next.js demo of my work on a university team project. It recreates the request and admin dashboard, client–admin chat and watermarked photo sales without connecting to the client’s database. | [demo](https://writing-service-demo.vercel.app) · [code](https://github.com/JGLin23/studio-portal-demo) |

**How I work**

- For FanDial, I test fan control with simulated sensors and check on my MacBook Pro that
  macOS takes control again after sleep or an unexpected exit.
- Tests go where the rules are — money, dates, permissions. The shop demo has 96 of them,
  and CI runs lint, typecheck, tests and a production build on every push.
- In each demo’s README, I explain which features use sample data, what the browser stores
  and how the original PHP implementation worked.
- I document design decisions, including why the store and head office views sit side by side,
  why the shop uses Melbourne time and why the chat polls every 10 seconds.

**Open to full-stack roles in Melbourne.** johnlin.developer@gmail.com
