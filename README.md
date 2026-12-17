# Google Workspace SAML 2.0 SSO with Cloudflare Zero Trust

Integration of **Google Workspace / Cloud Identity Free** as a SAML 2.0 Identity Provider (IdP) with **Cloudflare Zero Trust** (Service Provider) using group-based access control (RBAC) and minimal attribute mapping.

## Overview
Instead of sharing static credentials or managing separate user directories, this configuration centralizes authentication in Google Workspace. Access to the SAML application is restricted exclusively to members of a dedicated Security Group (`sec-all-employees@example.com`), and group membership is passed inside the signed SAML assertion so Cloudflare Zero Trust can enforce access policies directly.

## Architecture & Authentication Flow

```mermaid
sequenceDiagram
    actor User as Demo User (sso.demo@example.com)
    participant CF as Cloudflare Zero Trust (SP)
    participant GWS as Google Workspace (IdP)

    User->>CF: Initiates SAML login / Test connection
    CF->>User: Redirects with SAML AuthnRequest
    User->>GWS: Authenticates with Google credentials
    GWS->>GWS: Checks User Access (sec-all-employees@example.com = ON)
    GWS->>User: Returns X.509-signed SAML Response (email, groups)
    User->>CF: POST SAML Response to ACS URL
    CF->>CF: Validates certificate signature & maps groups
    CF-->>User: Access granted ("Your connection works!")
```

## Key Configuration Details

### Google Workspace (IdP)
* **App Type:** Custom SAML 2.0 Web App (`Cloudflare Zero Trust - Demo`).
* **ACS URL & Entity ID:** `https://example-team.cloudflareaccess.com/cdn-cgi/access/callback`
* **Name ID:** `Basic Information > Primary email` (`EMAIL` format).
* **Attribute Mapping (Data Minimization):** Only `email` and `groups` (`sec-all-employees@example.com`) are released to the SP; optional fields (`givenName`, `surName`, `name`) are intentionally omitted.
* **User Access (RBAC):** Set to **OFF for everyone** by default, enabled (**ON**) only for the `sec-all-employees@example.com` security group.
* **Signing Certificate:** X.509 certificate managed by Google IdP (expires Feb 21, 2030).

### Cloudflare Zero Trust (SP)
* **Identity Provider Type:** SAML 2.0 (`Google Workspace SAML`).
* **Mapped Attributes:** `email`, `groups`.
* **Result:** Cloudflare validates the Google IdP certificate signature and extracts the transmitted group into the native `groups` array for downstream Zero Trust Access policies.

## Verification & Evidence

### 1. Google Admin Console — SAML App & RBAC Configuration
![Google Admin Console SAML App Configuration](docs/01-google-saml-app-config.jpeg)

### 2. Cloudflare Access — Successful SAML Assertion Test
Verified connection status (`Your connection works!`) with `email` and `groups` parsed from the SAML assertion.
![Cloudflare Zero Trust SAML Test Result](docs/02-cloudflare-saml-test-success.jpeg)

### 3. Admin Audit Log — Provisioning & Configuration Trail
Audit records capturing test user creation, group assignment, SAML app setup, service enablement, and credential configuration.
![Google Admin Audit Log Events](docs/03-admin-audit-log-events.jpeg)

### 4. SAML Log Events — Successful Authentication Proof
Google Admin Console SAML audit record confirming the `Successful Login` event into Cloudflare Zero Trust.
![Google Admin SAML Log Events](docs/04-saml-log-events.jpeg)

## Security & Privacy Notes
* All domains, email addresses, and the Cloudflare team domain in documentation and screenshots have been sanitized to `example.com` and `example-team`.
* No XML metadata files, private keys, or live credentials are committed to this repository.
* Tested entirely on a **Cloud Identity Free** tenant (no paid Workspace storage license required).
* The temporary test account (`sso.demo@example.com`) was removed after verification.
