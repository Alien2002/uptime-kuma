# Uptime Kuma - Module Overview Guide

*A comprehensive technical reference for understanding the Uptime Kuma architecture*

---





## Introduction

**Uptime Kuma** is an open-source, self-hosted monitoring solution built with Node.js and Vue.js. It provides real-time monitoring capabilities for various protocols including HTTP(s), TCP, Ping, DNS, and more. The application leverages Socket.IO for real-time bidirectional communication, enabling instant dashboard updates without page refreshes.

This document provides a comprehensive technical overview of the system architecture, detailing each module's responsibilities, key implementation patterns, and inter-module communication flows.

---

## System Architecture Overview

Uptime Kuma follows a three-tier architecture pattern with real-time communication capabilities:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         UPTIME KUMA ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐         ┌─────────────────┐         ┌───────────┐│
│  │    FRONTEND     │◄───────►│    WEBSOCKET     │◄───────►│  BACKEND  ││
│  │   (Vue 3 SPA)   │  Socket │   (Socket.IO)    │  Socket │ (Node.js) ││
│  │                 │   .IO   │                 │   .IO   │           ││
│  └─────────────────┘         └─────────────────┘         └───────────┘│
│         │                           │                          │      │
│         │                           │                          │      │
│         ▼                           ▼                          ▼      │
│  ┌───────────────────────────────────────────────────────────────────┐│
│  │                         DATA LAYER                                 ││
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐               ││
│  │  │   SQLite    │  │  MariaDB    │  │  redbean    │               ││
│  │  │  (Default)  │  │ (Optional)  │  │    ORM      │               ││
│  │  └─────────────┘  └─────────────┘  └─────────────┘               ││
│  └───────────────────────────────────────────────────────────────────┘│
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Technology Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend** | Vue 3, Vite, Bootstrap 5 | Single-page application |
| **Real-time** | Socket.IO | Bidirectional WebSocket communication |
| **Backend** | Node.js, Express | HTTP server, business logic |
| **ORM** | redbean-node, Knex | Database abstraction |
| **Database** | SQLite / MariaDB | Persistent storage |

### Request Flow

```javascript
// Typical request flow for a monitor check
Monitor.start() → HTTP/TCP/Ping Check → Heartbeat Created
    → Database Store → UptimeCalculator Update
    → WebSocket Emit → Frontend Update → Notification (if status changed)
```

---

## Module 1: Server Bootstrap & Configuration

### Overview

The server bootstrap module handles application initialization, environment validation, and server startup. It serves as the entry point for the entire application lifecycle.

### Initialization Sequence

1. **Node.js Version Validation** - Ensures runtime compatibility
2. **Environment Configuration** - Loads settings from environment variables
3. **Database Connection** - Establishes persistence layer connection
4. **Express Server Setup** - Initializes HTTP/HTTPS server
5. **Socket.IO Initialization** - Configures real-time communication
6. **Monitor Loading** - Restores active monitors from database

### Key Implementation

```javascript
// server/server.js - Entry point
(async () => {
    // Node.js version check
    const requiredVersion = "20.4.0";
    const currentVersion = process.version.replace("v", "");
    
    if (semver.lt(currentVersion, requiredVersion)) {
        throw new Error(`Node.js ${requiredVersion} or higher required`);
    }
    
    // Initialize database
    await Database.connect();
    await Database.patch();
    
    // Start server
    const server = UptimeKumaServer.getInstance();
    await server.start();
})();
```

```javascript
// server/uptime-kuma-server.js - Server class
class UptimeKumaServer {
    static instance = null;
    
    constructor() {
        this.app = express();
        this.httpServer = this.createHTTPServer();
        this.io = new Server(this.httpServer, {
            cors: process.env.NODE_ENV === "development" 
                ? { origin: "*" } 
                : undefined,
        });
        this.monitorList = {};
        this.maintenanceList = {};
    }
    
    static getInstance() {
        if (!UptimeKumaServer.instance) {
            UptimeKumaServer.instance = new UptimeKumaServer();
        }
        return UptimeKumaServer.instance;
    }
}
```

### Configuration Options

| Environment Variable | Default | Description |
|---------------------|---------|-------------|
| `PORT` | 3001 | Server listening port |
| `SSL_KEY` | - | Path to SSL private key |
| `SSL_CERT` | - | Path to SSL certificate |
| `DATA_DIR` | `./data/` | Data storage directory |
| `NODE_ENV` | production | Environment mode |

### Key Files

| File | Responsibility |
|------|----------------|
| `server/server.js` | Application entry point |
| `server/uptime-kuma-server.js` | Server singleton class |
| `server/config.js` | Configuration management |

---

## Module 2: Database Layer

### Overview

The database layer provides persistent storage for all application data using redbean-node ORM with support for SQLite (default) and MariaDB. The layer handles connection management, schema migrations, and data access patterns.

### Database Schema

```
┌─────────────────────────────────────────────────────────────────┐
│                      CORE TABLES                                 │
├─────────────────────────────────────────────────────────────────┤
│  user            - User accounts and credentials                 │
│  monitor         - Monitor configurations                        │
│  heartbeat       - Individual check results                      │
│  notification    - Notification provider configs                 │
│  status_page     - Status page definitions                       │
│  maintenance     - Maintenance schedule configs                  │
├─────────────────────────────────────────────────────────────────┤
│                      AGGREGATE TABLES                             │
├─────────────────────────────────────────────────────────────────┤
│  stat_minutely   - Per-minute uptime aggregates                  │
│  stat_hourly     - Per-hour uptime aggregates                    │
│  stat_daily      - Per-day uptime aggregates                     │
├─────────────────────────────────────────────────────────────────┤
│                      RELATION TABLES                              │
├─────────────────────────────────────────────────────────────────┤
│  monitor_notification - Monitor to notification mapping          │
│  monitor_group       - Monitor to group assignment               │
│  maintenance_monitor - Maintenance to monitor mapping            │
└─────────────────────────────────────────────────────────────────┘
```

### Key Implementation

```javascript
// server/database.js - Connection management
class Database {
    static dataDir = "./data/";
    static dbPath = path.join(this.dataDir, "kuma.db");
    
    static async connect() {
        const R = require("redbean-node");
        
        if (this.dbType === "sqlite") {
            await R.setup("sqlite", {
                filename: this.dbPath,
            });
        } else if (this.dbType === "mariadb") {
            await R.setup("mariadb", {
                host: this.mariadbHost,
                port: this.mariadbPort,
                user: this.mariadbUser,
                password: this.mariadbPassword,
                database: this.mariadbDatabase,
            });
        }
        
        // Run migrations
        await this.patch();
    }
    
    static async patch() {
        for (const migration of this.patchList) {
            if (!await this.isPatchApplied(migration.id)) {
                await migration.func();
                await this.markPatchApplied(migration.id);
            }
        }
    }
}
```

```javascript
// Example migration - db/knex_migrations/2023-08-16-0000-create-uptime.js
exports.up = function(knex) {
    return knex.schema
        .createTable("stat_minutely", (table) => {
            table.increments("id").primary();
            table.integer("monitor_id").unsigned().notNullable();
            table.integer("timestamp").notNullable();
            table.float("ping").defaultTo(0);
            table.integer("up").defaultTo(0);
            table.integer("down").defaultTo(0);
            
            table.foreign("monitor_id").references("monitor.id");
            table.unique(["monitor_id", "timestamp"]);
        });
};

exports.down = function(knex) {
    return knex.schema.dropTable("stat_minutely");
};
```

### Data Directory Structure

```
data/
├── kuma.db              # SQLite database file
├── upload/              # User uploaded files
├── screenshot/          # Browser screenshots
├── docker-tls/          # Docker TLS certificates
└── error.log            # Error log file
```

### Key Files

| File | Responsibility |
|------|----------------|
| `server/database.js` | Connection management, migrations |
| `db/knex_init_db.js` | Initial schema for MariaDB |
| `db/knex_migrations/` | Migration scripts |

---

## Module 3: Authentication System

### Overview

The authentication module implements user identity verification through username/password credentials, JWT-based session management, and optional two-factor authentication (2FA) using TOTP (Time-based One-Time Password).

### Authentication Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    AUTHENTICATION FLOW                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Client                          Server                             │
│    │                               │                                │
│    │  1. Login Request             │                                │
│    │  (username, password)         │                                │
│    │──────────────────────────────►│                                │
│    │                               │  2. Verify Credentials         │
│    │                               │  3. Generate JWT               │
│    │  4. Return JWT Token          │                                │
│    │◄──────────────────────────────│                                │
│    │                               │                                │
│    │  5. API Request + JWT         │                                │
│    │──────────────────────────────►│                                │
│    │                               │  6. Validate JWT               │
│    │  7. Response                  │  7. Process Request            │
│    │◄──────────────────────────────│                                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Key Implementation

```javascript
// server/model/user.js - User model with password hashing
class User extends BeanModel {
    static async login(username, password) {
        const user = await R.findOne("user", " username = ? ", [username]);
        
        if (!user) {
            throw new Error("User not found");
        }
        
        // Compare hashed password using bcrypt
        const isMatch = await bcrypt.compare(password, user.password);
        
        if (!isMatch) {
            throw new Error("Invalid password");
        }
        
        return user;
    }
    
    static async generateJWT(user) {
        return jwt.sign(
            {
                id: user.id,
                username: user.username,
            },
            process.env.JWT_SECRET,
            {
                expiresIn: "1d",
            }
        );
    }
}
```

```javascript
// server/server.js - WebSocket login handler
socket.on("login", async (data, callback) => {
    const { username, password, token } = data;
    
    try {
        const user = await User.login(username, password);
        
        // Check 2FA if enabled
        if (user.twofa_status) {
            const valid = await TwoFA.verifyToken(user.twofa_secret, token);
            if (!valid) {
                return callback({ ok: false, msg: "Invalid 2FA token" });
            }
        }
        
        // Generate and return JWT
        const jwtToken = await User.generateJWT(user);
        socket.userID = user.id;
        
        callback({ ok: true, token: jwtToken });
    } catch (error) {
        callback({ ok: false, msg: error.message });
    }
});
```

```javascript
// server/2fa.js - Two-factor authentication
class TwoFA {
    static async generateSecret() {
        return speakeasy.generateSecret({
            name: "Uptime Kuma",
            length: 32,
        });
    }
    
    static async verifyToken(secret, token) {
        return speakeasy.totp.verify({
            secret: secret,
            encoding: "base32",
            token: token,
            window: 2,  // Allow 2 steps tolerance
        });
    }
}
```

### Security Features

| Feature | Implementation | Purpose |
|---------|---------------|---------|
| **Password Hashing** | bcrypt with salt rounds | Prevents plaintext password storage |
| **JWT Tokens** | Signed with secret key | Stateless authentication |
| **2FA (TOTP)** | speakeasy library | Second factor authentication |
| **Rate Limiting** | express-rate-limit | Brute-force attack prevention |
| **Token Expiry** | 24-hour default | Limits exposure from compromised tokens |

### Key Files

| File | Responsibility |
|------|----------------|
| `server/model/user.js` | User model, password hashing, JWT generation |
| `server/2fa.js` | TOTP secret generation and verification |
| `server/server.js` | WebSocket authentication handlers |
| `server/util-server.js` | Login verification middleware |

---

## Module 4: Monitor System

### Overview

The monitor system is the core functionality of Uptime Kuma, responsible for executing periodic health checks against configured targets. It supports multiple monitoring protocols through a plugin-based architecture.

### Supported Monitor Types

| Type | Protocol | Use Case |
|------|----------|----------|
| **HTTP(s)** | HTTP/HTTPS | Website availability, API endpoints |
| **TCP** | TCP socket | Database servers, custom services |
| **Ping** | ICMP | Network connectivity |
| **DNS** | DNS resolution | Domain record verification |
| **Port** | TCP port scan | Port availability |
| **Docker** | Docker API | Container health status |
| **Push** | HTTP push | External monitoring integration |
| **Steam** | Steam API | Game server status |
| **Kafka** | Kafka producer | Message queue testing |
| **Radius** | RADIUS protocol | Authentication server testing |
| **gRPC** | gRPC protocol | Microservice health |

### Monitor Lifecycle

```
┌─────────────────────────────────────────────────────────────────────┐
│                    MONITOR LIFECYCLE                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  start() → beat() → check() → heartbeat → notify() → sleep()       │
│     │        │         │          │          │          │          │
│     │        │         │          │          │          └─ wait    │
│     │        │         │          │          │             interval│
│     │        │         │          │          └─ if status changed  │
│     │        │         │          └─ create heartbeat record       │
│     │        │         └─ execute monitor-type check               │
│     │        └─ interval trigger                                   │
│     └─ initialize monitor                                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Key Implementation

```javascript
// server/model/monitor.js - Monitor class
class Monitor extends BeanModel {
    async start(server) {
        // Initialize Prometheus metrics
        Prometheus.createMetrics(this);
        
        // Start monitoring loop
        this.interval = setInterval(async () => {
            await this.beat();
        }, this.interval * 1000);
        
        // Run first check immediately
        await this.beat();
    }
    
    async beat() {
        const bean = R.dispense("heartbeat");
        bean.monitor_id = this.id;
        bean.time = R.isoDateTimeMillis(dayjs.utc());
        
        try {
            // Execute type-specific check
            if (this.type in monitorTypeList) {
                await monitorTypeList[this.type].check(this, bean, server);
            } else {
                await this.httpCheck(bean);
            }
        } catch (error) {
            bean.status = DOWN;
            bean.msg = error.message;
        }
        
        // Handle retries
        if (bean.status === DOWN && this.maxretries > 0) {
            this.retries++;
            if (this.retries < this.maxretries) {
                bean.status = PENDING;
            }
        } else {
            this.retries = 0;
        }
        
        // Store heartbeat
        await R.store(bean);
        
        // Send notification if status changed
        if (Monitor.isImportantForNotification(...)) {
            await Monitor.sendNotification(...);
        }
        
        // Update WebSocket clients
        io.to(this.user_id).emit("heartbeat", bean.toJSON());
    }
}
```

```javascript
// server/monitor-types/monitor-type.js - Base class
class MonitorType {
    /**
     * Does this monitor type support conditions?
     * @type {boolean}
     */
    supportsConditions = false;
    
    /**
     * Execute the monitoring check
     * @param {Monitor} monitor Monitor configuration
     * @param {Heartbeat} heartbeat Heartbeat to update
     * @param {UptimeKumaServer} server Server instance
     */
    async check(monitor, heartbeat, server) {
        throw new Error("check() must be implemented by subclass");
    }
}
```

```javascript
// server/monitor-types/dns.js - DNS monitor implementation
class DNSMonitorType extends MonitorType {
    supportsConditions = true;
    
    async check(monitor, heartbeat, _server) {
        const dnsResult = await this.dnsResolve(
            monitor.hostname,
            monitor.dns_resolve_server,
            monitor.port,
            monitor.dns_resolve_type
        );
        
        heartbeat.msg = `Resolved: ${JSON.stringify(dnsResult)}`;
        heartbeat.status = UP;
        
        // Evaluate conditions if configured
        if (monitor.conditions) {
            const conditionsMet = this.evaluateConditions(dnsResult, monitor.conditions);
            if (!conditionsMet) {
                heartbeat.status = DOWN;
                heartbeat.msg = "DNS conditions not met";
            }
        }
    }
}
```

### Monitor Configuration Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `interval` | number | 60 | Check interval in seconds |
| `maxretries` | number | 0 | Retries before marking DOWN |
| `timeout` | number | 48 | Request timeout in seconds |
| `retry_interval` | number | 60 | Interval between retries |
| `resendInterval` | number | 0 | Resend notification interval |
| `upsideDown` | boolean | false | Invert status (alert on UP) |

### Key Files

| File | Responsibility |
|------|----------------|
| `server/model/monitor.js` | Monitor model, lifecycle management |
| `server/monitor-types/monitor-type.js` | Base monitor type class |
| `server/monitor-types/*.js` | Protocol-specific implementations |

---

## Module 5: Heartbeat System

### Overview

The heartbeat system records individual monitor check results. Each heartbeat represents a single health check execution, storing status, response time, and diagnostic information. Heartbeats serve as the foundation for uptime calculations and historical analysis.

### Status Constants

```javascript
// src/util.ts - Status definitions
export const UP = 1;          // Service is operational
export const DOWN = 0;        // Service is not responding
export const PENDING = 2;     // Awaiting retry confirmation
export const MAINTENANCE = 3; // Scheduled maintenance window
```

### Heartbeat Data Model

| Field | Type | Description |
|-------|------|-------------|
| `id` | INTEGER | Primary key |
| `monitor_id` | INTEGER | Foreign key to monitor |
| `status` | INTEGER | UP/DOWN/PENDING/MAINTENANCE |
| `msg` | TEXT | Status message or error |
| `ping` | FLOAT | Response time in milliseconds |
| `time` | DATETIME | Check execution timestamp |
| `duration` | INTEGER | Duration since last check (seconds) |
| `important` | BOOLEAN | Status change indicator |
| `down_count` | INTEGER | Consecutive down count |

### Key Implementation

```javascript
// server/model/heartbeat.js - Heartbeat model
class Heartbeat extends BeanModel {
    toJSON() {
        return {
            id: this.id,
            monitorID: this.monitor_id,
            status: this.status,
            msg: this.msg,
            ping: this.ping,
            time: this.time,
            duration: this.duration,
            important: this.important,
        };
    }
    
    async toJSONAsync(opts) {
        const obj = this.toJSON();
        
        // Decompress response data if requested
        if (opts?.decodeResponse && this._response) {
            obj.response = await Heartbeat.decodeResponseValue(this._response);
        }
        
        return obj;
    }
    
    static async decodeResponseValue(response) {
        // Decompress Brotli-compressed response
        const buffer = Buffer.from(response, "base64");
        const decompressed = await brotliDecompress(buffer);
        return decompressed.toString("utf8");
    }
}
```

```javascript
// server/uptime-calculator.js - Uptime calculation
class UptimeCalculator {
    static async getUptimeCalculator(monitorID) {
        // Get or create calculator instance
        let calculator = this.cache.get(monitorID);
        if (!calculator) {
            calculator = new UptimeCalculator(monitorID);
            await calculator.load();
            this.cache.set(monitorID, calculator);
        }
        return calculator;
    }
    
    async update(status, ping) {
        const now = dayjs().utc();
        const timestamp = this.getTimestamp(now);
        
        // Update minutely stats
        await this.updateStat("stat_minutely", timestamp, status, ping);
        
        // Update hourly stats
        const hourlyTimestamp = this.getHourlyTimestamp(now);
        await this.updateStat("stat_hourly", hourlyTimestamp, status, ping);
        
        // Update daily stats
        const dailyTimestamp = this.getDailyTimestamp(now);
        await this.updateStat("stat_daily", dailyTimestamp, status, ping);
        
        return now;
    }
    
    getUptime(duration, type = "minute") {
        // Calculate uptime percentage from aggregated stats
        const stats = this.getStats(duration, type);
        const total = stats.up + stats.down;
        
        if (total === 0) return 0;
        return (stats.up / total) * 100;
    }
}
```

### Uptime Calculation Formula

```
Uptime Percentage = (Time UP) / (Total Time) × 100

Aggregation Levels:
├── Minutely: Rolling 60-minute window
├── Hourly:   Rolling 24-hour window  
└── Daily:    Rolling 30-day window

Example Calculation:
- 24 hours monitored
- 23 hours 30 minutes UP
- 30 minutes DOWN
- Uptime = (23.5 / 24) × 100 = 97.92%
```

### Key Files

| File | Responsibility |
|------|----------------|
| `server/model/heartbeat.js` | Heartbeat model, JSON serialization |
| `server/uptime-calculator.js` | Uptime percentage calculation |
| `server/model/monitor.js` | Heartbeat creation logic |

---

## Module 6: Notification System

### Overview

The notification system provides multi-channel alerting capabilities through a provider-based architecture. It supports 90+ notification services including messaging platforms, email providers, SMS gateways, and webhook integrations.

### Notification Provider Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    NOTIFICATION FLOW                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Monitor Status Change                                              │
│         │                                                           │
│         ▼                                                           │
│  ┌─────────────────┐                                                │
│  │  Notification   │                                                │
│  │    Manager      │                                                │
│  └────────┬────────┘                                                │
│           │                                                         │
│           ▼                                                         │
│  ┌───────────────────────────────────────────────────────┐         │
│  │                 PROVIDER LIST                          │         │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐     │         │
│  │  │Telegram │ │ Discord │ │  SMTP   │ │ Webhook │     │         │
│  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘     │         │
│  │       │           │           │           │           │         │
│  │       ▼           ▼           ▼           ▼           │         │
│  │  [API Call]  [API Call]  [Send Mail] [HTTP POST]      │         │
│  └───────────────────────────────────────────────────────┘         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Key Implementation

```javascript
// server/notification.js - Notification manager
class Notification {
    static providerList = {};
    
    static init() {
        // Register all notification providers
        this.providerList["telegram"] = new Telegram();
        this.providerList["discord"] = new Discord();
        this.providerList["webhook"] = new Webhook();
        this.providerList["smtp"] = new SMTP();
        // ... 90+ providers
    }
    
    static async send(notification, msg, monitorJSON = null, heartbeatJSON = null) {
        const provider = this.providerList[notification.type];
        
        if (!provider) {
            throw new Error(`Unknown notification type: ${notification.type}`);
        }
        
        // Render template with notification data
        if (notification.isDefault === true) {
            msg = await this.applyTemplate(notification, msg, monitorJSON, heartbeatJSON);
        }
        
        // Send through provider
        await provider.send(notification, msg, monitorJSON, heartbeatJSON);
    }
    
    static async applyTemplate(notification, msg, monitorJSON, heartbeatJSON) {
        // Replace template variables
        return msg
            .replace("{{name}}", monitorJSON?.name || "")
            .replace("{{status}}", heartbeatJSON?.status === UP ? "Up" : "Down")
            .replace("{{msg}}", heartbeatJSON?.msg || "")
            .replace("{{ping}}", heartbeatJSON?.ping || "");
    }
}
```

```javascript
// server/notification-providers/notification-provider.js - Base class
class NotificationProvider {
    /**
     * Send notification
     * @param {object} notification Notification configuration
     * @param {string} msg Message to send
     * @param {object} monitorJSON Monitor data
     * @param {object} heartbeatJSON Heartbeat data
     */
    async send(notification, msg, monitorJSON, heartbeatJSON) {
        throw new Error("send() must be implemented by subclass");
    }
    
    /**
     * Render LiquidJS template
     */
    async renderTemplate(template, data) {
        const engine = new Liquid();
        return engine.parseAndRender(template, data);
    }
    
    /**
     * Get Axios config with proxy settings
     */
    getAxiosConfigWithProxy() {
        return {
            proxy: process.env.PROXY ? {
                protocol: "http",
                host: process.env.PROXY_HOST,
                port: process.env.PROXY_PORT,
            } : undefined,
        };
    }
}
```

```javascript
// server/notification-providers/telegram.js - Telegram implementation
class Telegram extends NotificationProvider {
    async send(notification, msg, monitorJSON, heartbeatJSON) {
        const endpoint = notification.telegramBotApiUrl || "https://api.telegram.org";
        const url = `${endpoint}/bot${notification.telegramBotToken}/sendMessage`;
        
        // Escape markdown characters
        const escapedMsg = this.escapeMarkdown(msg);
        
        await axios.post(url, {
            chat_id: notification.telegramChatID,
            text: escapedMsg,
            parse_mode: "MarkdownV2",
            disable_notification: notification.telegramSilentNotification,
        }, this.getAxiosConfigWithProxy());
    }
    
    escapeMarkdown(text) {
        return text.replace(/([_*\[\]()~`>#+\-=|{}.!])/g, "\\$1");
    }
}
```

### Notification Triggers

| Trigger | Condition | Action |
|---------|-----------|--------|
| `DOWN` | Status changes to DOWN | Alert immediately |
| `UP` | Status recovers to UP | Alert immediately |
| `CERT_EXPIRY` | Certificate expiring | Alert based on threshold |
| `RESEND` | Still DOWN after interval | Re-alert periodically |

### Template Variables

| Variable | Description |
|----------|-------------|
| `{{name}}` | Monitor name |
| `{{status}}` | Current status (Up/Down) |
| `{{msg}}` | Status message |
| `{{hostnameOrURL}}` | Target URL |
| `{{ping}}` | Response time (ms) |
| `{{maxretries}}` | Retry count |

### Key Files

| File | Responsibility |
|------|----------------|
| `server/notification.js` | Provider registration, sending logic |
| `server/notification-providers/notification-provider.js` | Base provider class |
| `server/notification-providers/*.js` | Individual provider implementations |

---

## Module 7: WebSocket / Real-time System

### Overview

The WebSocket module implements real-time bidirectional communication between the server and connected clients using Socket.IO. This enables instant dashboard updates without page refreshes, providing a responsive user experience.

### Communication Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                 SOCKET.IO COMMUNICATION FLOW                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐   │
│  │   CLIENT 1  │         │   CLIENT 2  │         │   CLIENT N  │   │
│  │  (Browser)  │         │  (Browser)  │         │  (Browser)  │   │
│  └──────┬──────┘         └──────┬──────┘         └──────┬──────┘   │
│         │                       │                       │          │
│         └───────────────────────┼───────────────────────┘          │
│                                 │                                  │
│                                 ▼                                  │
│                        ┌─────────────────┐                        │
│                        │   Socket.IO     │                        │
│                        │     Server      │                        │
│                        └────────┬────────┘                        │
│                                 │                                  │
│                                 ▼                                  │
│                        ┌─────────────────┐                        │
│                        │  Room Manager   │                        │
│                        │  (user_id based)│                        │
│                        └─────────────────┘                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Key Implementation

```javascript
// server/uptime-kuma-server.js - Socket.IO setup
class UptimeKumaServer {
    constructor() {
        this.io = new Server(this.httpServer, {
            cors: {
                origin: process.env.NODE_ENV === "development" ? "*" : undefined,
            },
        });
        
        // Authentication middleware
        this.io.use(async (socket, next) => {
            const token = socket.handshake.auth.token;
            
            // Validate JWT token
            try {
                const decoded = jwt.verify(token, process.env.JWT_SECRET);
                socket.userID = decoded.id;
                socket.join(decoded.id.toString());  // Join user's room
                next();
            } catch (error) {
                next(new Error("Authentication failed"));
            }
        });
        
        this.io.on("connection", (socket) => {
            this.handleConnection(socket);
        });
    }
}
```

```javascript
// server/client.js - Server-to-client communication
async function sendHeartbeatList(socket, monitorID) {
    const list = await R.find("heartbeat",
        " monitor_id = ? ORDER BY time DESC LIMIT 150",
        [monitorID]
    );
    
    socket.emit("heartbeatList", monitorID, list.map(h => h.toJSON()));
}

async function sendMonitorList(socket) {
    const list = await R.find("monitor", " user_id = ? ", [socket.userID]);
    
    io.to(socket.userID).emit("monitorList", list);
}

async function sendInfo(socket) {
    socket.emit("info", {
        version: process.env.npm_package_version,
        primaryBaseURL: process.env.UPTIME_KUMA_BASE_URL,
    });
}
```

```javascript
// src/mixins/socket.js - Frontend WebSocket handling
export default {
    data() {
        return {
            socket: { connected: false, token: null },
            monitorList: {},
            heartbeatList: {},
        };
    },
    
    methods: {
        initSocketIO() {
            const socket = io();
            
            socket.on("connect", () => {
                this.socket.connected = true;
            });
            
            socket.on("heartbeat", (data) => {
                if (!(data.monitorID in this.heartbeatList)) {
                    this.heartbeatList[data.monitorID] = [];
                }
                this.heartbeatList[data.monitorID].push(data);
                
                // Keep max 150 heartbeats
                if (this.heartbeatList[data.monitorID].length >= 150) {
                    this.heartbeatList[data.monitorID].shift();
                }
                
                // Show toast for important events
                if (data.important) {
                    this.showToast(data);
                }
            });
            
            socket.on("monitorList", (data) => {
                this.monitorList = data;
            });
        },
    },
};
```

### Socket Events

| Event | Direction | Payload | Purpose |
|-------|-----------|---------|---------|
| `heartbeat` | Server→Client | Heartbeat object | New check result |
| `heartbeatList` | Server→Client | Array of heartbeats | Historical data |
| `monitorList` | Server→Client | Monitor map | All monitors |
| `uptime` | Server→Client | Percentage | Uptime update |
| `login` | Client→Server | Credentials | Authentication |
| `add` | Client→Server | Monitor config | Create monitor |
| `edit` | Client→Server | Monitor config | Update monitor |
| `deleteMonitor` | Client→Server | Monitor ID | Remove monitor |

### Room-Based Broadcasting

```javascript
// Broadcast to specific user only
io.to(userID).emit("heartbeat", heartbeatData);

// Broadcast to all connected clients
io.emit("maintenance", maintenanceData);

// Broadcast to all users except sender
socket.broadcast.emit("notification", notificationData);
```

### Key Files

| File | Responsibility |
|------|----------------|
| `server/uptime-kuma-server.js` | Socket.IO server initialization |
| `server/client.js` | Server-side emit functions |
| `src/mixins/socket.js` | Frontend WebSocket handling |

---

## Module 8: API Routes

### Overview

The API routes module provides RESTful HTTP endpoints for external system integration. It supports push-based monitoring, status badge generation, and status page data retrieval. All public endpoints implement caching via `apicache` middleware.

### API Endpoint Categories

| Category | Purpose | Authentication |
|----------|---------|----------------|
| **Push API** | External heartbeat submission | Push token |
| **Badge API** | SVG status badges | Public |
| **Status Page API** | Status page data | Public |
| **Manifest API** | PWA manifest | Public |

### Key Implementation

```javascript
// server/routers/api-router.js - Push API endpoint
router.all("/api/push/:pushToken", async (request, response) => {
    const pushToken = request.params.pushToken;
    const msg = request.query.msg || "OK";
    const ping = parseFloat(request.query.ping) || null;
    const statusString = request.query.status || "up";
    const status = statusString === "up" ? UP : DOWN;
    
    // Find monitor by push token
    const monitor = await R.findOne("monitor", 
        " push_token = ? AND active = 1 ", 
        [pushToken]
    );
    
    if (!monitor) {
        return response.status(404).json({ ok: false, msg: "Monitor not found" });
    }
    
    // Create heartbeat
    const bean = R.dispense("heartbeat");
    bean.monitor_id = monitor.id;
    bean.time = R.isoDateTimeMillis(dayjs.utc());
    bean.ping = ping;
    bean.msg = msg;
    bean.status = status;
    
    // Check maintenance status
    if (await Monitor.isUnderMaintenance(monitor.id)) {
        bean.status = MAINTENANCE;
        bean.msg = "Monitor under maintenance";
    }
    
    await R.store(bean);
    
    // Emit to WebSocket clients
    io.to(monitor.user_id).emit("heartbeat", bean.toJSON());
    
    response.json({ ok: true });
});
```

```javascript
// server/routers/api-router.js - Badge generation
router.get("/api/badge/:id/status", cache("5 minutes"), async (request, response) => {
    const monitorID = request.params.id;
    const monitor = await R.findOne("monitor", " id = ? ", [monitorID]);
    
    if (!monitor) {
        return response.status(404).send("Monitor not found");
    }
    
    const heartbeat = await Monitor.getPreviousHeartbeat(monitorID);
    const status = heartbeat?.status === UP ? "Up" : "Down";
    const color = heartbeat?.status === UP ? "brightgreen" : "red";
    
    // Generate SVG badge using badge-maker
    const badge = makeBadge({
        label: "Status",
        message: status,
        color: color,
        style: request.query.style || "flat",
    });
    
    response.type("image/svg+xml");
    response.send(badge);
});

router.get("/api/badge/:id/uptime/:duration", cache("5 minutes"), async (request, response) => {
    const { id, duration } = request.params;
    const uptimeCalculator = await UptimeCalculator.getUptimeCalculator(id);
    const uptime = uptimeCalculator.getUptime(parseInt(duration));
    
    const color = uptime >= 90 ? "brightgreen" 
        : uptime >= 80 ? "yellow" 
        : "red";
    
    const badge = makeBadge({
        label: "Uptime",
        message: `${uptime.toFixed(2)}%`,
        color: color,
    });
    
    response.type("image/svg+xml");
    response.send(badge);
});
```

```javascript
// server/routers/status-page-router.js - Status page API
router.get("/api/status-page/:slug", cache("5 minutes"), async (request, response) => {
    allowDevAllOrigin(response);
    
    const slug = request.params.slug.toLowerCase();
    const statusPage = await R.findOne("status_page", " slug = ? ", [slug]);
    
    if (!statusPage) {
        return sendHttpError(response, "Status Page Not Found");
    }
    
    const data = await StatusPage.getStatusPageData(statusPage);
    response.json(data);
});

router.get("/api/status-page/:slug/manifest.json", cache("1440 minutes"), async (request, response) => {
    const slug = request.params.slug.toLowerCase();
    const statusPage = await R.findOne("status_page", " slug = ? ", [slug]);
    
    response.json({
        name: statusPage?.title || "Uptime Kuma",
        start_url: `/status/${slug}`,
        display: "standalone",
    });
});
```

### Badge Usage Examples

```markdown
<!-- Status badge in README -->
![Status](https://uptime.kuma.pet/api/badge/1/status)
![Uptime 24h](https://uptime.kuma.pet/api/badge/1/uptime/24)
![Ping](https://uptime.kuma.pet/api/badge/1/ping/24)
```

### Push API Usage

```bash
# Push UP status
curl "https://uptime.kuma.pet/api/push/abc123?status=up&msg=OK&ping=50"

# Push DOWN status
curl "https://uptime.kuma.pet/api/push/abc123?status=down&msg=Error&ping=0"
```

### Cache Durations

| Endpoint | Cache Duration | Reason |
|----------|----------------|--------|
| Badge endpoints | 5 minutes | Balance freshness vs load |
| Status page config | 5 minutes | Reduce database queries |
| Heartbeat list | 1 minute | More frequent updates |
| Manifest | 1440 minutes (24h) | Rarely changes |

### Key Files

| File | Responsibility |
|------|----------------|
| `server/routers/api-router.js` | Push API, badge generation |
| `server/routers/status-page-router.js` | Status page public endpoints |

---

## Module 9: Status Pages

### Overview

Status pages provide public-facing service health displays with support for custom domains, incidents, maintenance schedules, and RSS feeds. The module implements Server-Side Rendering (SSR) for SEO optimization and instant page loads.

### Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    STATUS PAGE RENDERING                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Request                                                            │
│     │                                                               │
│     ▼                                                               │
│  ┌─────────────────┐                                                │
│  │ Domain Mapping  │  ← Check custom domain                        │
│  └────────┬────────┘                                                │
│           │                                                         │
│           ▼                                                         │
│  ┌─────────────────┐                                                │
│  │  Load Status    │                                                │
│  │  Page Config    │                                                │
│  └────────┬────────┘                                                │
│           │                                                         │
│           ▼                                                         │
│  ┌─────────────────────────────────────────────────────┐            │
│  │              SSR (Server-Side Rendering)             │            │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐           │            │
│  │  │ Preload  │ │  Inject  │ │  Render  │           │            │
│  │  │   Data   │ │  Meta    │ │   HTML   │           │            │
│  │  └──────────┘ └──────────┘ └──────────┘           │            │
│  └─────────────────────────────────────────────────────┘            │
│           │                                                         │
│           ▼                                                         │
│  ┌─────────────────┐                                                │
│  │   HTML Response │                                                │
│  └─────────────────┘                                                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Key Implementation

```javascript
// server/model/status_page.js - Status page model
class StatusPage extends BeanModel {
    // Domain mapping for custom domains
    static domainMappingList = {};
    
    static async loadDomainMappingList() {
        StatusPage.domainMappingList = await R.getAssoc(`
            SELECT domain, slug
            FROM status_page, status_page_cname
            WHERE status_page.id = status_page_cname.status_page_id
        `);
    }
    
    static async handleStatusPageResponse(response, indexHTML, slug) {
        const statusPage = await R.findOne("status_page", " slug = ? ", [slug]);
        
        if (statusPage) {
            response.send(await StatusPage.renderHTML(indexHTML, statusPage));
        } else {
            response.status(404).send(indexHTML);
        }
    }
    
    static async renderHTML(indexHTML, statusPage) {
        const $ = cheerio.load(indexHTML);
        
        // Set meta tags for SEO
        $("title").text(statusPage.title);
        $("meta[name=description]").attr("content", 
            statusPage.description?.substring(0, 155)
        );
        
        // Set custom favicon
        if (statusPage.icon) {
            $("link[rel=icon]").attr("href", statusPage.icon);
        }
        
        // Add Open Graph tags
        const head = $("head");
        head.append($('<meta property="og:title" />').attr("content", statusPage.title));
        head.append($('<meta property="og:description" />').attr("content", statusPage.description));
        head.append($('<meta property="og:type" content="website" />'));
        
        // Preload data for instant page load
        const data = await StatusPage.getStatusPageData(statusPage);
        const escapedJSON = jsesc(data, { isScriptContext: true });
        
        head.append($(`
            <script id="preload-data" data-json="{}">
                window.preloadData = ${escapedJSON};
            </script>
        `));
        
        return $.root().html();
    }
}
```

```javascript
// server/model/status_page.js - Data retrieval
static async getStatusPageData(statusPage) {
    const config = await statusPage.toPublicJSON();
    
    // Get pinned incidents
    const incidents = await R.find("incident",
        "pin = 1 AND active = 1 AND status_page_id = ? ORDER BY created_date DESC",
        [statusPage.id]
    );
    
    // Get active maintenances
    const maintenanceList = await StatusPage.getMaintenanceList(statusPage.id);
    
    // Get public monitor groups
    const groups = await R.find("group",
        "public = 1 AND status_page_id = ? ORDER BY weight",
        [statusPage.id]
    );
    
    const publicGroupList = await Promise.all(
        groups.map(g => g.toPublicJSON(config.showTags, config.showCertificateExpiry))
    );
    
    return { config, incidents, publicGroupList, maintenanceList };
}
```

```javascript
// server/model/status_page.js - Overall status calculation
static overallStatus(heartbeats) {
    let status = STATUS_PAGE_ALL_UP;
    let hasUp = false;
    
    for (const beat of heartbeats) {
        if (beat.status === MAINTENANCE) {
            return STATUS_PAGE_MAINTENANCE;
        } else if (beat.status === UP) {
            hasUp = true;
        } else {
            status = STATUS_PAGE_PARTIAL_DOWN;
        }
    }
    
    if (!hasUp) {
        status = STATUS_PAGE_ALL_DOWN;
    }
    
    return status;
}
```

```javascript
// server/model/status_page.js - RSS feed generation
static async renderRSS(statusPage, feedUrl) {
    const { heartbeats, statusDescription } = await StatusPage.getRSSPageData(statusPage);
    
    const feed = new Feed({
        title: statusPage.rss_title || `${statusPage.title} RSS Feed`,
        description: `Current status: ${statusDescription}`,
        link: feedUrl,
        updated: new Date(),
    });
    
    // Only include DOWN monitors in RSS
    heartbeats.forEach((heartbeat) => {
        if (heartbeat.status === DOWN) {
            feed.addItem({
                title: `${heartbeat.name} is down`,
                description: `${heartbeat.name} has been down since ${heartbeat.time} UTC`,
                date: dayjs.utc(heartbeat.time).toDate(),
            });
        }
    });
    
    return feed.rss2();
}
```

### Status Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `STATUS_PAGE_ALL_UP` | 0 | All services operational |
| `STATUS_PAGE_PARTIAL_DOWN` | 1 | Some services down |
| `STATUS_PAGE_ALL_DOWN` | 2 | All services down |
| `STATUS_PAGE_MAINTENANCE` | 3 | Under maintenance |

### Features

| Feature | Implementation |
|---------|---------------|
| **Custom Domains** | `status_page_cname` table mapping |
| **SSR** | cheerio for HTML manipulation |
| **SEO** | Open Graph meta tags |
| **RSS** | Feed library for RSS 2.0 |
| **Analytics** | Custom script injection |
| **Incidents** | Pinned active incidents |

### Key Files

| File | Responsibility |
|------|----------------|
| `server/model/status_page.js` | Status page model, SSR, RSS |
| `server/routers/status-page-router.js` | Public routes |
| `src/pages/StatusPage.vue` | Frontend status page |

---

## Module 10: Maintenance Mode

### Overview

The maintenance module enables scheduled downtime windows for monitors. During maintenance periods, monitors report `MAINTENANCE` status instead of `DOWN`, preventing false alerts and displaying appropriate status on public status pages.

### Maintenance Strategies

| Strategy | Description | Use Case |
|----------|-------------|----------|
| `manual` | Toggle on/off manually | Ad-hoc maintenance |
| `single` | One-time scheduled window | Specific event |
| `recurring-interval` | Every N days | Regular backups |
| `recurring-weekday` | Specific weekdays | Weekend maintenance |
| `recurring-day-of-month` | Specific days monthly | Monthly patches |
| `cron` | Custom cron expression | Complex schedules |

### Key Implementation

```javascript
// server/model/maintenance.js - Maintenance model
class Maintenance extends BeanModel {
    static async run() {
        const list = await R.find("maintenance", " active = 1 ");
        
        for (const maintenance of list) {
            await maintenance.runJob();
        }
    }
    
    async runJob() {
        if (this.strategy === "manual") {
            return;  // Controlled manually
        }
        
        const cronExpression = this.generateCron();
        const job = new Cron(cronExpression, async () => {
            await this.startMaintenance();
        });
        
        this.job = job;
    }
    
    generateCron() {
        switch (this.strategy) {
            case "recurring-interval":
                // Every N days at specified time
                const interval = this.recurringInterval;
                return `0 ${this.startTime.minute} ${this.startTime.hour} */${interval} * *`;
                
            case "recurring-weekday":
                // Specific weekdays
                const weekdays = this.weekdays.join(",");
                return `0 ${this.startTime.minute} ${this.startTime.hour} * * ${weekdays}`;
                
            case "cron":
                // Custom cron expression
                return this.cronExpression;
                
            default:
                throw new Error(`Unknown strategy: ${this.strategy}`);
        }
    }
    
    async startMaintenance() {
        const duration = this.durationMinutes;
        
        // Broadcast maintenance start
        io.emit("maintenance", this.toPublicJSON());
        
        // Schedule end
        setTimeout(async () => {
            await this.endMaintenance();
        }, duration * 60 * 1000);
    }
    
    getStatus() {
        if (this.strategy === "manual") {
            return this.active ? "under-maintenance" : "scheduled";
        }
        
        const now = dayjs();
        const cron = new Cron(this.generateCron());
        const nextRun = cron.nextRun();
        
        if (this.isInMaintenanceWindow(now)) {
            return "under-maintenance";
        }
        
        return "scheduled";
    }
    
    static isUnderMaintenance(monitorID) {
        const server = UptimeKumaServer.getInstance();
        const maintenanceList = server.maintenanceList;
        
        for (const maintenance of Object.values(maintenanceList)) {
            if (maintenance.monitors.includes(monitorID) && 
                maintenance.getStatus() === "under-maintenance") {
                return true;
            }
        }
        
        return false;
    }
}
```

```javascript
// server/model/maintenance.js - JSON serialization
toPublicJSON() {
    return {
        id: this.id,
        title: this.title,
        description: this.description,
        strategy: this.strategy,
        startTime: this.startTime,
        duration: this.durationMinutes,
        status: this.getStatus(),
        active: this.active,
    };
}

toJSON() {
    return {
        ...this.toPublicJSON(),
        monitors: this.monitors,  // Monitor IDs
        cronExpression: this.cronExpression,
        weekdays: this.weekdays,
    };
}
```

### Maintenance Window Calculation

```javascript
// Check if current time is within maintenance window
isInMaintenanceWindow(now) {
    const start = dayjs(this.startTime);
    const end = start.add(this.durationMinutes, "minute");
    
    // Handle timezone conversion
    const tz = this.timezone || "UTC";
    const localNow = now.tz(tz);
    const localStart = start.tz(tz);
    const localEnd = end.tz(tz);
    
    return localNow.isAfter(localStart) && localNow.isBefore(localEnd);
}
```

### Integration with Monitor System

```javascript
// server/model/monitor.js - Maintenance check in beat()
async beat() {
    // ... heartbeat creation ...
    
    // Check maintenance status before reporting DOWN
    if (heartbeat.status === DOWN) {
        if (await Maintenance.isUnderMaintenance(this.id)) {
            heartbeat.status = MAINTENANCE;
            heartbeat.msg = "Under maintenance";
        }
    }
    
    // ... store and emit ...
}
```

### Key Files

| File | Responsibility |
|------|----------------|
| `server/model/maintenance.js` | Maintenance scheduling, status |
| `server/server.js` | Maintenance WebSocket events |

---

## Module 11: Frontend Architecture

### Overview

The frontend is a Vue 3 Single Page Application (SPA) built with Vite, Bootstrap 5, and Socket.IO. It implements real-time state management through Vue mixins, providing instant UI updates without page refreshes.

### Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| **Vue 3** | 3.x | UI framework with Composition API |
| **Vite** | 5.x | Build tool, dev server, HMR |
| **Bootstrap 5** | 5.x | CSS framework, responsive design |
| **Socket.IO Client** | 4.x | WebSocket communication |
| **vue-i18n** | 9.x | Internationalization (78 languages) |
| **vue-toastification** | 2.x | Toast notifications |
| **dayjs** | 1.x | Date/time manipulation |
| **FontAwesome** | 6.x | Icon library |

### Directory Structure

```
src/
├── main.js              # Application entry point
├── App.vue              # Root Vue component
├── router.js            # Vue Router configuration
├── i18n.js              # Internationalization setup
├── icon.js              # FontAwesome configuration
├── util.js              # Utility functions
├── util.ts              # TypeScript utilities
├── util-frontend.js     # Frontend-specific helpers
├── assets/              # SCSS styles, images
│   ├── app.scss         # Main stylesheet
│   └── useragent.scss   # Browser-specific styles
├── components/          # Reusable Vue components (148)
├── layouts/             # Layout wrappers
├── mixins/              # Vue mixins
│   ├── socket.js        # WebSocket handling
│   ├── theme.js         # Dark/light theme
│   ├── mobile.js        # Mobile detection
│   ├── datetime.js      # Date formatting
│   ├── public.js        # Public page helpers
│   └── lang.js          # Language switching
├── modules/             # Custom modules
│   ├── axios-logger.js  # Axios interceptors
│   └── socketio.js      # Socket.IO config
├── pages/               # Route-level components (15)
└── lang/                # i18n translations (78)
```

### Key Implementation

```javascript
// src/main.js - Application entry point
import { createApp, h } from "vue";
import App from "./App.vue";
import { router } from "./router";
import { i18n } from "./i18n";
import Toast from "vue-toastification";

// Import mixins
import socket from "./mixins/socket";
import theme from "./mixins/theme";
import mobile from "./mixins/mobile";
import datetime from "./mixins/datetime";
import publicMixin from "./mixins/public";
import lang from "./mixins/lang";

// Configure dayjs
import dayjs from "dayjs";
import timezone from "dayjs/plugin/timezone";
import utc from "dayjs/plugin/utc";
import relativeTime from "dayjs/plugin/relativeTime";

dayjs.extend(timezone);
dayjs.extend(utc);
dayjs.extend(relativeTime);

const app = createApp({
    mixins: [socket, theme, mobile, datetime, publicMixin, lang],
    data() {
        return { appName: "Uptime Kuma" };
    },
    render: () => h(App),
});

app.use(router);
app.use(i18n);
app.use(Toast, loadToastSettings());

// Register global components
app.component("FontAwesomeIcon", FontAwesomeIcon);
app.component("Editable", contenteditable);

app.mount("#app");
```

```javascript
// src/router.js - Vue Router configuration
import { createRouter, createWebHistory } from "vue-router";

const routes = [
    {
        path: "/",
        component: Layout,
        children: [
            { path: "", component: DashboardHome },
            { path: "dashboard", component: DashboardHome },
            { path: "dashboard/:id", component: Details },
            { path: "add", component: EditMonitor },
            { path: "edit/:id", component: EditMonitor },
            { path: "maintenance", component: ManageMaintenance },
            { path: "maintenance/:id", component: EditMaintenance },
            { path: "add-status-page", component: AddStatusPage },
            { path: "status-page", component: ManageStatusPage },
            { path: "settings", component: Settings },
        ],
    },
    { path: "/status/:slug", component: StatusPage },
    { path: "/setup", component: Setup },
    { path: "/:pathMatch(.*)", component: NotFound },
];

export const router = createRouter({
    history: createWebHistory(),
    routes,
});
```

```javascript
// src/mixins/socket.js - WebSocket state management
export default {
    data() {
        return {
            socket: { token: null, connected: false, firstConnect: true },
            loggedIn: false,
            username: null,
            monitorList: {},
            monitorTypeList: {},
            maintenanceList: {},
            apiKeyList: {},
            heartbeatList: {},      // { monitorID: [heartbeats] }
            avgPingList: {},        // { monitorID: avgPing }
            uptimeList: {},         // { "monitorID_24": 0.99 }
            tlsInfoList: {},        // { monitorID: tlsInfo }
            notificationList: [],
            dockerHostList: [],
            remoteBrowserList: [],
            proxyList: [],
            statusPageList: [],
        };
    },
    
    computed: {
        lastHeartbeatList() {
            const result = {};
            for (const monitorID in this.heartbeatList) {
                const list = this.heartbeatList[monitorID];
                result[monitorID] = list[list.length - 1];
            }
            return result;
        },
        
        stats() {
            const stats = { active: 0, up: 0, down: 0, maintenance: 0, pending: 0, unknown: 0, pause: 0 };
            for (const monitorID in this.lastHeartbeatList) {
                const beat = this.lastHeartbeatList[monitorID];
                // Count by status...
            }
            return stats;
        },
    },
    
    methods: {
        initSocketIO() {
            const socket = io();
            
            socket.on("connect", () => {
                this.socket.connected = true;
                if (this.socket.firstConnect) {
                    this.socket.firstConnect = false;
                    this.getMonitorList();
                }
            });
            
            socket.on("heartbeat", (data) => {
                if (!(data.monitorID in this.heartbeatList)) {
                    this.heartbeatList[data.monitorID] = [];
                }
                this.heartbeatList[data.monitorID].push(data);
                
                // Keep max 150 heartbeats per monitor
                if (this.heartbeatList[data.monitorID].length >= 150) {
                    this.heartbeatList[data.monitorID].shift();
                }
            });
            
            socket.on("monitorList", (data) => {
                this.monitorList = data;
            });
        },
    },
};
```

```vue
<!-- src/pages/DashboardHome.vue - Dashboard template -->
<template>
    <div class="container-fluid">
        <!-- Stats Cards -->
        <div class="stats-row">
            <div class="col">
                <h3>{{ $t("Up") }}</h3>
                <span class="num" :class="$root.stats.up > 0 ? 'text-success' : 'text-secondary'">
                    {{ $root.stats.up }}
                </span>
            </div>
            <div class="col">
                <h3>{{ $t("Down") }}</h3>
                <span class="num" :class="$root.stats.down > 0 ? 'text-danger' : 'text-secondary'">
                    {{ $root.stats.down }}
                </span>
            </div>
        </div>
        
        <!-- Monitor List Table -->
        <table class="table table-borderless table-hover">
            <thead>
                <tr>
                    <th>{{ $t("Name") }}</th>
                    <th>{{ $t("Status") }}</th>
                    <th>{{ $t("DateTime") }}</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="monitor in $root.monitorList" :key="monitor.id">
                    <td>{{ monitor.name }}</td>
                    <td>
                        <StatusBadge :status="monitor.status" />
                    </td>
                    <td>{{ monitor.lastHeartbeat.time }}</td>
                </tr>
            </tbody>
        </table>
    </div>
</template>
```

### Global State via Mixins

The `socket.js` mixin provides reactive global state accessible via `$root`:

```javascript
// Access in any component
this.$root.monitorList      // All monitors
this.$root.heartbeatList    // Heartbeats by monitor
this.$root.stats            // Aggregated statistics
this.$root.loggedIn         // Authentication state
this.$root.socket.connected // Connection status
```

### Key Files

| File | Responsibility |
|------|----------------|
| `src/main.js` | Application initialization, mixin registration |
| `src/App.vue` | Root component, locale setup |
| `src/router.js` | Route definitions |
| `src/mixins/socket.js` | WebSocket, global state |
| `src/pages/DashboardHome.vue` | Main dashboard |
| `src/pages/StatusPage.vue` | Public status page |
| `src/i18n.js` | Internationalization config |

---

## System Integration Flow

The following diagram illustrates the complete request flow across all modules:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    COMPLETE SYSTEM FLOW                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. USER OPENS BROWSER                                                  │
│     │                                                                   │
│     ▼                                                                   │
│  2. FRONTEND INITIALIZATION (Vue 3)                                     │
│     │  - Load mixins (socket, theme, i18n)                              │
│     │  - Initialize Vue Router                                          │
│     │                                                                   │
│     ▼                                                                   │
│  3. AUTHENTICATION (Module 3)                                           │
│     │  - Login via WebSocket                                            │
│     │  - JWT token stored                                               │
│     │                                                                   │
│     ▼                                                                   │
│  4. WEBSOCKET CONNECTION (Module 7)                                     │
│     │  - Socket.IO handshake                                            │
│     │  - Join user room                                                 │
│     │                                                                   │
│     ▼                                                                   │
│  5. DATA SYNCHRONIZATION                                                │
│     │  - Receive monitorList                                            │
│     │  - Receive heartbeatList                                          │
│     │  - Receive maintenanceList                                        │
│     │                                                                   │
│     ▼                                                                   │
│  6. MONITOR EXECUTION (Module 4)                                        │
│     │  - Interval trigger                                               │
│     │  - Execute protocol check                                         │
│     │                                                                   │
│     ├──► Create HEARTBEAT (Module 5)                                    │
│     │    - Store in DATABASE (Module 2)                                 │
│     │    - Update UptimeCalculator                                      │
│     │                                                                   │
│     ├──► Check MAINTENANCE (Module 10)                                  │
│     │                                                                   │
│     ├──► NOTIFICATION (Module 6) if status changed                      │
│     │                                                                   │
│     └──► WEBSOCKET EMIT to connected clients                            │
│          - Update frontend in real-time                                 │
│                                                                         │
│  7. USER SEES INSTANT UPDATE                                            │
│     - No page refresh required                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Data Flow Example: Monitor Status Change

```javascript
// 1. Monitor check triggers
Monitor.beat()
    │
    ├──► // 2. Execute check
    │    HTTPMonitor.check() → { status: DOWN, msg: "Timeout" }
    │
    ├──► // 3. Create heartbeat
    │    Heartbeat.create({ monitor_id: 1, status: DOWN, msg: "Timeout" })
    │
    ├──► // 4. Store in database
    │    Database.store(heartbeat)
    │
    ├──► // 5. Update uptime calculator
    │    UptimeCalculator.update(DOWN, ping)
    │
    ├──► // 6. Check if important (status changed)
    │    if (previousStatus !== DOWN) {
    │        Notification.send(telegram, { ... })
    │    }
    │
    └──► // 7. Emit to WebSocket clients
         io.to(userID).emit("heartbeat", heartbeat.toJSON())
              │
              └──► // 8. Frontend receives
                   socket.on("heartbeat", (data) => {
                       heartbeatList[data.monitorID].push(data);
                       showToast("Monitor X is down");
                   })
```

---

## Module Reference

| Module | Purpose | Key File | Dependencies |
|--------|---------|----------|--------------|
| 1. Server Bootstrap | Application initialization | `server/server.js` | Node.js, Express |
| 2. Database | Persistent storage | `server/database.js` | SQLite/MariaDB, Knex |
| 3. Authentication | User identity management | `server/model/user.js` | JWT, bcrypt |
| 4. Monitor System | Health check execution | `server/model/monitor.js` | Multiple protocols |
| 5. Heartbeat System | Check result storage | `server/model/heartbeat.js` | UptimeCalculator |
| 6. Notification System | Multi-channel alerting | `server/notification.js` | 90+ providers |
| 7. WebSocket | Real-time communication | `server/uptime-kuma-server.js` | Socket.IO |
| 8. API Routes | External integration | `server/routers/api-router.js` | Express, apicache |
| 9. Status Pages | Public status display | `server/model/status_page.js` | cheerio, Feed |
| 10. Maintenance Mode | Scheduled downtime | `server/model/maintenance.js` | croner |
| 11. Frontend | User interface | `src/main.js` | Vue 3, Vite |

---

## Technical Glossary

| Term | Definition |
|------|------------|
| **API** | Application Programming Interface - HTTP endpoints for external integration |
| **bcrypt** | Password hashing algorithm using Blowfish cipher |
| **BeanModel** | redbean-node ORM base class for database models |
| **Cron** | Time-based job scheduler using cron expressions |
| **HMR** | Hot Module Replacement - Vite feature for instant code updates |
| **JWT** | JSON Web Token - compact, URL-safe token for authentication |
| **Knex** | SQL query builder for Node.js migrations |
| **Mixin** | Vue.js pattern for sharing component logic |
| **ORM** | Object-Relational Mapping - database abstraction layer |
| **Ping** | ICMP echo request for network connectivity testing |
| **redbean-node** | ORM library used for database models |
| **Socket.IO** | WebSocket library enabling real-time bidirectional communication |
| **SPA** | Single Page Application - web app loading single HTML page |
| **SSR** | Server-Side Rendering - generating HTML on the server |
| **TOTP** | Time-based One-Time Password - 2FA standard (RFC 6238) |
| **Uptime** | Percentage of time a service is operational |
| **Vite** | Next-generation frontend build tool |
| **Vue 3** | Progressive JavaScript framework for building UIs |
| **WebSocket** | Protocol providing full-duplex communication channels |

---

## Resources

| Resource | URL |
|----------|-----|
| **Official Repository** | https://github.com/louislam/uptime-kuma |
| **Documentation Wiki** | https://github.com/louislam/uptime-kuma/wiki |
| **Issue Tracker** | https://github.com/louislam/uptime-kuma/issues |
| **Docker Hub** | https://hub.docker.com/r/louislam/uptime-kuma |
| **Discord Community** | https://discord.gg/efcDwzF |

---

*This document was generated from source code analysis of Uptime Kuma v2.2.1*
