# Docker Compose (`docker-compose.yml`) to OpenShip JSON Conversion Guide

This document defines the complete specification, translation rules, runtime behaviours, and validation checklist for an AI to deterministically convert any `docker-compose.yml` (including Coolify, Portainer, and upstream self-hosted templates) into a valid **OpenShip** (`openship.io`) JSON template.

---

## 1. AI Conversion Workflow (Step-by-Step SOP)

When given a `docker-compose.yml` file, execute these steps in order before emitting JSON:

1. **Extract Metadata**: Identify the application's display name, concise description, upstream image tags, exposed web ports, and primary category.
2. **Audit Root ID & Category**: Ensure the root `id` is unique (does not collide with built-in OpenShip marketplace IDs) and `category` strictly matches one of the three allowed enum values (`"other"`, `"cms"`, or `"database"`).
3. **Prune Unsupported Compose Directives**: Strip `container_name`, `env_file`, `profiles`, `deploy.resources`, `build` contexts, and Coolify magic variables (`SERVICE_URL_*`, `SERVICE_FQDN_*`).
4. **Order Services by Dependency**: Place foundational services first (databases, caches, object storage), followed by backend APIs and background workers, and finally public-facing frontends or reverse proxies.
5. **Convert Networking & Ingress**: Replace HTTP port mappings (`"8080:80"`) with OpenShip's `exposedPort` + `exposed: true` ingress routing. Keep raw TCP/UDP/QUIC ports in `"ports"` and omit ports entirely for internal databases/caches.
6. **Resolve Environment Variables & Secrets**: Convert `${VAR:-default}` fallbacks to static defaults, prune unconfigured optional placeholders, move generated passwords/keys to `secretEnv` + `configFields`, and link shared secrets across services using `generateGroup`.
7. **Normalise Volumes & Inline Configs**: Convert all host bind mounts (`./data:/data`) into clean underscore-separated named volumes (`app_data:/data`). Extract mounted configuration files into the root `"files"` array.
8. **Translate Startup Overrides & Healthchecks**: Use `"commandArgv"` (never `"entrypoint"`) for command overrides, and convert `start_period` to camelCase `"startPeriod"`.
9. **Configure `connection` & `firstLogin`**: Wire `publicUrl:<service>` outputs, expose auto-generated credentials in `connection.outputs`, and document any post-deploy setup steps in `connection.firstLogin.note`.
10. **Run Pre-Output Validation**: Verify every item in **Section 11** before outputting the final JSON.

---

## 2. Root Schema Skeleton

Every OpenShip template must follow this exact root structure. Never omit `$schema`, `kind`, `framework`, or `verified`.

```json
{
  "$schema": "[https://openship.io/app.schema.json](https://openship.io/app.schema.json)",
  "available": true,
  "id": "example-app",
  "name": "Example App",
  "description": "Concise one-sentence summary of what the application does.",
  "kind": "template",
  "logo": "example-app",
  "category": "other",
  "tags": [
    "tag1",
    "tag2",
    "self-hosted"
  ],
  "framework": "docker-compose",
  "services": [],
  "files": [],
  "configFields": [],
  "connection": {
    "title": "Set up Example App",
    "description": "Your self-hosted Example App instance is ready.",
    "guide": {
      "defaultMode": "public"
    },
    "outputs": [
      {
        "id": "url",
        "label": "Open Example App",
        "source": "publicUrl:example-app",
        "kind": "url",
        "recommended": true
      }
    ],
    "firstLogin": {
      "note": "Optional first-login or post-deployment setup instructions."
    }
  },
  "verified": true,
  "marketplace": {
    "features": [
      {
        "title": "Feature One",
        "description": "Clear explanation of the first key capability."
      },
      {
        "title": "Feature Two",
        "description": "Clear explanation of the second key capability."
      }
    ]
  }
}
```

---

## 3. Root Metadata Rules

### 3.1 `id` (Unique Identifier)
* **Format**: Lowercase, alphanumeric, hyphen-separated (`^[a-z0-9-]+$`).
* **Built-In ID Collision Rule (CRITICAL)**: OpenShip rejects custom templates whose `id` matches an existing built-in marketplace app ID (for example, `"ghost"` fails with: `'"ghost" is a built-in app id — rename your custom app's id to something unique.'`).
  * **Fix**: Rename the root `"id"` to a distinct slug such as `"ghost-cms"`, `"ghost-custom"`, or `"commafeed-postgres"`.
  * **Important**: Changing the root `"id"` does **not** require renaming internal `services[].name` values or `{{publicUrl:<service-name>}}` references.

### 3.2 `category` (Strict Enum)
* **Allowed Values ONLY**:
  * `"other"` (default for almost all apps: productivity, auth, social, RSS, finance, AI, P2P, tools)
  * `"cms"` (blogs, wikis, content management systems like Ghost, MediaWiki, WonderCMS)
  * `"database"` (standalone database deployments)
* **Forbidden Values**: Never copy Coolify or Docker Compose categories like `"auth"`, `"productivity"`, `"finance"`, `"media"`, `"vpn"`, or `"search"`. They will fail strict schema enum validation.

### 3.3 `logo` & `tags`
* **`logo`**: Provide a clean lowercase identifier string (e.g., `"ghost"`, `"appflowy"`, `"pocket-id"`). Strip Coolify directory prefixes (`svgs/`) and file extensions (`.svg`, `.png`, `.ico`).
* **`tags`**: Provide 3 to 7 lowercase keyword strings.

---

## 4. Services Array (`services[]`)

Translate the YAML `services` map into a JSON array of service objects.

### 4.1 Supported Service Properties
| OpenShip Key | Type | Docker Compose Equivalent | Notes |
| :--- | :--- | :--- | :--- |
| `name` | `string` | Service key name | Used for internal DNS (`http://<name>:<port>`) and `publicUrl:<name>`. |
| `image` | `string` | `image` | Resolve dynamic tags (e.g., `${TAG:-latest}` $\rightarrow$ `"latest"`). |
| `exposedPort` | `number` | `ports` / `expose` (HTTP) | Internal container port for HTTP ingress routing. |
| `exposed` | `boolean` | N/A | Set to `true` alongside `exposedPort` to expose via OpenShip's reverse proxy. |
| `ports` | `string[]` | `ports` (non-HTTP) | Use **only** for raw TCP/UDP/QUIC ports (e.g., `["1004:1004", "1014:1014/udp"]`). |
| `dependsOn` | `string[]` | `depends_on` | Flat array of service names (strip `condition: service_healthy` map nesting). |
| `environment` | `object` | `environment` | Key-value map of non-secret strings (`{ "KEY": "value" }`). |
| `secretEnv` | `string[]` | Secrets in `environment` | Array of env var names whose values are generated/managed by `configFields`. |
| `volumes` | `string[]` | `volumes` | Named Docker volumes only (`["app_data:/data"]`). |
| `files` | Root array | Bind-mounted config files | Defined at the root level (`files[]`), referencing `"service": "<name>"`. |
| `commandArgv` | `string[]` | `command` / `entrypoint` | Array of command arguments. **Always use `commandArgv`, never `entrypoint`.** |
| `healthcheck` | `object` | `healthcheck` | Uses `test`, `interval`, `timeout`, `retries`, and camelCase `startPeriod`. |
| `capAdd` | `string[]` | `cap_add` | Elevated Linux capabilities (e.g., `["NET_ADMIN", "SYS_MODULE"]`). |
| `sysctls` | `object` | `sysctls` | Kernel parameters (e.g., `{ "net.ipv4.ip_forward": 1 }`). |
| `restart` | `string` | `restart` | Standardise to `"unless-stopped"`. |

### 4.2 Directives to Prune
Remove these Docker Compose / Coolify constructs during translation:
* `container_name` (OpenShip manages container naming automatically)
* `env_file` (inline required variables into `environment` or `configFields`)
* `profiles` (e.g., one-off migration containers like `s3-migrate` or `minio-legacy`)
* `build` contexts (OpenShip templates require pre-built registry images)
* `deploy` / `resources` / `limits` blocks
* Top-level `volumes:` and `networks:` blocks
* Coolify auto-variables such as `SERVICE_URL_<APP>_<PORT>` or `SERVICE_FQDN_<APP>`

### 4.3 Startup Overrides: `commandArgv` vs. `entrypoint` (CRITICAL)
* **Rule**: OpenShip's Docker runtime executes **`"commandArgv"`** to override container startup commands and **silently ignores `"entrypoint"`**.
* If you use `"entrypoint"`, OpenShip will drop it and run the image's default `CMD` (which can crash containers whose default `CMD` is a placeholder like `echo cmd`).
* **Always format startup overrides as `"commandArgv"`**:
  ```json
  "commandArgv": [
    "/bin/sh",
    "-c",
    "while true; do any-sync-netcheck -c /conf/nodes.yml; sleep 5; done"
  ]
  ```
* If a Docker Compose file defines a separate `restart: "no"` bootstrap container (such as running a database migration or applying network configs before the daemon starts), either:
  1. Chain the bootstrap command ahead of the main daemon inside `"commandArgv"` using `&& exec ...`, **or**
  2. Omit the `restart: "no"` container and document the one-line terminal command in `connection.firstLogin.note`.

---

## 5. Networking, Domains & Reverse Proxy Routing

### 5.1 HTTP Web Services vs. Internal Services
* **Public Web UIs & Reverse Proxies**:
  Do **not** map host ports like `"8080:80"` in `"ports"`. Instead, declare the container's internal listening port with `exposedPort` and `exposed`:
  ```json
  "exposedPort": 8080,
  "exposed": true
  ```
  OpenShip automatically assigns a domain/subdomain, provisions TLS certificates, and proxies HTTPS traffic to that container port.
* **Internal Databases, Caches & Workers**:
  For PostgreSQL (`5432`), MySQL (`3306`), Redis (`6379`), MinIO (`9000`), and internal API backends sitting behind Nginx, **omit** `exposedPort`, `exposed`, and `ports`. Other containers in the same template communicate with them over Docker's internal DNS using their service name (e.g., `postgres:5432`, `redis:6379`).
* **Non-HTTP Protocols (TCP / UDP / QUIC)**:
  If a service requires direct L4 TCP or UDP ports (e.g., WireGuard VPN, QUIC P2P sync nodes, custom RPC ports), map them explicitly in `"ports"`:
  ```json
  "ports": [
    "1004:1004",
    "1014:1014/udp"
  ]
  ```

### 5.2 Dynamic Public URLs (`{{publicUrl:<service-name>}}`)
Replace platform-specific URL variables with OpenShip's dynamic routing tag:
* `${SERVICE_URL_APP}`, `${SERVICE_FQDN_APP}`, `$(PRIMARY_DOMAIN)`, `$(EASYPANEL_DOMAIN)` $\rightarrow$ `"{{publicUrl:<service-name>}}"`
* **Important Behaviours**:
  * `{{publicUrl:<service-name>}}` resolves to the full public URL including protocol (e.g., `https://app.example.com`).
  * Always set reverse-proxy compatibility flags when supported by the application:
    * `TRUST_PROXY: "true"`
    * `CMD_PROTOCOL_USESSL: "true"` and `CMD_URL_ADDPORT: "false"` (HedgeDoc)
    * `GTS_LETSENCRYPT_ENABLED: "false"` (GoToSocial, since OpenShip terminates TLS at the edge)

### 5.3 Multi-Service & Split-Domain Architectures
When a stack separates its user-facing frontend from its API gateway or admin console across two subdomains (e.g., `appflowy_web` on `app.example.com` and `nginx` on `api.example.com`):
1. Mark **both** services with `"exposedPort": 80` and `"exposed": true`.
2. Reference each service's distinct URL tag across environment variables:
   * Inside `appflowy_web`:
     ```json
     "environment": {
       "APPFLOWY_BASE_URL": "{{publicUrl:nginx}}",
       "APPFLOWY_GOTRUE_BASE_URL": "{{publicUrl:nginx}}/gotrue",
       "APPFLOWY_WS_BASE_URL": "{{publicUrl:nginx}}/ws/v2"
     }
     ```
   * Inside `appflowy_cloud`:
     ```json
     "environment": {
       "APPFLOWY_BASE_URL": "{{publicUrl:nginx}}",
       "APPFLOWY_WEB_URL": "{{publicUrl:appflowy_web}}"
     }
     ```
3. Expose both URLs in `connection.outputs` so the user has one-click access to both endpoints.

---

## 6. Environment Variables & Secret Management (`configFields`)

### 6.1 Resolving Fallbacks & Pruning Placeholders
* **Conditional Defaults**: Convert `${VAR:-default}` and `${VAR-default}` into static string values (`"default"`). Every value in `"environment"` must be a JSON string (`"587"`, `"true"`, `"1000"`—never raw numbers or booleans).
* **Optional Placeholders**: Strip unconfigured optional variables (e.g., empty `MAXMIND_LICENSE_KEY`, empty `OPENAI_API_KEY`, or dummy SMTP values like `email_sender_password`) unless required for boot, so the stack starts cleanly without failing validation.

### 6.2 Single-Service Auto-Generated Secrets
When a service requires a generated password or secret key (e.g., `${ADMIN_PASSWORD}`, `${SERVICE_PASSWORD_ADMIN}`):
1. Omit the variable from `"environment"`.
2. Add the variable name to the service's `"secretEnv"` array.
3. Add a generator entry in root `"configFields"`:
   ```json
   {
     "service": "cloudy",
     "key": "ADMIN_PASSWORD",
     "label": "Admin Password",
     "generate": "secret",
     "secret": true
   }
   ```

### 6.3 Cross-Service Synchronised Secrets (`generateGroup`)
When two or more services must share the **exact same** generated password, JWT secret, or S3 key (for example, `POSTGRES_PASSWORD` on `database` and `CMD_DB_PASS` on `hedgedoc`, or `GOTRUE_JWT_SECRET` across `gotrue`, `appflowy_cloud`, and `ai`):
* Add the respective key to each service's `"secretEnv"`.
* Create a `configFields` entry for **each** service and assign them the identical `"generateGroup"` identifier:
  ```json
  "configFields": [
    {
      "service": "database",
      "key": "POSTGRES_PASSWORD",
      "label": "Database Password",
      "generate": "secret",
      "secret": true,
      "generateGroup": "hedgedoc-db"
    },
    {
      "service": "hedgedoc",
      "key": "CMD_DB_PASS",
      "label": "HedgeDoc Database Password",
      "generate": "secret",
      "secret": true,
      "generateGroup": "hedgedoc-db"
    }
  ]
  ```

### 6.4 Database Connection Strings vs. Discrete Credentials
* **Prefer Decomposition**: If an application supports discrete DB environment variables alongside or instead of a URL (e.g., HedgeDoc supports `CMD_DB_DIALECT`, `CMD_DB_HOST`, `CMD_DB_PORT`, `CMD_DB_USER`, `CMD_DB_PASS`, `CMD_DB_DATABASE`), decompose `CMD_DB_URL` so `CMD_DB_PASS` can use `secretEnv` + `generateGroup`.
* **Monolithic Connection URIs**: If a service *only* accepts a full connection string (`DATABASE_URL=postgres://user:pass@postgres:5432/db`) and cannot read a separate password variable, use matching internal network credentials across the database container and the connection URIs (e.g., `appflowy:appflowy@postgres:5432/appflowy`). Because the database container has no exposed ports, it remains unreachable outside the private container network.

### 6.5 User-Prompted Text Inputs (`configFields`)
For non-secret configuration values that users should review or customise before deployment (such as an admin email or sender address), omit `"generate": "secret"` and provide `"type": "text"`:
```json
{
  "service": "ghost",
  "key": "mail__from",
  "label": "Sender Email Address (mail__from)",
  "help": "Default From address for transactional emails.",
  "type": "text",
  "default": "noreply@example.com",
  "required": true
}
```

---

## 7. Volumes & Inline Configuration Files (`volumes`, `files`)

### 7.1 Named Volumes Normalisation
* Convert all relative host bind mounts (`./data:/data`, `./db:/var/www/html/db`) and variable paths (`${STORAGE_DIR}/mongo:/data/db`) into named Docker volumes.
* Normalise volume names to lowercase with underscores (`<app>_<purpose>:/container/path`).
* Strip trailing SELinux or bind flags (`:Z`, `:z`, `:ro` on data volumes).
* Example:
  ```json
  "volumes": [
    "wallos_db:/var/www/html/db",
    "wallos_logos:/var/www/html/images/uploads/logos"
  ]
  ```

### 7.2 Embedded Configuration Files (`files[]`)
Whenever a `docker-compose.yml` mounts a configuration file (such as `./nginx/nginx.conf:/etc/nginx/nginx.conf`, `./garage/garage.toml:/etc/garage.toml`, or a Coolify inline `content: |` volume block):
1. Remove that file mount from the service's `"volumes"` array.
2. Add an entry to the root `"files"` array targeting the container path:
   ```json
   "files": [
     {
       "service": "nginx",
       "path": "/etc/nginx/nginx.conf",
       "content": "events {\n    worker_connections 1024;\n}\nhttp {\n    ...\n}\n"
     }
   ]
   ```
3. Ensure all newlines (`\n`) and double quotes (`\"`) inside `"content"` are properly JSON-escaped.

---

## 8. Healthchecks & Kernel Flags

### 8.1 Healthchecks (`healthcheck`)
* **`test`**: Format as an array starting with `"CMD"` or `"CMD-SHELL"`. If the YAML uses a single string (`test: "curl -f http://localhost/health || exit 1"`), wrap it as `["CMD-SHELL", "curl -f http://localhost/health || exit 1"]`.
* **Static Variable Resolution**: Replace shell variable references like `$${POSTGRES_USER}` or `${POSTGRES_DB}` inside `test` with the concrete static values configured in `environment` (e.g., `["CMD-SHELL", "pg_isready -U appflowy -d appflowy"]`).
* **CamelCase `startPeriod`**: Always convert Docker Compose `start_period` to **`"startPeriod"`**.
  ```json
  "healthcheck": {
    "test": [
      "CMD-SHELL",
      "pg_isready -U hedgedoc -d hedgedoc"
    ],
    "interval": "10s",
    "timeout": "5s",
    "retries": 5,
    "startPeriod": "10s"
  }
  ```

### 8.2 Capabilities & Sysctls
For VPNs, network routers, or specialised daemons:
```json
"capAdd": [
  "NET_ADMIN",
  "SYS_MODULE"
],
"sysctls": {
  "net.ipv4.conf.all.src_valid_mark": 1,
  "net.ipv4.ip_forward": 1
}
```

---

## 9. Connection Outputs & First-Login Guidance (`connection`)

Configure `"connection"` so the user immediately receives actionable URLs, generated credentials, and setup instructions after deployment:

```json
"connection": {
  "title": "Set up Cloudy",
  "description": "Your self-hosted Cloudy server with built-in PostgreSQL is ready.",
  "guide": {
    "defaultMode": "public"
  },
  "outputs": [
    {
      "id": "url",
      "label": "Open Cloudy",
      "source": "publicUrl:cloudy",
      "kind": "url",
      "recommended": true
    },
    {
      "id": "admin_user",
      "label": "Admin Username",
      "source": "env:cloudy:ADMIN_USER",
      "width": "half"
    },
    {
      "id": "admin_password",
      "label": "Admin Password",
      "source": "env:cloudy:ADMIN_PASSWORD",
      "secret": true,
      "width": "half"
    }
  ],
  "firstLogin": {
    "note": "Sign in using the generated credentials above, then register a WebAuthn passkey bound to your public URL."
  }
}
```
* **Output Source Syntax**:
  * Public service URL: `"publicUrl:<service-name>"` (with `"kind": "url"`)
  * Environment or secret value: `"env:<service-name>:<ENV_KEY>"` (add `"secret": true` for passwords/tokens and `"width": "half"` to display pairs side-by-side)

---

## 10. Complete Reference Translation Example

### Input `docker-compose.yml`
```yaml
services:
  hedgedoc:
    image: quay.io/hedgedoc/hedgedoc:1.10.8
    restart: unless-stopped
    depends_on:
      database:
        condition: service_healthy
    environment:
      - CMD_DB_URL=postgres://hedgedoc:${POSTGRES_PASSWORD}@database:5432/hedgedoc
      - CMD_DOMAIN=${CMD_DOMAIN}
      - CMD_PROTOCOL_USESSL=true
      - CMD_URL_ADDPORT=false
    volumes:
      - hedgedoc_uploads:/hedgedoc/public/uploads
    expose:
      - "3000"

  database:
    image: postgres:17.7-alpine
    restart: unless-stopped
    environment:
      - POSTGRES_USER=hedgedoc
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=hedgedoc
    volumes:
      - hedgedoc_database:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U hedgedoc -d hedgedoc"]
      interval: 10s
      timeout: 5s
      retries: 5
```

### Output OpenShip JSON
```json
{
  "$schema": "[https://openship.io/app.schema.json](https://openship.io/app.schema.json)",
  "available": true,
  "id": "hedgedoc-custom",
  "name": "HedgeDoc",
  "description": "Collaborative markdown notes, scratchpads, and documentation platform.",
  "kind": "template",
  "logo": "hedgedoc",
  "category": "other",
  "tags": [
    "markdown",
    "notes",
    "collaboration",
    "wiki",
    "docs"
  ],
  "framework": "docker-compose",
  "services": [
    {
      "name": "database",
      "image": "postgres:17.7-alpine",
      "restart": "unless-stopped",
      "environment": {
        "POSTGRES_USER": "hedgedoc",
        "POSTGRES_DB": "hedgedoc"
      },
      "secretEnv": [
        "POSTGRES_PASSWORD"
      ],
      "volumes": [
        "hedgedoc_database:/var/lib/postgresql/data"
      ],
      "healthcheck": {
        "test": [
          "CMD-SHELL",
          "pg_isready -U hedgedoc -d hedgedoc"
        ],
        "interval": "10s",
        "timeout": "5s",
        "retries": 5
      }
    },
    {
      "name": "hedgedoc",
      "image": "quay.io/hedgedoc/hedgedoc:1.10.8",
      "exposedPort": 3000,
      "exposed": true,
      "dependsOn": [
        "database"
      ],
      "environment": {
        "CMD_DOMAIN": "{{publicUrl:hedgedoc}}",
        "CMD_PROTOCOL_USESSL": "true",
        "CMD_URL_ADDPORT": "false",
        "CMD_DB_DIALECT": "postgres",
        "CMD_DB_HOST": "database",
        "CMD_DB_PORT": "5432",
        "CMD_DB_USER": "hedgedoc",
        "CMD_DB_DATABASE": "hedgedoc"
      },
      "secretEnv": [
        "CMD_DB_PASS"
      ],
      "volumes": [
        "hedgedoc_uploads:/hedgedoc/public/uploads"
      ],
      "restart": "unless-stopped"
    }
  ],
  "configFields": [
    {
      "service": "database",
      "key": "POSTGRES_PASSWORD",
      "label": "Database Password",
      "generate": "secret",
      "secret": true,
      "generateGroup": "hedgedoc-db"
    },
    {
      "service": "hedgedoc",
      "key": "CMD_DB_PASS",
      "label": "HedgeDoc Database Password",
      "generate": "secret",
      "secret": true,
      "generateGroup": "hedgedoc-db"
    }
  ],
  "connection": {
    "title": "Set up HedgeDoc",
    "description": "Your collaborative markdown workspace is ready.",
    "guide": {
      "defaultMode": "public"
    },
    "outputs": [
      {
        "id": "url",
        "label": "Open HedgeDoc",
        "source": "publicUrl:hedgedoc",
        "kind": "url",
        "recommended": true
      }
    ],
    "firstLogin": {
      "note": "Register your initial user account on first visit. The first user to sign up can configure admin privileges."
    }
  },
  "verified": true,
  "marketplace": {
    "features": [
      {
        "title": "Collaborative Markdown",
        "description": "Write, edit, and share notes simultaneously in real-time."
      },
      {
        "title": "Persistent Storage",
        "description": "Uploads and database records are securely retained across updates in named volumes."
      }
    ]
  }
}
```

---

## 11. Pre-Output Validation Checklist

Before returning any generated JSON to the user, verify every rule below:

- [ ] **Valid JSON Syntax**: No trailing commas, no comments (`//` or `#`), and properly escaped `\n` / `\"` inside `files[].content`.
- [ ] **Root Flags Present**: `"$schema": "https://openship.io/app.schema.json"`, `"available": true`, `"kind": "template"`, `"framework": "docker-compose"`, and `"verified": true` are all present.
- [ ] **Safe `category` Enum**: `"category"` is strictly `"other"`, `"cms"`, or `"database"`.
- [ ] **Unique `id`**: `"id"` is lowercase alphanumeric with hyphens and avoids colliding with built-in marketplace IDs.
- [ ] **No `"entrypoint"` Keys**: Any command/entrypoint overrides use `"commandArgv"` (array of strings), never `"entrypoint"`.
- [ ] **Ingress Properly Routed**: HTTP services use `"exposedPort"` + `"exposed": true` rather than `"ports": ["8080:80"]`; internal databases/caches expose zero ports.
- [ ] **No Host Bind Paths**: All `"volumes"` entries use clean named volumes (`<name>:/<path>`) without `./` paths or `:Z` flags.
- [ ] **Stringified Environment Values**: Every value inside `"environment"` is a double-quoted JSON string (no raw booleans or numbers), and no secret key is duplicated in both `"environment"` and `"secretEnv"`.
- [ ] **Synchronised Secrets**: Shared passwords/keys across multiple containers use matching `"generateGroup"` values in `"configFields"`.
- [ ] **CamelCase Healthchecks**: Any healthcheck start delay uses `"startPeriod"` (not `"start_period"`), and `"test"` is a JSON array (`["CMD", ...]` or `["CMD-SHELL", ...]`).