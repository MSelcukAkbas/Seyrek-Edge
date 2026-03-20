# 🛠️ Development & Contributing Guide (Seyrek-Edge)

Welcome to the Seyrek-Edge development community! This guide provides everything you need to set up the project locally and contribute to its evolution.

---

## 🏗️ Technical Foundation

Seyrek-Edge is built with a focus on **Type-Safety**, **Edge Computing**, and **PWA Excellence**. While the repository is private, here is an overview of the development standards used:

### Tech Stack Standards
- **Runtime**: Node.js v20+ with TypeScript for end-to-end type safety.
- **Backend API**: Hono Framework running on Cloudflare Workers, providing sub-100ms latency globally.
- **Database**: Cloudflare D1 (SQLite at the Edge) with Prisma ORM for schema management.
- **Front-end**: Expo SDK 52 (React Native for Web) for a universal codebase that translates perfectly to a PWA.
- **Styling**: Vanilla CSS and custom design tokens for a premium, lightweight UI.

### Internal Workflow
The project follows a modern monorepo structure:
- `backend/`: API logic and database migrations.
- `mobile/`: PWA source and Service Worker logic.
- `admin/`: Internal management dashboard.

---

## 🔭 Future Roadmap

- [ ] Implementation of AI-driven notification scheduling.
- [ ] Integration with more IoT-based triggers.
- [ ] Expansion of the gamification rewards system.

---

## 🤝 Contact

For access requests or technical discussions regarding the architecture:
📧 [akbasselcuk32@gmail.com](mailto:akbasselcuk32@gmail.com)

---

<p align="center">
  Thank you for helping us make Seyrek better!
</p>
