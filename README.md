# Authentication and Authorization Flow

## Table of Contents

1. [Overview](#overview)
2. [Architecture Summary](#architecture-summary)
3. [Authentication Flow](#authentication-flow)
4. [Authorization System](#authorization-system)
5. [Detailed Call Chain](#detailed-call-chain)
6. [Session Management](#session-management)
7. [Security Considerations](#security-considerations)
8. [Troubleshooting](#troubleshooting)

## Overview

The Q-SYS Reflect system implements a **distributed OAuth2 authentication** architecture with **role-based access control (RBAC)** for authorization. Authentication uses **Microsoft Entra ID** (formerly Azure AD) with state-based CSRF protection.

### Key Technologies

| Component           | Technology               | Purpose                        |
| ------------------- | ------------------------ | ------------------------------ |
| **OAuth Provider**  | Microsoft Entra ID       | External identity provider     |
| **OAuth Flow**      | Authorization Code Grant | Standard OAuth2 flow with PKCE |
| **Session Storage** | Redis                    | OAuth state and session tokens |
| **Token Storage**   | MySQL                    | OAuth access/refresh tokens    |
| **Message Broker**  | RabbitMQ                 | Inter-service communication    |
| **RBAC**            | Custom                   | Multi-level permission system  |

## Architecture Summary

```mermaid
graph TB
    subgraph "Frontend"
        WebUI[web-ui<br/>React App<br/>Port 3000]
    end

    subgraph "API Gateway"
        WebUIAPI[web-ui-api<br/>qrem-user-composite<br/>Port 8002]
    end

    subgraph "Authentication Service"
        DataMgr[data-mgr<br/>qrem-beta<br/>Port 8001]
    end

    subgraph "Storage"
        Redis[(Redis<br/>Session State)]
        MySQL[(MySQL<br/>Token Storage)]
    end

    subgraph "External"
        Entra[Microsoft Entra ID<br/>OAuth Provider]
    end

    WebUI -->|1. Login Request| WebUIAPI
    WebUIAPI -->|2. RabbitMQ| DataMgr
    DataMgr -->|3. Generate State| Redis
    DataMgr -->|4. Redirect URL| WebUIAPI
    WebUIAPI -->|5. Authorization URL| WebUI
    WebUI -->|6. User Auth| Entra
    Entra -->|7. Callback + Code| WebUI
    WebUI -->|8. Exchange Code| WebUIAPI
    WebUIAPI -->|9. RabbitMQ| DataMgr
    DataMgr -->|10. Verify State| Redis
    DataMgr -->|11. Exchange Code| Entra
    Entra -->|12. Access Token| DataMgr
    DataMgr -->|13. Store Token| MySQL
    DataMgr -->|14. Session Token| WebUIAPI
    WebUIAPI -->|15. Session Token| WebUI

    style WebUI fill:#e3f2fd
    style WebUIAPI fill:#fff3e0
    style DataMgr fill:#f3e5f5
    style Redis fill:#ffebee
    style MySQL fill:#e8f5e9
    style Entra fill:#fce4ec
```

## Authentication Flow

### Phase 1: Login Initiation

**Trigger**: User clicks "Login" button in web-ui

```mermaid
sequenceDiagram
    participant User as User Browser
    participant WebUI as web-ui (React)
    participant API as web-ui-api (Port 8002)
    participant RMQ as RabbitMQ
    participant DM as data-mgr (Port 8001)
    participant Redis as Redis
    participant Entra as Microsoft Entra ID

    User->>WebUI: Click "Login"
    WebUI->>API: GET /api/v0/users/auth/provider

    API->>RMQ: Publish: authnService.requestAuthCredentials
    RMQ->>DM: Deliver: requestAuthCredentials(provider='qscIdEntra')

    DM->>DM: Generate UUID state
    Note over DM: state = uuid()<br/>e.g., "a4bc5602-f0a7-48e9-be7c-a5fa9050e1fa"

    DM->>Redis: SET ['oauth','qscIdEntra',state] = state
    Note over Redis: TTL: 600 seconds (10 minutes)
    Redis-->>DM: OK

    DM->>DM: Build authorization URL
    Note over DM: {<br/>  responseType: 'code',<br/>  clientId: <ENTRA_CLIENT_ID>,<br/>  redirectUri: <CALLBACK_URL>,<br/>  state: <UUID>,<br/>  scope: 'openid profile email',<br/>  providerUri: <ENTRA_AUTH_URL><br/>}

    DM->>RMQ: Reply: authorizationCredentials
    RMQ->>API: Deliver: authorizationCredentials
    API->>WebUI: 200 OK + { providerUri, state, clientId, ... }

    WebUI->>User: Redirect to providerUri
    User->>Entra: Navigate to Microsoft login
    Entra->>User: Display login page
```

**Key Files**:

- **Frontend**: `reflect-web-ui/src/app/qrem/containers/Login/index.jsx`
- **API Handler**: `qrem-user-composite/src/boundaries/rest/handlers/user/authentication/provider.js`
- **API Strategy**: `qrem-user-composite/src/controls/authn/oauth/qsc-id-entra.js`
- **Auth Service**: `qrem-beta/src/interactors/authn-service/user-authentication/oauth/providers/qsc-id-entra.js`

### Phase 2: User Authentication

**Trigger**: User submits credentials to Microsoft

```mermaid
sequenceDiagram
    participant User as User Browser
    participant Entra as Microsoft Entra ID

    User->>Entra: Enter username/password
    Entra->>Entra: Validate credentials
    Entra->>Entra: Check MFA requirements

    alt MFA Enabled
        Entra->>User: Request MFA code
        User->>Entra: Submit MFA code
        Entra->>Entra: Verify MFA
    end

    Entra->>Entra: Check consent requirements

    alt Consent Required
        Entra->>User: Display consent screen
        User->>Entra: Accept consent
    end

    Entra->>Entra: Generate authorization code
    Note over Entra: Code is short-lived<br/>(~10 minutes)

    Entra->>User: 302 Redirect to callback URL
    Note over User: Callback URL includes:<br/>- code: <AUTH_CODE><br/>- state: <ORIGINAL_UUID>
```

**Microsoft Entra ID Endpoints**:

- **Authorization**: `https://login.microsoftonline.com/{tenant}/oauth2/v2.0/authorize`
- **Token**: `https://login.microsoftonline.com/{tenant}/oauth2/v2.0/token`
- **UserInfo**: `https://graph.microsoft.com/v1.0/me`

### Phase 3: Token Exchange (The Critical Part)

**Trigger**: User browser receives callback from Microsoft

```mermaid
sequenceDiagram
    participant User as User Browser
    participant WebUI as web-ui (React)
    participant API as web-ui-api
    participant RMQ as RabbitMQ
    participant DM as data-mgr
    participant Redis as Redis
    participant MySQL as MySQL
    participant Entra as Microsoft Entra ID

    User->>WebUI: Callback: ?code=XXX&state=YYY
    WebUI->>WebUI: Parse query parameters
    Note over WebUI: code: Authorization code<br/>state: UUID from Phase 1

    WebUI->>API: POST /api/v0/users/auth/provider
    Note over WebUI: Body: { code, state }

    API->>RMQ: Publish: authnService.requestAccessToken
    Note over API: Payload: {<br/>  provider: 'qscIdEntra',<br/>  authCode: code,<br/>  state: state,<br/>  redirectUri: <CALLBACK_URL>,<br/>  verifyState: true<br/>}

    RMQ->>DM: Deliver: requestAccessToken

    rect rgb(255, 245, 230)
        Note over DM: CRITICAL: State Verification
        DM->>Redis: GET ['oauth','qscIdEntra',state]

        alt State Found
            Redis-->>DM: state value
            DM->>DM: ✓ State matches
            DM->>Redis: DELETE ['oauth','qscIdEntra',state]
            Note over Redis: State is single-use
        else State Not Found
            Redis-->>DM: null
            DM->>DM: ✗ State validation failed
            DM->>RMQ: Error: Session state does not match
            RMQ->>API: Deliver error
            API->>WebUI: 400 Bad Request
            WebUI->>User: Display error
            Note over User: Authentication failed!<br/>User must retry
        end
    end

    DM->>Entra: POST /token
    Note over DM: Body: {<br/>  grant_type: 'authorization_code',<br/>  client_id: <CLIENT_ID>,<br/>  client_secret: <CLIENT_SECRET>,<br/>  code: <AUTH_CODE>,<br/>  redirect_uri: <CALLBACK_URL><br/>}

    Entra-->>DM: 200 OK + tokens
    Note over Entra: {<br/>  access_token: <TOKEN>,<br/>  token_type: 'Bearer',<br/>  expires_in: 3600,<br/>  refresh_token: <REFRESH>,<br/>  scope: 'openid profile email'<br/>}

    DM->>Entra: GET /me (with access_token)
    Entra-->>DM: User profile
    Note over Entra: {<br/>  id: <ENTRA_USER_ID>,<br/>  email: 'user@example.com',<br/>  name: 'John Doe'<br/>}

    DM->>MySQL: SELECT * FROM users WHERE email = ?

    alt User Exists
        MySQL-->>DM: User record
        DM->>DM: userId = user.id
    else User Not Found
        DM->>MySQL: INSERT INTO users (email, name, ...)
        MySQL-->>DM: userId = insertId
    end

    DM->>MySQL: INSERT/UPDATE provider_grants
    Note over MySQL: {<br/>  user_id: userId,<br/>  provider: 'qscidentra',<br/>  access_token: <ENCRYPTED>,<br/>  refresh_token: <ENCRYPTED>,<br/>  expires_in: 3600,<br/>  created_at: NOW()<br/>}

    DM->>DM: Generate session token
    Note over DM: JWT or UUID-based token<br/>stored in Redis

    DM->>Redis: SET ['user','auth',token] = userId
    Note over Redis: TTL: 86400 seconds (24 hours)

    DM->>RMQ: Reply: { token, userId, ... }
    RMQ->>API: Deliver: authentication result

    API->>WebUI: 200 OK + { token, user }
    Note over WebUI: Store token in:<br/>- localStorage<br/>- sessionStorage<br/>- Cookie (httpOnly)

    WebUI->>User: Redirect to dashboard
```

**Key Functions**:

**State Generation** (`qrem-beta/src/interactors/authn-service/user-authentication/oauth/providers/qsc-id-entra.js`):

```javascript
const retrieveCredentials = async (app) => {
  const state = uuid();  // Generate v4 UUID

  await CredAuthNController.saveSessionState(
    prefixes.userAuthenticationSessionState,  // ['oauth', 'qscIdEntra']
    state,
    600  // 10 minutes TTL
  );

  return { state, providerUri, clientId, ... };
};
```

**State Verification** (same file):

```javascript
const verifySessionState = async (state) => {
  const storedState = await CredAuthNController.get(
    prefixes.userAuthenticationSessionState,
    state,
  );

  if (!storedState) {
    throw validityError.make({
      message: "Session state does not match",
    });
  }

  // Delete state after successful verification (single-use)
  await CredAuthNController.deleteSessionState(
    prefixes.userAuthenticationSessionState,
    state,
  );
};
```

**Token Exchange** (same file):

```javascript
const accessTokenByCode = async (
  code,
  redirectUri,
  state,
  verifyState = true,
  app,
) => {
  // Verify state first (CSRF protection)
  if (verifyState) {
    await verifySessionState(state);
  }

  // Exchange code for tokens
  const tokens = await AuthorizationCodeGrantStrategy.accessRequest(
    code,
    redirectUri,
    app,
  );

  return tokens;
};
```

### Phase 4: Subsequent Requests

**Trigger**: User navigates to protected page or API call

```mermaid
sequenceDiagram
    participant User as User Browser
    participant WebUI as web-ui (React)
    participant API as web-ui-api
    participant Redis as Redis
    participant MySQL as MySQL

    User->>WebUI: Navigate to /sites
    WebUI->>API: GET /api/v0/sites
    Note over WebUI: Header:<br/>Authorization: Bearer <SESSION_TOKEN>

    API->>API: Extract token from header
    API->>Redis: GET ['user','auth',token]

    alt Token Valid
        Redis-->>API: userId
        API->>MySQL: SELECT * FROM users WHERE id = userId
        MySQL-->>API: User record

        API->>API: Load user permissions
        Note over API: Check RBAC rules

        API->>MySQL: SELECT * FROM sites WHERE ...
        Note over MySQL: Apply user's site access permissions
        MySQL-->>API: Sites data

        API->>WebUI: 200 OK + sites
        WebUI->>User: Display sites
    else Token Invalid/Expired
        Redis-->>API: null
        API->>WebUI: 401 Unauthorized
        WebUI->>User: Redirect to login
    end
```

## Authorization System

### Role-Based Access Control (RBAC)

The system implements a **three-tier RBAC model**:

1. **Organization Level**: Top-level permissions
2. **Site Level**: Location-specific permissions
3. **System Level**: Q-SYS Core system permissions

```mermaid
graph TD
    User[User Account]
    User --> OrgAcct[Organization Account]
    User --> SiteAcct[Site Account]

    OrgAcct --> OrgRole1[Org Role: Owner]
    OrgAcct --> OrgRole2[Org Role: Admin]

    SiteAcct --> SiteRole1[Site Role: Manager]
    SiteAcct --> SiteRole2[Site Role: Technician]
    SiteAcct --> SystemRole[System Role: Operator]

    OrgRole1 --> OrgPerm1[Org Permission: manage_users]
    OrgRole1 --> OrgPerm2[Org Permission: manage_billing]
    OrgRole2 --> OrgPerm3[Org Permission: view_analytics]

    SiteRole1 --> SitePerm1[Site Permission: manage_cores]
    SiteRole1 --> SitePerm2[Site Permission: manage_designs]
    SiteRole2 --> SitePerm3[Site Permission: view_cores]

    SystemRole --> SysPerm1[System Permission: control_system]
    SystemRole --> SysPerm2[System Permission: view_status]

    style User fill:#e3f2fd
    style OrgAcct fill:#fff3e0
    style SiteAcct fill:#f3e5f5
    style OrgRole1 fill:#ffebee
    style SiteRole1 fill:#e8f5e9
    style SystemRole fill:#fce4ec
```

### Database Schema

**Organizations → Users Relationship**:

```
organizations
  └─ organization_accounts (join table)
       └─ organization_accounts_organization_roles (join table)
            └─ organization_roles
                 └─ organization_permissions
```

**Sites → Users Relationship**:

```
sites (belongs to organization)
  └─ site_accounts (join table)
       ├─ site_accounts_site_roles (join table)
       │    └─ site_roles
       │         └─ site_permissions
       └─ site_accounts_system_roles (join table)
            └─ system_roles
                 └─ system_permissions
```

### Permission Tables

**Organization Permissions** (from migration `0005_organization_permissions.js`):

```sql
CREATE TABLE organization_permissions (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  role_id BIGINT UNSIGNED NOT NULL,
  action_id BIGINT UNSIGNED NOT NULL,
  allowed BOOLEAN NOT NULL,
  FOREIGN KEY (role_id) REFERENCES organization_roles(id),
  FOREIGN KEY (action_id) REFERENCES organization_actions(id)
);
```

**Organization Actions** (examples):

- `manage_users`: Can add/remove organization users
- `manage_billing`: Can view and update billing
- `manage_sites`: Can create/delete sites
- `view_analytics`: Can access analytics dashboards

**Site Permissions** (from migration `0011_site_permissions.js`):

```sql
CREATE TABLE site_permissions (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  role_id BIGINT UNSIGNED NOT NULL,
  action_id BIGINT UNSIGNED NOT NULL,
  allowed BOOLEAN NOT NULL,
  FOREIGN KEY (role_id) REFERENCES site_roles(id),
  FOREIGN KEY (action_id) REFERENCES site_actions(id)
);
```

**Site Actions** (examples):

- `manage_cores`: Can add/configure Q-SYS Cores
- `manage_designs`: Can upload/download designs
- `view_cores`: Read-only access to cores
- `manage_alerts`: Can configure alerts

**System Permissions** (from migration `0024_system_permissions.js`):

```sql
CREATE TABLE system_permissions (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  role_id BIGINT UNSIGNED NOT NULL,
  action_id BIGINT UNSIGNED NOT NULL,
  allowed BOOLEAN NOT NULL,
  FOREIGN KEY (role_id) REFERENCES system_roles(id),
  FOREIGN KEY (action_id) REFERENCES system_actions(id)
);
```

**System Actions** (examples):

- `control_system`: Can send commands to Q-SYS Core
- `view_status`: Can view system status
- `manage_presets`: Can create/apply presets

### Authorization Middleware

**File**: `qrem-user-composite/src/boundaries/rest/handlers/middleware/auth.js`

```javascript
const authenticateUser = async (ctx, next) => {
  // 1. Extract token from Authorization header
  const token = ctx.headers.authorization?.replace("Bearer ", "");

  if (!token) {
    throw new UnauthorizedError("No authentication token provided");
  }

  // 2. Verify token in Redis
  const userId = await CredAuthNController.get(
    prefixes.userAuthentication,
    token,
  );

  if (!userId) {
    throw new UnauthorizedError("Invalid or expired token");
  }

  // 3. Load user from database
  const user = await UserRepository.selectById(userId);

  if (!user) {
    throw new UnauthorizedError("User not found");
  }

  // 4. Load user permissions
  const orgPermissions = await loadOrganizationPermissions(userId);
  const sitePermissions = await loadSitePermissions(userId);
  const systemPermissions = await loadSystemPermissions(userId);

  // 5. Attach to context
  ctx.state.user = user;
  ctx.state.permissions = {
    organization: orgPermissions,
    site: sitePermissions,
    system: systemPermissions,
  };

  await next();
};
```

### Permission Checking

**Example**: Checking if user can manage cores at a site

```javascript
const canManageCores = (ctx, siteId) => {
  const { permissions } = ctx.state;

  // Check site-level permission
  const sitePermission = permissions.site.find(
    (p) =>
      p.siteId === siteId && p.action === "manage_cores" && p.allowed === true,
  );

  if (sitePermission) {
    return true;
  }

  // Check organization-level permission (cascades down)
  const orgPermission = permissions.organization.find(
    (p) => p.action === "manage_all_sites" && p.allowed === true,
  );

  return !!orgPermission;
};

// Usage in route handler
app.post("/api/v0/cores", authenticateUser, async (ctx) => {
  const { siteId } = ctx.request.body;

  if (!canManageCores(ctx, siteId)) {
    throw new ForbiddenError(
      "You do not have permission to manage cores at this site",
    );
  }

  // Proceed with creating core
  const core = await CoreRepository.create(ctx.request.body);
  ctx.body = core;
});
```

## Detailed Call Chain

### Login Initiation Call Stack

```
User clicks "Login"
  └─ Frontend: src/app/qrem/containers/Login/index.jsx
      └─ onClick={() => handleLogin()}
          └─ const response = await fetch('/api/v0/users/auth/provider')
              └─ web-ui-api: Port 8002
                  └─ Koa router matches GET /api/v0/users/auth/provider
                      └─ src/boundaries/rest/handlers/user/authentication/provider.js::init()
                          ├─ const strategy = strategyFactory.create(AUTH_PROVIDER)
                          │   └─ src/controls/authn/oauth/qsc-id-entra.js (singleton)
                          │
                          └─ const credentials = await strategy.requestAuthCredentials()
                              └─ qsc-id-entra.js::requestAuthCredentials()
                                  └─ const authorizationUri = await authnService.userOauthAuthentication.requestAuthCredentials(provider)
                                      └─ Publishes to RabbitMQ:
                                          ├─ Exchange: 'authn-service'
                                          ├─ Routing Key: 'user-authentication.oauth.request-auth-credentials'
                                          └─ Payload: { provider: 'qscIdEntra', app: 'qrem' }
                                              └─ data-mgr receives message
                                                  └─ src/boundaries/broker/delivery/authn-handlers/user-authentication/oauth.js::retrieveAuthCredentials()
                                                      └─ const providerCredentials = await userOauthAuthentication.retrieveAuthCredentials(provider, app)
                                                          └─ src/interactors/authn-service/user-authentication/oauth/index.js::retrieveAuthCredentials()
                                                              └─ return await oauthProvider.credentials(app)
                                                                  └─ src/interactors/authn-service/user-authentication/oauth/providers/qsc-id-entra.js::retrieveCredentials()
                                                                      ├─ const state = uuid()
                                                                      ├─ await CredAuthNController.saveSessionState(prefix, state, 600)
                                                                      │   └─ src/controls/authn/credentials/index.js::saveSessionState()
                                                                      │       └─ const key = passport.concat(state)  // ['oauth','qscIdEntra','<uuid>']
                                                                      │       └─ await CachePublisher.setEx(key, state, 600)
                                                                      │           └─ Redis: SET key state EX 600
                                                                      │
                                                                      └─ return { providerUri, clientId, redirectUri, state, ... }
                                                                          └─ Reply via RabbitMQ
                                                                              └─ web-ui-api receives reply
                                                                                  └─ Returns to frontend
                                                                                      └─ Frontend redirects user to providerUri
```

### Token Exchange Call Stack

```
User completes Microsoft authentication, redirected to callback URL
  └─ Frontend: Callback URL with ?code=XXX&state=YYY
      └─ src/app/qrem/containers/Login/Callback.jsx
          └─ const { code, state } = parseQueryParams()
          └─ const response = await fetch('/api/v0/users/auth/provider', {
                method: 'POST',
                body: JSON.stringify({ code, state })
              })
              └─ web-ui-api: Port 8002
                  └─ Koa router matches POST /api/v0/users/auth/provider
                      └─ src/boundaries/rest/handlers/user/authentication/provider.js::exchange()
                          ├─ const { code, state } = ctx.request.body
                          ├─ const strategy = strategyFactory.create(AUTH_PROVIDER)
                          │   └─ qsc-id-entra.js singleton
                          │
                          └─ const accessToken = await strategy.requestAccessToken(authCode, state)
                              └─ qsc-id-entra.js::requestAccessToken()
                                  └─ await authnService.userOauthAuthentication.requestAccessToken(authCode, provider, state)
                                      └─ Publishes to RabbitMQ:
                                          ├─ Exchange: 'authn-service'
                                          ├─ Routing Key: 'user-authentication.oauth.request-access-token'
                                          └─ Payload: {
                                                provider: 'qscIdEntra',
                                                authCode: code,
                                                redirectUri: REDIRECT_URI,
                                                state: state,
                                                verifyState: true,
                                                app: 'qrem'
                                              }
                                              └─ data-mgr receives message
                                                  └─ src/boundaries/broker/delivery/authn-handlers/user-authentication/oauth.js::requestAccessTokenByCode()
                                                      └─ const providerGrant = await userOauthAuthentication.requestAccessTokenByCode(...)
                                                          └─ src/interactors/authn-service/user-authentication/oauth/index.js::requestAccessTokenByCode()
                                                              └─ return await oauthProvider.accessTokenByCode(code, redirectUri, state, verifyState, app)
                                                                  └─ src/interactors/authn-service/user-authentication/oauth/providers/qsc-id-entra.js::accessTokenByCode()
                                                                      ├─ if (verifyState) await verifySessionState(state)
                                                                      │   └─ verifySessionState()
                                                                      │       ├─ const storedState = await CredAuthNController.get(prefix, state)
                                                                      │       │   └─ Redis: GET ['oauth','qscIdEntra',state]
                                                                      │       │
                                                                      │       ├─ if (!storedState) throw validityError.make({ message: 'Session state does not match' })
                                                                      │       │   └─ ERROR THROWN HERE IF STATE NOT FOUND
                                                                      │       │
                                                                      │       └─ await CredAuthNController.deleteSessionState(prefix, state)
                                                                      │           └─ Redis: DELETE ['oauth','qscIdEntra',state]
                                                                      │
                                                                      └─ return await AuthorizationCodeGrantStrategy.accessRequest(code, redirectUri, app)
                                                                          └─ src/controls/authn/oauth/qsc-id-entra/authorization-code-grant.js::accessRequest()
                                                                              ├─ const tokenResponse = await axios.post(TOKEN_ENDPOINT, {
                                                                              │     grant_type: 'authorization_code',
                                                                              │     client_id: CLIENT_ID,
                                                                              │     client_secret: CLIENT_SECRET,
                                                                              │     code: code,
                                                                              │     redirect_uri: redirectUri
                                                                              │   })
                                                                              │   └─ Microsoft Entra ID: Returns tokens
                                                                              │
                                                                              ├─ const { access_token, refresh_token, expires_in } = tokenResponse.data
                                                                              │
                                                                              └─ return { accessToken: access_token, refreshToken: refresh_token, expiresIn: expires_in }
                                                                                  └─ Reply via RabbitMQ
                                                                                      └─ web-ui-api receives reply
                                                                                          └─ strategy.requestProfile(accessToken)
                                                                                              └─ Fetch user profile from Microsoft
                                                                                                  └─ strategy.saveProviderGrant(grant)
                                                                                                      └─ Store in MySQL provider_grants
                                                                                                          └─ strategy.authenticate(accessToken, userId)
                                                                                                              └─ Generate session token
                                                                                                                  └─ Store in Redis
                                                                                                                      └─ Return token to frontend
                                                                                                                          └─ Frontend stores token
                                                                                                                              └─ Redirect to dashboard
```

## Session Management

### Session Token Storage

**Redis Key Structure**:

```
['user', 'auth', <sessionToken>] = <userId>
['user', 'auth', 'type', <authType>] = { token: <sessionToken> }
```

**Example**:

```
Key: ['user','auth','550e8400-e29b-41d4-a716-446655440000']
Value: 12345
TTL: 86400 seconds (24 hours)
```

### Token Refresh Flow

```mermaid
sequenceDiagram
    participant API as web-ui-api
    participant Redis as Redis
    participant DM as data-mgr
    participant MySQL as MySQL
    participant Entra as Microsoft Entra ID

    API->>Redis: GET ['user','auth',token]
    Redis-->>API: null (expired)

    API->>MySQL: SELECT * FROM provider_grants WHERE user_id = ?
    MySQL-->>API: { refresh_token, ... }

    API->>DM: refreshAccessToken(refresh_token)
    DM->>Entra: POST /token
    Note over DM: Body: {<br/>  grant_type: 'refresh_token',<br/>  refresh_token: <REFRESH>,<br/>  client_id: <CLIENT_ID>,<br/>  client_secret: <CLIENT_SECRET><br/>}

    Entra-->>DM: New tokens
    DM->>MySQL: UPDATE provider_grants SET access_token = ?, refresh_token = ?
    DM->>Redis: SET new session token
    DM-->>API: New session token

    API->>API: Update client token
```

### Session Expiration

**Token Lifetimes**:

- **OAuth State**: 10 minutes (Redis TTL)
- **Access Token**: 1 hour (Microsoft Entra ID default)
- **Refresh Token**: 90 days (Microsoft Entra ID default)
- **Session Token**: 24 hours (configurable via `AUTH_USER_TOKEN_EXPIRES`)

## Security Considerations

### CSRF Protection

**State Parameter**:

- Generated as UUID v4 (cryptographically random)
- Stored in Redis with 10-minute TTL
- Verified on callback (single-use)
- Prevents replay attacks

### Token Storage

**Access Tokens**:

- Stored in MySQL `provider_grants` table
- **NOT encrypted** (should be encrypted at rest in production)
- Used for Microsoft API calls

**Session Tokens**:

- Stored in Redis
- Transmitted via `Authorization: Bearer <token>` header
- **Should use httpOnly cookies** in production

### Security Best Practices

1. **HTTPS Only**: All authentication flows must use HTTPS
2. **Secure Cookies**: Use `httpOnly`, `secure`, `sameSite` flags
3. **Token Encryption**: Encrypt access/refresh tokens in database
4. **Rate Limiting**: Implement rate limits on auth endpoints
5. **Audit Logging**: Log all authentication attempts
6. **Session Invalidation**: Provide logout functionality
7. **Token Rotation**: Rotate refresh tokens on use
8. **CORS Configuration**: Restrict allowed origins

## Troubleshooting

### Common Issues

#### 1. "Session state does not match"

**Symptoms**:

- Login fails after Microsoft authentication
- Error appears in callback handler
- HTTP 400 Bad Request

**Root Causes**:

- State expired (> 10 minutes between initiation and callback)
- Redis connection lost
- Redis keys cleared/flushed
- Database migrations running (delays callback)
- Clock skew between services

**Debugging**:

```bash
# Check Redis connectivity
docker exec web-ui-api sh -c "
  node -e \"
    require('net').connect(6379, 'redis', () => console.log('✓ Redis reachable'))
      .on('error', (e) => console.error('✗ Redis error:', e.message));
  \"
"

# Check if state exists in Redis
docker exec redis redis-cli --scan --pattern "*oauth*qscIdEntra*"

# Monitor state creation and verification
docker logs -f data-mgr | grep -E "saveSessionState|verifySessionState|Session state"

# Check service timing
docker compose ps | grep -E "data-mgr|redis|mysql"
```

**Solutions**:

1. Increase state TTL to 15-20 minutes:

   ```javascript
   await CredAuthNController.saveSessionState(prefix, state, 1200); // 20 minutes
   ```

2. Ensure Redis persistence:

   ```yaml
   # ../compose.yaml
   redis:
     command: redis-server --appendonly yes
     volumes:
       - redis_data:/data
   ```

   See [../compose.yaml](../compose.yaml) for the full Redis configuration.

3. Add retry logic:
   ```javascript
   // Frontend: Retry authentication on state error
   catch (error) {
     if (error.message.includes('state does not match')) {
       setTimeout(() => window.location.href = '/login', 2000);
     }
   }
   ```

#### 2. Infinite Redirect Loop

**Symptoms**:

- User redirected between login and callback repeatedly
- Browser shows "too many redirects"

**Root Causes**:

- Session token not stored properly
- Cookie domain mismatch
- CORS issues

**Debugging**:

```bash
# Check browser console for errors
# Look for:
# - Failed to set cookie
# - CORS policy blocks
# - localStorage errors

# Test token storage
curl -X POST http://localhost:8002/api/v0/users/auth/provider \
  -H "Content-Type: application/json" \
  -d '{"code":"test","state":"test"}' \
  -v

# Check response headers
# Should include: Set-Cookie or token in body
```

**Solutions**:

1. Configure CORS properly:

   ```javascript
   // web-ui-api
   app.use(
     cors({
       origin: "http://localhost:3000",
       credentials: true, // ← Important for cookies
     }),
   );
   ```

2. Check cookie settings:
   ```javascript
   ctx.cookies.set("session_token", token, {
     httpOnly: true,
     secure: false, // true in production
     sameSite: "lax",
     maxAge: 86400000, // 24 hours
   });
   ```

#### 3. Token Expired Immediately

**Symptoms**:

- User logs in successfully
- Immediately redirected to login
- Session token shows as invalid

**Root Causes**:

- Redis TTL set incorrectly
- Clock skew between services
- Token not stored in Redis

**Debugging**:

```bash
# Check Redis TTL
docker exec redis redis-cli --scan --pattern "*user*auth*" | while read key; do
  echo "Key: $key"
  docker exec redis redis-cli TTL "$key"
done

# Check system clocks
docker exec data-mgr date
docker exec redis date
docker exec mysql date

# Monitor token creation
docker logs -f data-mgr | grep -E "auth.*token|session.*create"
```

**Solutions**:

1. Verify AUTH_USER_TOKEN_EXPIRES setting:

   ```bash
   docker exec web-ui-api env | grep AUTH_USER_TOKEN_EXPIRES
   # Should be: 86400 (24 hours)
   ```

2. Sync container clocks:

   ```yaml
   # ../compose.yaml - add to all services
   services:
     data-mgr:
       volumes:
         - /etc/localtime:/etc/localtime:ro
   ```

   See [../compose.yaml](../compose.yaml) for service configuration.

#### 4. 401 Unauthorized on API Calls

**Symptoms**:

- Login succeeds
- API calls return 401
- Frontend shows "Unauthorized"

**Root Causes**:

- Token not sent in Authorization header
- Middleware not extracting token
- User permissions not loaded

**Debugging**:

```bash
# Test API call with token
TOKEN="<your-token>"
curl http://localhost:8002/api/v0/sites \
  -H "Authorization: Bearer $TOKEN" \
  -v

# Check middleware logs
docker logs web-ui-api | grep -E "auth|Unauthorized"

# Verify token in Redis
docker exec redis redis-cli GET "['user','auth','$TOKEN']"
```

**Solutions**:

1. Ensure token is sent:

   ```javascript
   // Frontend: axios interceptor
   axios.interceptors.request.use((config) => {
     const token = localStorage.getItem("session_token");
     if (token) {
       config.headers.Authorization = `Bearer ${token}`;
     }
     return config;
   });
   ```

2. Check middleware order:
   ```javascript
   // web-ui-api: Ensure auth middleware runs before routes
   app.use(authenticateUser); // ← Must be before routes
   app.use(router.routes());
   ```

#### 5. Permission Denied (403 Forbidden)

**Symptoms**:

- User authenticated
- API calls return 403
- Specific actions blocked

**Root Causes**:

- Missing role assignments
- Permission rules misconfigured
- Wrong organization/site context

**Debugging**:

```bash
# Check user roles
docker exec mysql mysql -uroot -proot qrem -e "
  SELECT
    u.email,
    oa.account_id,
    or.name as role_name,
    op.allowed
  FROM users u
  JOIN organization_accounts oa ON oa.account_id = u.id
  JOIN organization_accounts_organization_roles oaor ON oaor.account_id = oa.id
  JOIN organization_roles or ON or.id = oaor.role_id
  JOIN organization_permissions op ON op.role_id = or.id
  WHERE u.email = 'user@example.com';
"

# Check site roles
docker exec mysql mysql -uroot -proot qrem -e "
  SELECT
    u.email,
    sa.account_id,
    sr.name as role_name,
    sp.allowed
  FROM users u
  JOIN site_accounts sa ON sa.account_id = u.id
  JOIN site_accounts_site_roles sasr ON sasr.account_id = sa.id
  JOIN site_roles sr ON sr.id = sasr.role_id
  JOIN site_permissions sp ON sp.role_id = sr.id
  WHERE u.email = 'user@example.com';
"

# Check permission loading
docker logs web-ui-api | grep -E "permission|role|access"
```

**Solutions**:

1. Grant appropriate roles:

   ```sql
   -- Example: Grant organization admin role
   INSERT INTO organization_accounts_organization_roles (account_id, role_id)
   VALUES (
     (SELECT id FROM organization_accounts WHERE user_id = <USER_ID>),
     (SELECT id FROM organization_roles WHERE name = 'admin')
   );
   ```

2. Verify permission rules:
   ```sql
   -- Check if permission exists and is allowed
   SELECT * FROM organization_permissions
   WHERE role_id = <ROLE_ID> AND action_id = <ACTION_ID>;
   ```

### Diagnostic Commands

#### Check Authentication Status

```bash
# 1. Verify OAuth credentials configured
docker exec data-mgr env | grep -E "OAUTH|ENTRA|CLIENT"

# 2. Check provider_grants table
docker exec mysql mysql -uroot -proot qrem -e "
  SELECT id, user_id, provider, created_at, expires_in
  FROM provider_grants
  ORDER BY created_at DESC
  LIMIT 5;
"

# 3. Check active sessions
docker exec redis redis-cli --scan --pattern "*user*auth*" | wc -l

# 4. Monitor authentication flow
docker logs -f data-mgr | grep -E "auth|oauth|entra"
docker logs -f web-ui-api | grep -E "auth|oauth|entra"

# 5. Test Redis connectivity
docker exec data-mgr sh -c "
  node -e \"
    const net = require('net');
    net.connect(6379, 'redis', () => {
      console.log('✓ Redis connection OK');
      process.exit(0);
    }).on('error', (e) => {
      console.error('✗ Redis connection failed:', e.message);
      process.exit(1);
    });
  \"
"
```

#### Health Check Script

```bash
#!/bin/bash
# auth-health-check.sh

echo "=== Authentication Health Check ==="

# Check services
echo -e "\n1. Service Status:"
docker compose ps data-mgr redis mysql web-ui-api | tail -n +2

# Check Redis
echo -e "\n2. Redis State Storage:"
STATE_COUNT=$(docker exec redis redis-cli --scan --pattern "*oauth*qscIdEntra*" | wc -l)
echo "Active OAuth states: $STATE_COUNT"

# Check MySQL
echo -e "\n3. Token Storage:"
TOKEN_COUNT=$(docker exec mysql mysql -uroot -proot qrem -N -e "SELECT COUNT(*) FROM provider_grants;")
echo "Stored OAuth grants: $TOKEN_COUNT"

# Check active sessions
echo -e "\n4. Active Sessions:"
SESSION_COUNT=$(docker exec redis redis-cli --scan --pattern "*user*auth*" | wc -l)
echo "Active user sessions: $SESSION_COUNT"

# Check recent logins
echo -e "\n5. Recent Logins (last 5):"
docker exec mysql mysql -uroot -proot qrem -e "
  SELECT
    u.email,
    pg.provider,
    FROM_UNIXTIME(pg.created_at) as login_time
  FROM provider_grants pg
  JOIN users u ON u.id = pg.user_id
  ORDER BY pg.created_at DESC
  LIMIT 5;
"

echo -e "\n=== Health Check Complete ==="
```

## Additional Resources

- **OAuth 2.0 RFC**: https://datatracker.ietf.org/doc/html/rfc6749
- **Microsoft Entra ID Documentation**: https://learn.microsoft.com/en-us/entra/identity-platform/
- **Knex.js Query Builder**: https://knexjs.org/
- **Redis Commands**: https://redis.io/commands/

**Source Files**:

- **API Authentication Handler**: `qrem-user-composite/src/boundaries/rest/handlers/user/authentication/provider.js`
- **OAuth Strategy**: `qrem-user-composite/src/controls/authn/oauth/qsc-id-entra.js`
- **Auth Service**: `qrem-beta/src/interactors/authn-service/user-authentication/oauth/providers/qsc-id-entra.js`
- **Auth Middleware**: `qrem-user-composite/src/boundaries/rest/handlers/middleware/auth.js`
- **Session Controller**: `qrem-beta/src/controls/authn/credentials/index.js`

---

**Document Version**: 1.0  
**Last Updated**: 2025-12-19  
**Maintainer**: Security & DevOps Team
