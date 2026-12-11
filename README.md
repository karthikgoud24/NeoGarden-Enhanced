<div align="center">

# 🌱 NeoGarden Enhanced

### AI-Assisted Garden & Landscape Designer

Design smarter outdoor spaces with an interactive canvas, intelligent plant placement, and an enhanced visual experience.

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Runtime-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-Backend-222222?style=flat-square&logo=express)
![Status](https://img.shields.io/badge/Status-Final%20Submission-228B22?style=flat-square)

[Overview](#overview) · [Features](#features) · [Architecture](#system-architecture) · [Gallery](#project-gallery) · [Installation](#getting-started) · [Team](#team--contributions)

</div>

---

## Overview

**NeoGarden Enhanced** is a web-based garden and landscape planning application that combines interactive layout design with algorithm-driven AI assistance. It enables users to define outdoor spaces, explore plant arrangements, and refine designs through an intuitive visual interface.

The application is designed for residential gardens, villas, apartment communities, educational campuses, public parks, and institutional landscapes.

### Project objectives

- Simplify garden and landscape planning through an accessible visual design tool.
- Reduce manual design effort with intelligent layout suggestions and automatic plant placement.
- Deliver an engaging user experience through enhanced graphics, smooth animations, and responsive layouts.
- Establish a modular frontend–backend foundation for future expansion.

## Features

| Feature | Description |
| :--- | :--- |
| Interactive designer | Define a plot and place landscape elements on a visual design canvas. |
| Smart design suggestions | Generate suggested arrangements using custom algorithmic logic. |
| Automatic plant placement | Populate the canvas with suggested plant positions. |
| Editable layouts | Remove previously placed plants and update the design without reloading. |
| Expanded plant library | Explore a broader, better-organized collection of plants and trees. |
| Enhanced graphics | Distinguish plant categories through improved visual representations. |
| Refined UI/UX | Experience smooth scrolling, transitions, refined panels, and improved responsiveness. |
| Backend integration | Connect the design interface with server-side plant data and suggestion logic. |

## Project Gallery

<div align="center">
  <img src="Screenshot%202026-02-14%20162000.png" alt="NeoGarden project screenshot 1" width="100%" />
</div>

<table>
  <tr>
    <td width="50%"><img src="Screenshot%202026-02-14%20162023.png" alt="NeoGarden screenshot 2" width="100%" /></td>
    <td width="50%"><img src="Screenshot%202025-11-28%20082739.png" alt="NeoGarden screenshot 3" width="100%" /></td>
  </tr>
  <tr>
    <td><img src="Screenshot%202025-11-28%20082807.png" alt="NeoGarden screenshot 4" width="100%" /></td>
    <td><img src="Screenshot%202025-11-28%20083129.png" alt="NeoGarden screenshot 5" width="100%" /></td>
  </tr>
  <tr>
    <td><img src="Screenshot%202025-11-28%20083216.png" alt="NeoGarden screenshot 6" width="100%" /></td>
    <td><img src="Screenshot%202025-11-28%20083146.png" alt="NeoGarden screenshot 7" width="100%" /></td>
  </tr>
</table>

## System Architecture

NeoGarden follows a client–server architecture, separating the interactive design experience from server-side data and suggestion logic.

```mermaid
flowchart TD
    U[User] --> F[Frontend Design Interface]
    F --> C[Interactive Canvas]
    F --> L[Plant Library Interface]
    F <-->|HTTP API| B[Node.js / Express Backend]
    B --> P[Plant Library Data]
    B --> A[Smart Suggestion Logic]
    A --> B
    B -. Future integration .-> D[(Database)]
```

### Technology stack

| Layer | Technology |
| :--- | :--- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| AI assistance | Custom JavaScript / Node.js algorithmic logic |
| Communication | HTTP APIs |
| Version control | Git, GitHub |
| Database | Future extension — MongoDB or MySQL |

The AI assistance described here is based on custom algorithmic logic; an external AI model or trained machine-learning system is not specified.

### Repository structure

```text
NeoGarden-Enhanced/
├── frontend/       # Client-side interface and design interactions
├── backend/        # Server-side APIs and application logic
├── README.md       # Project documentation
└── ...             # Project assets and configuration
```

## Getting Started

### Prerequisites

Install [Node.js](https://nodejs.org/), npm (included with Node.js), and [Git](https://git-scm.com/).

### 1. Clone the repository

```bash
git clone https://github.com/karthikgoud24/NeoGarden-Enhanced.git
cd NeoGarden-Enhanced
```

### 2. Start the backend

In your first terminal, run:

```bash
cd backend
npm install
npm start
```

Expected backend address: **http://localhost:5000**

Keep this terminal running while using the application.

### 3. Start the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
npm start
```

If the frontend uses a development script instead, run:

```bash
npm run dev
```

Expected frontend address: **http://localhost:3000** (or the address printed in the terminal).

> Frontend commands depend on the scripts defined in `frontend/package.json`. Use `npm run` to list available scripts. If the frontend is configured as a static site, a local static server may be required instead.

### 4. Design your garden

1. Open the frontend in your browser.
2. Select **Design Now** to enter the designer.
3. Define your plot and choose plants from the library.
4. Place plants manually or use smart design suggestions.
5. Refine the arrangement by removing unwanted elements.

## Release History

| Capability | Release 1 | Final submission |
| :--- | :---: | :---: |
| Landing page and designer navigation | ✅ | ✅ |
| Basic design canvas and plant placement | ✅ | ✅ |
| Initial plant library | ✅ | Enhanced |
| Basic scrolling and UI | ✅ | Enhanced |
| Frontend–backend foundation | ✅ | Integrated |
| Smart suggestions and auto placement | — | ✅ |
| Plant removal | — | ✅ |
| Enhanced tree and plant graphics | — | ✅ |
| Refined animations and responsiveness | — | ✅ |

**Final submission status:** All planned submission features are reported as completed. No pending submission features (NIL).

## Team & Contributions

This project was developed collaboratively by five team members. All members contributed equally across planning, implementation, integration, testing, and documentation. The areas below highlight individual participation without implying exclusive ownership.

| Team member | Roll number | Contribution areas |
| :--- | :--- | :--- |
| Karthik | CS24B011 | Frontend layout, AI integration, backend routes, testing, documentation |
| Rohan | CS24B007 | Frontend components, API design, suggestion flow, plant library, bug fixes |
| Thrinesh | CS24B017 | Plant data modeling, UI enhancements, backend integration, validation |
| Harshith | CS24B019 | Canvas interactions, placement and removal, performance, testing |
| Santosh | CS24B050 | Animations, graphics, frontend–backend connectivity, report preparation |

## Future Scope

The following are potential extensions beyond the completed submission scope:

- Persistent design saving and loading.
- User accounts and personalized design collections.
- Database-backed plant metadata and design storage.
- Design analytics and more advanced recommendation algorithms.

## Conclusion

NeoGarden Enhanced brings together interactive landscape planning, intelligent design assistance, and an improved visual interface in a modular web application. The final submission builds on the initial release with automatic plant placement, editable layouts, an expanded plant library, and integrated frontend–backend functionality.

---


<div align="center">

**NeoGarden Enhanced** · Designed and developed collaboratively

[View Repository](https://github.com/karthikgoud24/NeoGarden-Enhanced)

</div>
