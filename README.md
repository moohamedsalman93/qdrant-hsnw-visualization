# Qdrant Visualization

Interactive visualizations of Qdrant's Hierarchical Navigable Small World (HNSW) graph algorithm.

## Pages

- **Landing Page** (`index.html`) - Main entry point with links to both visualizations
- **Graph Logic** (`graph-logic.html`) - Interactive HNSW graph visualization with timeline controls
- **Real-World Example** (`real-world.html`) - Movie database search demonstration

## Deployment to Firebase Hosting

### Prerequisites

1. Install Firebase CLI:
```bash
npm install -g firebase-tools
```

2. Login to Firebase:
```bash
firebase login
```

### Initial Setup

1. Initialize Firebase in your project (if not already done):
```bash
firebase init hosting
```

2. When prompted:
   - Select "Use an existing project" or create a new one
   - Set public directory to `.` (current directory)
   - Configure as single-page app: **No** (we have multiple HTML files)
   - Set up automatic builds: **No**

### Deploy

Deploy to Firebase Hosting:
```bash
firebase deploy --only hosting
```

Your site will be live at: `https://YOUR-PROJECT-ID.web.app`

### Local Testing

Test locally before deploying:
```bash
firebase serve
```

Then open `http://localhost:5000` in your browser.

## Technologies

- Three.js - 3D graphics rendering
- Firebase Hosting - Static site hosting

