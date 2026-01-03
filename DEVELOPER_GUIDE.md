# Uptime Kuma Developer Guide

Welcome! This guide is designed to help new developers understand the Uptime Kuma project structure, set up their development environment, and contribute new features. Whether you're just getting started or looking to implement a new feature, this guide will walk you through everything you need to know.

## Table of Contents

1. [Quick Start on Ubuntu](#quick-start-on-ubuntu)
2. [Recommended Tools and Software](#recommended-tools-and-software)
3. [Project Architecture Overview](#project-architecture-overview)
4. [Database Connection and Setup](#database-connection-and-setup)
5. [Development Workflow](#development-workflow)
6. [Adding New Features](#adding-new-features)
7. [Troubleshooting](#troubleshooting)
8. [Code Style and Conventions](#code-style-and-conventions)

---

## Quick Start on Ubuntu

### System Requirements

Before you begin, ensure your Ubuntu system meets these requirements:

- **Ubuntu Version**: 18.04 LTS or later
- **Node.js**: v20.4.0 or later
- **npm**: v9.3 or later
- **Git**: Latest version
- **RAM**: 2GB minimum (4GB+ recommended)
- **Disk Space**: 1GB for dependencies and database

### Step 1: Install Prerequisites

Open your terminal and install the required software:

```bash
# Update system packages
sudo apt update
sudo apt upgrade -y

# Install Node.js (v20.x LTS)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installation
node --version  # Should be v20.4.0 or later
npm --version   # Should be v9.3 or later

# Install Git
sudo apt install -y git

# Install build essential (needed for some npm packages)
sudo apt install -y build-essential python3
```

### Step 2: Clone the Repository

```bash
# Clone the repository
git clone https://github.com/louislam/uptime-kuma.git
cd uptime-kuma

# Or if you're working on a fork
git clone https://github.com/YOUR_USERNAME/uptime-kuma.git
cd uptime-kuma
```

### Step 3: Install Dependencies

```bash
# Install all npm dependencies
npm ci

# This installs exact versions specified in package-lock.json
# Note: 'npm ci' is preferred over 'npm install' for development
```

### Step 4: Run the Development Server

The development server runs both backend and frontend concurrently:

```bash
# Start development server
npm run dev

# The server will:
# - Start backend on http://localhost:3001
# - Start frontend dev server on http://localhost:3000
# - Auto-reload on file changes
```

### Step 5: Access the Application

Open your browser and navigate to:

```
http://localhost:3000
```

You should see the Uptime Kuma login page. On first run, you'll need to create an admin account.

### Troubleshooting First Run

If you encounter issues:

```bash
# Clear node_modules and reinstall
rm -rf node_modules
npm ci

# Remove development database
rm -f db/kuma.db

# Try running again
npm run dev
```

---

## Recommended Tools and Software

### Essential Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **Visual Studio Code** | Code editor | Download from https://code.visualstudio.com/ |
| **Git** | Version control | `sudo apt install git` |
| **Node.js** | JavaScript runtime | `curl -fsSL https://deb.nodesource.com/setup_20.x \| sudo -E bash - && sudo apt install nodejs` |
| **npm** | Package manager | Comes with Node.js |

### Recommended VS Code Extensions

Install these extensions in VS Code for better development experience:

```
ESLint              - dbaeumer.vscode-eslint
Stylelint           - stylelint.vscode-stylelint
Prettier            - esbenp.prettier-vscode
Vue - Official      - Vue.vuejs.vue
Thunder Client      - rangav.vscode-thunder-client (for API testing)
SQLite Viewer       - alexcvzz.vscode-sqlite
```

Or install from command line:

```bash
code --install-extension dbaeumer.vscode-eslint
code --install-extension stylelint.vscode-stylelint
code --install-extension esbenp.prettier-vscode
code --install-extension Vue.vuejs.vue
code --install-extension rangav.vscode-thunder-client
code --install-extension alexcvzz.vscode-sqlite
```

### Database Management Tools

For viewing and managing the SQLite database during development:

**Option 1: DBeaver Community (Recommended)**
```bash
# Install DBeaver
sudo apt install dbeaver-ce

# Or download from: https://dbeaver.io/download/
```

**Option 2: SQLite Online Viewer**
- Use VS Code extension: Alex Czvzz.vscode-sqlite
- Or web-based: https://sqliteviewer.app/

**Option 3: Command Line**
```bash
# Install sqlite3 CLI
sudo apt install sqlite3

# Open the database
sqlite3 db/kuma.db

# Useful commands:
# .tables          - List all tables
# .schema          - Show table structure
# SELECT * FROM users;  - View users
```

### Browser Tools

- **Chrome DevTools** (Built-in) - Inspect UI and debug frontend
- **Vue DevTools** - Install Chrome extension for Vue.js debugging
- **Network Tab** - Monitor WebSocket and API calls

---

## Project Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────┐
│           Browser / Client (Vue.js SPA)         │
│         http://localhost:3000                   │
└────────┬──────────────────────────┬─────────────┘
         │                          │
    REST API (HTTP)      WebSocket (Socket.io)
         │                          │
┌────────▼──────────────────────────▼─────────────┐
│     Express.js Server (Node.js)                 │
│      http://localhost:3001                     │
├───────────────────────────────────────────────┤
│ Routes & Socket Handlers                      │
│ - REST API endpoints (/api/*)                │
│ - WebSocket events (real-time updates)       │
│ - File serving (static assets, dist/)        │
├───────────────────────────────────────────────┤
│ Business Logic                                 │
│ - Monitor execution & checking                │
│ - Notification sending                        │
│ - Database operations                         │
│ - Uptime calculations                         │
├───────────────────────────────────────────────┤
│ Database Layer (Redbean-node ORM)            │
└────────┬──────────────────────────┬──────────┘
         │                          │
    SQLite (default)     MariaDB/PostgreSQL/
                         MongoDB/MSSQL
```

### Directory Structure

```
uptime-kuma/
├── server/                      # Backend (Node.js/Express)
│   ├── model/                  # Database models
│   │   ├── monitor.js          # Monitor model
│   │   ├── heartbeat.js        # Status check results
│   │   ├── user.js             # User accounts
│   │   ├── notification.js     # Notification configs
│   │   └── ...
│   │
│   ├── monitor-types/          # Different monitor implementations
│   │   ├── http.js             # HTTP/HTTPS monitoring
│   │   ├── tcp.js              # TCP port monitoring
│   │   ├── ping.js             # ICMP ping
│   │   ├── dns.js              # DNS query
│   │   ├── docker.js           # Docker container
│   │   ├── mqtt.js             # MQTT broker
│   │   ├── mongodb.js          # MongoDB database
│   │   └── ... (15+ monitor types)
│   │
│   ├── notification-providers/  # 90+ notification services
│   │   ├── email.js            # Email via SMTP
│   │   ├── telegram.js         # Telegram bot
│   │   ├── discord.js          # Discord webhook
│   │   ├── slack.js            # Slack webhook
│   │   ├── teams.js            # Microsoft Teams
│   │   └── ... (85+ providers)
│   │
│   ├── routers/                # Express routes
│   │   ├── api-router.js       # Main API endpoints
│   │   ├── status-page-router.js  # Public status pages
│   │   └── ...
│   │
│   ├── socket-handlers/        # WebSocket event handlers
│   │   ├── api-key-handler.js
│   │   ├── chart-data-handler.js
│   │   ├── monitor-handler.js
│   │   ├── database-handler.js
│   │   └── ...
│   │
│   ├── jobs/                   # Background jobs
│   │   ├── cleanup.js          # Database cleanup
│   │   ├── plugin.js           # Plugin management
│   │   └── ...
│   │
│   ├── modules/                # Custom utilities
│   │   └── apicache/           # Caching middleware
│   │
│   ├── server.js               # Main entry point
│   ├── uptime-kuma-server.js   # Core server class
│   ├── database.js             # Database abstraction
│   ├── notification.js         # Notification engine
│   ├── prometheus.js           # Prometheus metrics
│   └── config.js               # Configuration loading
│
├── src/                        # Frontend (Vue.js)
│   ├── components/             # Reusable Vue components
│   │   ├── MonitorList.vue     # Display monitors
│   │   ├── NotificationDialog.vue  # Notification UI
│   │   ├── HeartbeatBar.vue    # Status timeline
│   │   ├── PingChart.vue       # Response time chart
│   │   └── ... (40+ components)
│   │
│   ├── pages/                  # Full page components
│   │   ├── Dashboard.vue       # Main dashboard
│   │   ├── EditMonitor.vue     # Monitor editor
│   │   ├── Settings.vue        # User settings
│   │   ├── StatusPage.vue      # Public status page
│   │   ├── Maintenance.vue     # Maintenance windows
│   │   └── ...
│   │
│   ├── lang/                   # Internationalization (i18n)
│   │   ├── en.json             # English translations
│   │   ├── es.json             # Spanish translations
│   │   └── ... (30+ languages)
│   │
│   ├── mixins/                 # Shared component logic
│   │   └── socket.js           # WebSocket handling, state management
│   │
│   ├── router.js               # Vue Router configuration
│   ├── main.js                 # Frontend entry point
│   ├── i18n.js                 # i18n setup
│   └── util.ts                 # Shared utilities
│
├── db/                         # Database
│   ├── knex_migrations/        # Database migrations (18+ files)
│   │   ├── 2023-08-16_*.js    # Initial schema
│   │   ├── 2024-01-*.js       # Feature additions
│   │   └── ...
│   ├── knex_init_db.js        # Database initialization
│   └── kuma.db                # SQLite database file (generated)
│
├── config/                     # Configuration files
│   ├── vite.config.js          # Frontend build config
│   ├── playwright.config.js    # E2E test config
│   └── jest-backend.config.js  # Backend test config
│
├── test/                       # Tests
│   ├── backend-test/           # Backend unit tests
│   ├── e2e/                    # End-to-end tests (Playwright)
│   └── manual-test-*/          # Manual test utilities
│
├── docker/                     # Docker files
│   ├── dockerfile              # Multi-stage Docker build
│   └── docker-compose-dev.yml  # Development docker-compose
│
├── extra/                      # Utility scripts
│   ├── release/                # Release automation
│   ├── healthcheck.go          # Docker healthcheck
│   └── push-examples/          # Push API examples
│
├── package.json                # npm dependencies & scripts
├── tsconfig.json               # TypeScript configuration
├── .editorconfig               # Editor configuration
├── .eslintrc.json              # ESLint rules
├── .stylelintrc.json           # Stylelint rules
└── README.md                   # Project documentation
```

### Technology Stack Details

#### Backend Stack

```
Node.js (v20.4.0+)
├── Express.js (Web framework)
│   ├── Socket.io (Real-time WebSocket)
│   ├── Redbean-node (ORM for database)
│   ├── Knex.js (Query builder & migrations)
│   ├── axios (HTTP client)
│   ├── jsonwebtoken (JWT authentication)
│   └── bcryptjs (Password hashing)
│
├── Database Support
│   ├── SQLite (default, built-in)
│   ├── MariaDB/MySQL
│   ├── PostgreSQL
│   ├── MongoDB
│   └── MSSQL
│
├── Utilities
│   ├── dayjs (Date/time handling)
│   ├── nodemailer (Email sending)
│   ├── mqtt (MQTT protocol)
│   ├── kafkajs (Kafka integration)
│   ├── prom-client (Prometheus metrics)
│   └── redis (Caching)
│
└── Development Tools
    ├── ESLint (Code linting)
    ├── Stylelint (CSS linting)
    └── Playwright (E2E testing)
```

#### Frontend Stack

```
Vue 3 (Latest)
├── Vite (Build tool & dev server)
├── Vue Router (Page routing)
├── Vue i18n (Internationalization)
├── Socket.io Client (Real-time updates)
├── Bootstrap 5 (UI framework)
├── Chart.js (Data visualization)
└── Sass/SCSS (Styling)
```

### Data Flow: How a Monitor Check Works

```
1. SCHEDULER TRIGGER
   └─> Croner scheduler triggers monitor check every N seconds

2. MONITOR EXECUTION
   └─> Monitor.check() called
       └─> Type-specific check (HTTP, TCP, Ping, DNS, etc.)
           └─> Returns status: UP/DOWN, response time, error message

3. RESULT STORAGE
   └─> Heartbeat created in database
       ├─> Monitor ID
       ├─> Status (UP=1, DOWN=0, PENDING=2)
       ├─> Response time
       ├─> Error message
       └─> Timestamp

4. CALCULATIONS
   └─> UptimeCalculator updates:
       ├─> Uptime percentage
       ├─> Total downtime
       └─> Statistics

5. REAL-TIME UPDATE
   └─> Socket.io broadcasts to all connected clients:
       ├─> New heartbeat received
       ├─> Uptime updated
       └─> Chart data refreshed

6. NOTIFICATION TRIGGER
   └─> If status changed (UP→DOWN or DOWN→UP):
       └─> Notification.send()
           └─> Send via all enabled providers:
               ├─> Email
               ├─> Telegram
               ├─> Discord
               ├─> Slack
               └─> ... (90+ providers)

7. METRICS EXPORT
   └─> Prometheus metrics updated:
       ├─> uptime_kuma_monitor_status
       ├─> uptime_kuma_response_time
       └─> ... (other metrics)
```

---

## Database Connection and Setup

### Understanding the Database Architecture

Uptime Kuma uses **Redbean-node** as its ORM (Object-Relational Mapping), which provides a database abstraction layer supporting multiple database types.

### Supported Databases

1. **SQLite** (Default)
   - File-based database
   - Zero configuration
   - Perfect for development
   - Location: `db/kuma.db`

2. **MariaDB/MySQL**
   - Full-featured relational database
   - Best for production with large deployments

3. **PostgreSQL**
   - Enterprise-grade database
   - Good for production

4. **MongoDB**
   - Document-based database
   - Alternative NoSQL option

5. **MSSQL**
   - Microsoft SQL Server support

### Database Configuration

The database configuration is stored in `db-config.json`. On first run, a setup wizard will help you configure it.

#### For Development (SQLite - Recommended)

No configuration needed! SQLite will automatically create `db/kuma.db` on first run.

#### For Custom Database Configuration

Create or edit `db-config.json` in the project root:

```json
{
  "type": "sqlite",
  "filename": "db/kuma.db"
}
```

**For MariaDB/MySQL:**
```json
{
  "type": "mariadb",
  "hostname": "localhost",
  "port": 3306,
  "database": "uptime_kuma",
  "username": "root",
  "password": "password",
  "ssl": false
}
```

**For PostgreSQL:**
```json
{
  "type": "postgres",
  "hostname": "localhost",
  "port": 5432,
  "database": "uptime_kuma",
  "username": "postgres",
  "password": "password",
  "ssl": false
}
```

### Accessing the Database

#### Using SQLite CLI

```bash
# Open SQLite database
sqlite3 db/kuma.db

# Useful commands:
.tables                                    # List all tables
.schema users                              # Show users table structure
SELECT COUNT(*) FROM monitors;             # Count monitors
SELECT * FROM users;                       # List all users
SELECT * FROM heartbeat ORDER BY time DESC LIMIT 10;  # Recent status checks
.quit                                      # Exit
```

#### Using DBeaver GUI

1. Open DBeaver
2. Create new database connection:
   - Database: SQLite
   - Path: `/path/to/uptime-kuma/db/kuma.db`
3. Click "Test Connection" then "Finish"
4. Browse tables visually

#### Accessing from Node.js Code

The database is accessed through models:

```javascript
// In backend code (server/)
const { Monitor } = require("./model/monitor");
const { Heartbeat } = require("./model/heartbeat");

// Get all monitors
const monitors = await Monitor.findAll();

// Get a specific monitor
const monitor = await Monitor.findById(1);

// Create a new monitor
const newMonitor = new Monitor();
newMonitor.name = "My API";
newMonitor.type = "http";
newMonitor.url = "https://api.example.com";
await newMonitor.save();

// Query heartbeats
const heartbeats = await Heartbeat.where("monitor_id", 1)
  .orderBy("time", "DESC")
  .limit(100)
  .get();
```

### Database Schema Overview

The main tables you'll work with:

```sql
-- Users table
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  username VARCHAR UNIQUE NOT NULL,
  password VARCHAR NOT NULL,
  twofa_secret VARCHAR,
  ...
);

-- Monitors table
CREATE TABLE monitors (
  id INTEGER PRIMARY KEY,
  name VARCHAR NOT NULL,
  type VARCHAR NOT NULL,           -- 'http', 'tcp', 'ping', 'dns', etc.
  url VARCHAR,
  method VARCHAR DEFAULT 'GET',
  interval INTEGER DEFAULT 60,     -- Check interval in seconds
  timeout INTEGER DEFAULT 48,      -- Timeout in seconds
  status INTEGER DEFAULT 0,        -- 0=DOWN, 1=UP, 2=PENDING
  ...
);

-- Heartbeats (status check results)
CREATE TABLE heartbeats (
  id INTEGER PRIMARY KEY,
  monitor_id INTEGER NOT NULL,
  status INTEGER NOT NULL,         -- 0=DOWN, 1=UP, 2=PENDING
  time INTEGER NOT NULL,           -- Unix timestamp
  response_time INTEGER,           -- Response time in ms
  msg VARCHAR,                     -- Error message or success message
  ...
);

-- Notifications
CREATE TABLE notifications (
  id INTEGER PRIMARY KEY,
  name VARCHAR NOT NULL,
  type VARCHAR NOT NULL,           -- 'email', 'telegram', 'discord', etc.
  enabled BOOLEAN DEFAULT 0,
  config VARCHAR,                  -- JSON config
  ...
);

-- API Keys
CREATE TABLE api_keys (
  id INTEGER PRIMARY KEY,
  name VARCHAR NOT NULL,
  key VARCHAR UNIQUE NOT NULL,
  ...
);

-- Status Pages
CREATE TABLE status_page (
  id INTEGER PRIMARY KEY,
  slug VARCHAR UNIQUE NOT NULL,
  title VARCHAR,
  ...
);
```

### Database Migrations

Migrations handle database schema changes over time.

**Running migrations automatically:**
```bash
# Migrations run automatically on startup
npm run dev
```

**Running manually:**
```bash
# List pending migrations
npm run db-migrate -- --list

# Run pending migrations
npm run db-migrate -- --up
```

**Creating a new migration:**
```bash
# Create a new migration file
npm run db-create-migration -- --name add_new_column

# Edit the file in db/knex_migrations/
# Then run: npm run dev
```

---

## Development Workflow

### 1. Creating a Development Branch

```bash
# Create and checkout a new feature branch
git checkout -b feature/your-feature-name

# Or bug fix branch
git checkout -b fix/bug-description
```

**Naming conventions:**
- Features: `feature/feature-description`
- Bug fixes: `fix/bug-description`
- Improvements: `improvement/description`
- Documentation: `docs/what-changed`

### 2. Making Changes

#### Backend Changes

Backend code is in `server/` directory.

Example: Adding a new endpoint
```javascript
// File: server/routers/api-router.js
router.get("/api/status", (req, res) => {
  res.json({ status: "OK", timestamp: Date.now() });
});
```

#### Frontend Changes

Frontend code is in `src/` directory.

Example: Adding a new component
```vue
<!-- File: src/components/MyComponent.vue -->
<template>
  <div class="my-component">
    <h1>{{ title }}</h1>
  </div>
</template>

<script>
export default {
  name: "MyComponent",
  data() {
    return {
      title: "Hello, Uptime Kuma!"
    };
  }
};
</script>

<style scoped>
.my-component {
  padding: 20px;
}
</style>
```

### 3. Running Development Server

#### Both Frontend & Backend Together
```bash
npm run dev
```
- Backend: http://localhost:3001
- Frontend: http://localhost:3000

#### Frontend Only (with existing backend)
```bash
npm run start-frontend-dev
```

#### Backend Only (with frontend running separately)
```bash
npm run start-server-dev
```

#### Backend in Watch Mode (Auto-restart on changes)
```bash
npm run start-server-dev:watch
```

### 4. Testing Your Changes

#### Manual Testing

1. Open http://localhost:3000 in browser
2. Use Chrome DevTools (F12) to inspect:
   - Network tab for API calls
   - Console for JavaScript errors
   - Application tab for local storage

#### Running Tests

```bash
# Build and run all tests
npm run build
npm test

# Run only backend tests
npm run test-backend

# Run only E2E tests
npm run test-e2e

# Run specific test file
npm run test-backend -- test/backend-test/specific-test.mjs
```

#### Linting

```bash
# Check JavaScript and Vue files
npm run lint:js

# Check CSS/SCSS files
npm run lint:style

# Fix linting issues automatically
npm run lint:js -- --fix
```

### 5. Committing Changes

```bash
# Check what changed
git status

# Stage all changes
git add .

# Or stage specific files
git add server/my-changes.js src/components/MyComponent.vue

# Commit with descriptive message
git commit -m "feat: add new monitoring feature

- Added HTTP endpoint for status
- Created new component for UI
- Updated tests"

# Push to your branch
git push origin feature/your-feature-name
```

**Commit message format:**
```
<type>: <subject>

<body>

<footer>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation
- `style:` - Formatting (no functional change)
- `refactor:` - Code restructuring
- `test:` - Test additions/changes
- `chore:` - Dependency updates, build changes

---

## Adding New Features

### Feature: Adding a New Monitor Type

Monitor types are stored in `server/monitor-types/` directory. Each monitor type checks a specific service.

**Steps:**

1. **Create the monitor type file:**

```javascript
// File: server/monitor-types/my-monitor.js
const { MonitorType } = require("../monitor-type");

class MyMonitor extends MonitorType {
  /**
   * Check the service
   * @param {Object} heartbeat - Heartbeat object to update
   * @returns {Promise<void>}
   */
  async check(heartbeat) {
    try {
      // Your check logic here
      const result = await this.performCheck();

      // Set success
      heartbeat.msg = `Check successful: ${result}`;
      heartbeat.status = "UP";
    } catch (error) {
      // Throw error to mark as DOWN
      throw new Error(`Check failed: ${error.message}`);
    }
  }

  async performCheck() {
    // Implement your specific check logic
    return "success";
  }
}

module.exports = MyMonitor;
```

2. **Register the monitor type:**

Edit `server/uptime-kuma-server.js`:
```javascript
// Add to the load() method
const MyMonitor = require("./monitor-types/my-monitor");
MonitorType.add("my-monitor-type", MyMonitor);
```

3. **Add frontend UI:**

Edit `src/pages/EditMonitor.vue`:
```vue
<option value="my-monitor-type">My Monitor Type</option>
```

Add configuration fields for your monitor type.

4. **Update database schema if needed:**

Create a migration in `db/knex_migrations/`.

5. **Test:**

```bash
npm run dev
# Create a new monitor and select your new type
```

### Feature: Adding a New Notification Provider

Notification providers are in `server/notification-providers/` directory.

**Steps:**

1. **Create the provider file:**

```javascript
// File: server/notification-providers/my-provider.js
const { Notification } = require("./notification");

class MyProvider extends Notification {
  /**
   * Send notification
   * @param {Object} notification - Notification config
   * @param {Object} monitorJSON - Monitor data
   * @param {Object} heartbeatJSON - Heartbeat data
   * @returns {Promise<void>}
   */
  async send(notification, monitorJSON, heartbeatJSON) {
    const payload = this.buildPayload(notification, monitorJSON, heartbeatJSON);

    try {
      const response = await axios.post("https://api.myprovider.com/send", payload);

      if (response.status !== 200) {
        throw new Error(`Request failed with status ${response.status}`);
      }
    } catch (error) {
      this.throwGeneralAxiosError(error);
    }
  }

  buildPayload(notification, monitorJSON, heartbeatJSON) {
    const status = heartbeatJSON?.status === 1 ? "UP" : "DOWN";
    return {
      title: `[${status}] ${monitorJSON?.name || "Monitor"}`,
      message: heartbeatJSON?.msg || "Status changed",
      timestamp: Date.now()
    };
  }
}

module.exports = MyProvider;
```

2. **Register the provider:**

Edit `server/notification.js`:
```javascript
// Add to the load() method
const MyProvider = require("./notification-providers/my-provider");
Notification.add("my-provider", MyProvider);
```

3. **Add frontend UI:**

Create `src/components/notifications/MyProvider.vue`:
```vue
<template>
  <div>
    <div class="mb-3">
      <label for="my-provider-key" class="form-label">{{ $t("API Key") }}</label>
      <HiddenInput
        id="my-provider-key"
        v-model="notification.notificationData.apiKey"
        :required="true"
      />
    </div>
  </div>
</template>

<script>
import HiddenInput from "../HiddenInput.vue";

export default {
  components: { HiddenInput },
  props: {
    notification: Object
  }
};
</script>
```

4. **Register in notification dialog:**

Edit `src/components/NotificationDialog.vue`:
```javascript
import MyProvider from "./notifications/MyProvider.vue";

// Add to globalNotificationProviders
globalNotificationProviders: {
  "my-provider": {
    name: "My Provider",
    component: MyProvider,
    oneConfigOnly: false,
    regional: false
  }
}
```

5. **Add translations:**

Edit `src/lang/en.json`:
```json
{
  "API Key": "API Key",
  "My Provider": "My Provider",
  "Enter your API key": "Enter your API key"
}
```

6. **Test:**

```bash
npm run dev
# Go to Settings > Notifications
# Add a new notification with your new provider
# Click test button to verify
```

### Feature: Adding a New API Endpoint

API endpoints are in `server/routers/`.

**Steps:**

1. **Add the endpoint:**

Edit `server/routers/api-router.js`:
```javascript
// GET endpoint
router.get("/api/my-endpoint", (req, res) => {
  res.json({ message: "Hello from API" });
});

// POST endpoint
router.post("/api/my-endpoint", (req, res) => {
  const data = req.body;
  // Process data
  res.json({ success: true, data });
});

// With parameters
router.get("/api/monitors/:id/status", (req, res) => {
  const monitorId = req.params.id;
  // Get monitor status
  res.json({ monitorId, status: "UP" });
});
```

2. **Add error handling:**

```javascript
router.get("/api/safe-endpoint", async (req, res) => {
  try {
    const result = await someAsyncOperation();
    res.json({ success: true, data: result });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: error.message
    });
  }
});
```

3. **Test with Thunder Client or curl:**

```bash
# GET request
curl http://localhost:3001/api/my-endpoint

# POST request
curl -X POST http://localhost:3001/api/my-endpoint \
  -H "Content-Type: application/json" \
  -d '{"key":"value"}'
```

### Feature: Adding Frontend Page

Pages are in `src/pages/`.

**Steps:**

1. **Create the page:**

```vue
<!-- File: src/pages/MyPage.vue -->
<template>
  <div class="page-container">
    <h1>{{ $t("My Page Title") }}</h1>
    <div class="content">
      <!-- Your UI here -->
    </div>
  </div>
</template>

<script>
import { defineComponent } from "vue";

export default defineComponent({
  name: "MyPage",
  data() {
    return {
      // Your component state
    };
  },
  computed: {
    // Computed properties
  },
  methods: {
    // Methods
  },
  mounted() {
    // Lifecycle hook
  }
});
</script>

<style scoped>
.page-container {
  padding: 20px;
}
</style>
```

2. **Add to router:**

Edit `src/router.js`:
```javascript
import MyPage from "./pages/MyPage.vue";

const routes = [
  {
    path: "/my-page",
    component: MyPage,
    meta: {
      title: "My Page"
    }
  }
];
```

3. **Add menu item:**

Edit `src/layouts/MainLayout.vue` or appropriate layout file to add navigation link.

4. **Add translations:**

Edit `src/lang/en.json`:
```json
{
  "My Page Title": "My Page Title"
}
```

### Feature: Using WebSockets for Real-time Updates

Socket handlers are in `server/socket-handlers/`.

**Server side (Backend):**

```javascript
// server/socket-handlers/my-handler.js
module.exports = (io, socket) => {
  // Listen for events from client
  socket.on("myEvent", async (data, callback) => {
    try {
      const result = await processData(data);
      callback({ success: true, data: result });
    } catch (error) {
      callback({ success: false, message: error.message });
    }
  });

  // Send event to specific socket
  socket.emit("myEventResponse", { message: "Hello from server" });

  // Broadcast to all connected clients
  io.emit("broadcastEvent", { message: "Broadcast to all" });
};
```

**Client side (Frontend):**

```javascript
// In Vue component
import { io } from "socket.io-client";

export default {
  data() {
    return {
      socket: null
    };
  },
  mounted() {
    // Connect to WebSocket
    this.socket = io("http://localhost:3001");

    // Listen for events
    this.socket.on("myEventResponse", (data) => {
      console.log("Received:", data);
    });

    this.socket.on("broadcastEvent", (data) => {
      console.log("Broadcast:", data);
    });
  },
  methods: {
    sendEvent() {
      // Send event to server
      this.socket.emit("myEvent", { message: "Hello from client" }, (response) => {
        console.log("Response:", response);
      });
    }
  },
  beforeUnmount() {
    if (this.socket) {
      this.socket.disconnect();
    }
  }
};
</script>
```

---

## Troubleshooting

### Common Issues and Solutions

#### Issue: Port already in use

```
Error: listen EADDRINUSE: address already in use :::3001
```

**Solution:**
```bash
# Find process using port 3001
lsof -i :3001

# Kill the process
kill -9 <PID>

# Or use different port
UPTIME_KUMA_PORT=3002 npm run dev
```

#### Issue: Node.js version mismatch

```
Error: The current Node version (v16.0.0) does not meet the requirements (>=20.4.0)
```

**Solution:**
```bash
# Check your Node version
node --version

# Update Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Verify
node --version
```

#### Issue: npm install failures

```
npm ERR! code ERESOLVE
npm ERR! ERESOLVE could not resolve dependency peer
```

**Solution:**
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and lock file
rm -rf node_modules package-lock.json

# Reinstall
npm ci
```

#### Issue: Database locked error

```
Error: database is locked
```

**Solution:**
```bash
# Stop all running servers
# Kill any node processes
pkill -f "node server"

# Delete the database lock file if it exists
rm -f db/kuma.db-wal
rm -f db/kuma.db-shm

# Restart
npm run dev
```

#### Issue: Socket.io connection failures

**Check browser console for errors:**
```javascript
// Monitor WebSocket connection
// Open DevTools > Console
io.on('connect_error', (error) => {
  console.error('Socket.io connection error:', error);
});
```

**Solution:**
```bash
# Ensure backend is running
# Check if port 3001 is accessible
curl http://localhost:3001

# Check CORS settings if running on different domains
```

#### Issue: Frontend doesn't reflect backend changes

**Solution:**
```bash
# Hard refresh browser (Ctrl+Shift+R on Linux/Windows, Cmd+Shift+R on Mac)
# Or clear browser cache

# Restart frontend dev server
npm run start-frontend-dev

# Check Network tab in DevTools for 304 or 200 status
```

#### Issue: Linting errors prevent commit

**Solution:**
```bash
# Run linter in fix mode
npm run lint:js -- --fix

# Fix style issues
npm run lint:style -- --fix

# Review remaining issues
npm run lint:js
npm run lint:style
```

---

## Code Style and Conventions

### Naming Conventions

```
JavaScript/TypeScript:   camelCase
  - Variables:           const myVariable
  - Functions:           function myFunction() {}
  - Classes:             class MyClass {}
  - Methods:             object.myMethod()

Database:                snake_case
  - Tables:              CREATE TABLE monitors
  - Columns:             column_name VARCHAR

CSS/SCSS:                kebab-case
  - Classes:             .my-component
  - IDs:                 #my-element

File Names:
  - Components:          MyComponent.vue
  - Modules:             my-module.js
  - Models:              monitor.js
```

### Code Style Requirements

1. **Indentation:** 4 spaces (not tabs)

```javascript
function example() {
    if (true) {
        console.log("4 spaces indentation");
    }
}
```

2. **Semicolons:** Required at end of statements

```javascript
const x = 5;
const y = 10;
```

3. **Quotes:** Single quotes for strings

```javascript
const message = 'Use single quotes';
```

4. **Vue Components:** Use `<script>` with `setup` composition API when possible

```vue
<script setup>
import { ref } from 'vue';

const count = ref(0);
</script>
```

5. **Comments:** Document complex logic

```javascript
/**
 * Calculate uptime percentage
 * @param {Array} heartbeats - Array of heartbeat records
 * @returns {number} Uptime percentage (0-100)
 */
function calculateUptime(heartbeats) {
  const upCount = heartbeats.filter(h => h.status === 1).length;
  return (upCount / heartbeats.length) * 100;
}
```

### ESLint Configuration

ESLint rules are in `.eslintrc.json`. Run before committing:

```bash
# Check for issues
npm run lint:js

# Automatically fix issues
npm run lint:js -- --fix
```

### Stylelint Configuration

CSS/SCSS linting in `.stylelintrc.json`. Run before committing:

```bash
# Check for issues
npm run lint:style

# Automatically fix issues
npm run lint:style -- --fix
```

### Git Hooks

Pre-commit hooks can be set up to automatically run linters:

```bash
# Install husky (optional)
npm install husky --save-dev
npx husky install

# Create pre-commit hook
npx husky add .husky/pre-commit "npm run lint:js && npm run lint:style"
```

### Example Code Structure

```javascript
// File: server/modules/my-module.js

const axios = require('axios');

/**
 * MyModule handles API communication
 */
class MyModule {
    constructor() {
        this.apiUrl = 'https://api.example.com';
        this.timeout = 5000;
    }

    /**
     * Fetch data from API
     * @param {string} endpoint - API endpoint
     * @returns {Promise<Object>} Response data
     * @throws {Error} If request fails
     */
    async fetch(endpoint) {
        try {
            const response = await axios.get(
                `${this.apiUrl}/${endpoint}`,
                { timeout: this.timeout }
            );

            if (response.status !== 200) {
                throw new Error(`Unexpected status: ${response.status}`);
            }

            return response.data;
        } catch (error) {
            throw new Error(`API request failed: ${error.message}`);
        }
    }
}

module.exports = new MyModule();
```

---

## Additional Resources

### Official Documentation
- [Uptime Kuma GitHub](https://github.com/louislam/uptime-kuma)
- [Vue.js 3 Documentation](https://vuejs.org/)
- [Express.js Documentation](https://expressjs.com/)
- [Socket.io Documentation](https://socket.io/docs/)

### Useful Tutorials
- Vue.js composition API: https://vuejs.org/guide/extras/composition-api-faq.html
- Express.js routing: https://expressjs.com/en/guide/routing.html
- Socket.io events: https://socket.io/docs/v4/socket-io-protocol/

### Community
- GitHub Issues: Report bugs and request features
- GitHub Discussions: Ask questions and share ideas
- Contributing Guide: [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Getting Help

### When You're Stuck

1. **Check existing issues:** https://github.com/louislam/uptime-kuma/issues
2. **Search documentation:** Read CONTRIBUTING.md and code comments
3. **Ask on GitHub:** Create an issue or join discussions
4. **Review similar code:** Look at existing monitor types or providers for reference

### Before Creating an Issue

- Search for similar issues
- Check if it's a known issue in the latest version
- Provide clear reproduction steps
- Include error messages and logs
- Share your environment details (OS, Node version)

---

**Happy coding!** 🚀 If you have any questions or suggestions for improving this guide, please open an issue or a discussion on GitHub.
