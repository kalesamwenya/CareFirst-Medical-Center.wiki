# Architecture & Tech Stack

CareFirst Medical Center is built upon a modern, high-performance web development stack chosen for its scalability, type safety, and smooth UI/UX animation capabilities[cite: 1, 2].

## 🛠️ Core Technologies

* **Framework:** [Next.js](https://nextjs.org/) (App Router) — Utilizes server-side rendering (SSR), optimized dynamic routing, and fast layout transitions[cite: 1, 2].
* **Styling & Design System:** [Tailwind CSS](https://tailwindcss.com/) — Mobile-first, utility-based CSS framework enforcing a calming clinical blue palette (`blue-600` / `sky-600`) and WCAG-compliant accessibility standards[cite: 1, 2].
* **Iconography:** [Lucide React](https://lucide.dev/) — Clean, consistent, and lightweight vector icons tailored for medical UI components[cite: 1, 2].
* **Motion & Micro-Interactions:** [Framer Motion](https://www.framer.com/motion/) — Powers smooth page entrances, staggered dashboard widget reveals, spring-physics modal transitions, and responsive hover/active states[cite: 1, 2].

---

## 📁 Directory Structure

```text
med/
├── app/                  # Next.js App Router directory
│   ├── auth/             # Authentication routes (signin, signup)
│   ├── dashboard/        # Secure client portal & analytics graphs
│   ├── doctors/          # Doctor directory & search filters
│   ├── services/         # Medical departments & procedures
│   ├── contact/          # Emergency contact & location info
│   ├── layout.tsx        # Root layout with global providers
│   └── page.tsx          # Homepage
├── components/           # Reusable UI components (Sidebar, Charts, Cards)
├── screenshots/          # Application UI screenshot captures
└── package.json          # Project dependencies & scripts