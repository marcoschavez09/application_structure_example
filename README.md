# Application Repository (`application` or `app`)

**Purpose:** Application source code (Vue.js Frontend + Node.js Backend)

**Contents:**
- Frontend code (Vue.js)
- Backend code (Node.js)
- Application CI/CD pipelines

**Branching Strategy:** Should be **consistent** with infrastructure (GitHub Flow recommended)

**Example Structure:**
```
application_structure_example/
├── frontend_application/          # Vue.js SPA
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│   ├── pipelines/
│   │   ├── azure-pipelines-cicd-frontend.yml
├── backend/           # Node.js API
│   ├── src/
│   ├── package.json
│   └── server.js
│   ├── pipelines/
│   │   ├── azure-pipelines-cicd-frontend.yml