# GDS Anti-CSRF Library — CLAUDE.md

## Project Overview

The **GDS Anti-CSRF Library** is a Java/J2EE CSRF (Cross-Site Request Forgery) protection library developed by Gotham Digital Science LLC. It provides two protection modes — **session-based** and **HMAC-based (stateless)** — and integrates with J2EE web applications via a servlet filter, custom filter, or JSP tag library.

Licensed under Apache 2.0. Original authors: Erik Larsson and Ron Gutierrez.

---

## Repository Structure

```
Anti-CSRF-Library/
├── AntiCSRFLibrary/              # Core library source
│   ├── build.xml                 # Ant build file
│   ├── pmd.xml                   # PMD static analysis ruleset
│   ├── anticsrf.jar              # Pre-built JAR
│   ├── lib/                      # Runtime dependencies
│   │   ├── encoder-1.2.jar       # OWASP Java Encoder
│   │   ├── gson-2.2.4.jar
│   │   ├── keyczar-0.71g-090613.jar  # HMAC signing (HMAC mode only)
│   │   └── log4j-1.2.17.jar
│   └── src/com/gdssecurity/anticsrf/
│       ├── CSRFFilter.java           # Main servlet filter (drop-in integration)
│       ├── exceptions/               # Custom checked exceptions
│       ├── j2ee/                     # J2EE adapter layer
│       ├── protections/              # Core token logic (framework-agnostic)
│       ├── tags/                     # JSP tag library
│       └── utils/                   # Config, constants, helpers
├── AntiCSRFTestHarness/          # Demo/test web application
│   ├── WebContent/
│   │   ├── WEB-INF/
│   │   │   ├── web.xml           # Servlet/filter mappings
│   │   │   └── anticsrf.xml      # CSRF library configuration
│   │   └── *.jsp                 # Demo JSP pages
│   └── src/com/sendsafely/testapp/
│       ├── filters/              # Custom filter integration example
│       └── servlets/             # Demo servlets
└── resources/
    ├── anticsrf.xml              # Reference configuration template
    └── anticsrf.tld              # JSP tag library descriptor
```

---

## Architecture

### Two Protection Modes

#### 1. Session Mode (default, stateful)
- Tokens are random 32-byte values (Base64-encoded) generated via `SecureRandom("SHA1PRNG")`.
- Token stored in `HttpSession`; compared on each request using constant-time `SecureCompare.isEqual()`.
- Supports **URL-specific tokens** (a per-URL `HashMap` in session) and **one-time-use tokens** (removed from session after verification).

#### 2. HMAC Mode (stateless)
- Tokens are `HMAC(userSeed + ":" + timestamp) + ":" + timestamp`.
- HMAC is computed by the **Keyczar** library using a key file on disk.
- Verification checks the HMAC signature and then checks that the timestamp is within the configured timeout window.
- Requires a user seed attribute set on the request (e.g., authenticated username) to bind tokens to a specific user identity.
- URL-specific tokens append the target URL to the seed: `HMAC(userSeed + ":" + url + ":" + timestamp)`.

### Class Hierarchy

```
CSRFProtection (interface)
├── HMACCSRFProtection          # Stateless HMAC logic
└── SessionProtection           # Stateful session logic
    └── SesssionInterface       # Session abstraction (note typo in name)

J2EECSRFProtection (interface)  # J2EE adapter: ties a HttpServletRequest to a CSRFProtection
├── J2EEHmacCSRFProtection      # Delegates to HMACCSRFProtection
└── J2EESessionCSRFProtection   # Delegates to SessionProtection via J2EESession

CSRFProtectionFactory           # Returns J2EEHmacCSRFProtection or J2EESessionCSRFProtection
                                # based on ConfigUtil.isHmacMode()

CSRFFilter                      # Drop-in javax.servlet.Filter; calls CSRFProtectionFactory
ConfigUtil                      # Singleton; parses anticsrf.xml into a Properties object
```

---

## Configuration (`anticsrf.xml`)

The library is configured via an XML file loaded at filter init time. Default location: `WEB-INF/anticsrf.xml`. Can be overridden via filter `init-param` named `anticsrf_config`, or programmatically via `ConfigUtil.loadConfig(Config)`.

### Key configuration elements

| Element | Values | Description |
|---------|--------|-------------|
| `<mode>` | `session` (default) or `hmac` | Protection mode |
| `<token_attribute>` | string | Request/session attribute name for the token (default: `anticsrftoken`) |
| `<token_parametername>` | string | HTTP request parameter name for the submitted token (default: `tok`) |
| `<monitormode enabled="yes\|no">` | `yes`/`no` | When `yes`, CSRF failures are logged but requests are not blocked |
| `<error mode="...">` | `redirect`, `forward`, `status_code` | How to handle validation failures |
| `<exempt_urls><url>/path</url></exempt_urls>` | — | URLs that skip CSRF validation entirely |

#### Session-mode specific

```xml
<session_settings>
    <urlspecific>
        <url>/some/url</url>   <!-- URL-specific token scope -->
    </urlspecific>
    <onetimeuse>
        <url>/some/url</url>   <!-- Token consumed after one successful use -->
    </onetimeuse>
</session_settings>
```

#### HMAC-mode specific

```xml
<hmac_settings>
    <keyfile>/path/to/keyczar_key_dir</keyfile>
    <sitewide_timeout>30</sitewide_timeout>   <!-- seconds -->
    <seed_attribute_name>userseed</seed_attribute_name>
    <urlspecific>
        <url timeout="60">/some/url</url>   <!-- URL-specific with custom timeout -->
    </urlspecific>
</hmac_settings>
```

URL values must be relative paths (start with `/`) and match the pattern `[A-Za-z1-9_.~:/#@=;,'\-\?\[\]\+\*\{\}\&\$\|]+`.

---

## Integration Patterns

### Pattern 1: Drop-in `CSRFFilter` (recommended)

Register in `web.xml`:
```xml
<filter>
    <filter-name>CSRFFilter</filter-name>
    <filter-class>com.gdssecurity.anticsrf.CSRFFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>CSRFFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

The filter automatically generates a token on each request and verifies it on state-changing requests.

### Pattern 2: Custom filter using `CSRFProtectionFactory`

```java
J2EECSRFProtection csrfProtection = CSRFProtectionFactory.getCSRFProtection();
csrfProtection.setRequestObject(request);
if (!csrfProtection.verifyCSRFToken()) {
    response.sendError(403);
    return;
}
```

### Pattern 3: JSP Tag Library

Declare in JSP:
```jsp
<%@ taglib prefix="anticsrf" uri="http://www.gdssecurity.com" %>
```

Tags available (defined in `anticsrf.tld`):

| Tag | Class | Output |
|-----|-------|--------|
| `<anticsrf:forForm/>` | `CSRFTokenFormTag` | `<input type='hidden' name='tok' value='...'/>` |
| `<anticsrf:forRequest/>` | `CSRFTokenUrlTag` | Token value for query string |
| `<anticsrf:forFormUrlSpecific url="/path"/>` | `CSRFTokenUrlSpecificFormTag` | Hidden input with URL-specific token |
| `<anticsrf:forRequestUrlSpecific url="/path"/>` | `CSRFTokenUrlSpecificUrlTag` | URL-specific token value |
| `<anticsrf:csrfToken/>` | `CSRFToken` | Raw token value |

---

## Build System

The library uses **Apache Ant**. There is no Maven integration (it's on the roadmap per `TODO.md`).

### Build requirements
- Apache Ant
- Apache Tomcat (path set in `TOMCAT_HOME` environment variable for the servlet API JAR)
- PMD (optional, path set in `PMD_PATH` environment variable)

### Ant targets

| Target | Description |
|--------|-------------|
| `default` | Runs `compile` then `jar` |
| `compile` | Compiles `src/` to `build/classes/` |
| `jar` | Packages `anticsrf.jar` |
| `pmd` | Runs PMD using `pmd.xml` ruleset, outputs `pmd_gds_report.html` |

```bash
# Set required env vars
export TOMCAT_HOME=/path/to/tomcat
export PMD_PATH=/path/to/pmd/lib   # optional

cd AntiCSRFLibrary
ant                  # compile + jar
ant pmd              # static analysis
```

---

## Key Security Conventions

1. **Constant-time comparison**: Session mode token comparison uses `SecureCompare.isEqual()` (XOR all bytes, check result == 0) to prevent timing attacks. Never replace with `String.equals()`.

2. **Log sanitization**: All user-controlled values logged via `StringUtil.stripNewlines()` to prevent log injection.

3. **XML parsing**: `DocumentBuilderFactory` is configured with `disallow-doctype-decl=true` and `external-general-entities=false` to prevent XXE attacks.

4. **URL validation**: Config-time URL values are validated against an allowlist regex and must start with `/`.

5. **Output encoding**: JSP tags use `Encode.forHtmlAttribute()` (OWASP Java Encoder) on both token parameter name and value before writing to HTML.

6. **HMAC fallback seed**: When no user seed is found in the request attribute, HMAC mode falls back to `"anonymous"` and logs a warning. This weakens user-binding — ensure the user seed is always set before `CSRFFilter` runs.

7. **Monitor mode**: When `monitormode enabled="yes"`, CSRF failures are logged but the request proceeds. This should only be used temporarily for auditing; never leave enabled in production.

---

## Exception Hierarchy

All in `com.gdssecurity.anticsrf.exceptions`:

| Exception | When thrown |
|-----------|-------------|
| `CSRFConfigException` | Malformed or missing configuration |
| `CSRFSignerException` | Keyczar key file failure |
| `CSRFTokenGenerationException` | Token creation failure |
| `CSRFTokenVerificationException` | Token verification failure (also used to signal invalid token in filter) |
| `CSRFUserSeedException` | User seed issues |

---

## Known Issues / Typos

- `SesssionInterface` — three s's — is the session abstraction interface. **Do not rename** without updating all references (`SessionProtection`, `J2EESession`).
- `ConfigUtil` holds static state (parsed config, keyczar wrapper). This is effectively a singleton; calling `loadConfig()` a second time overwrites all state. Be careful in test contexts.

---

## Testing

There are no automated unit tests in this repository (adding test coverage is listed as high-priority in `TODO.md`). The `AntiCSRFTestHarness` is a deployable J2EE web application that exercises the library manually. It demonstrates:

- **Filter integration** via `CSRFFilter` (URL pattern `/filter/*`)
- **Custom filter integration** via `CustomCSRFFilter` (URL pattern `/custom/*`)
- **Session mode** site-wide, URL-specific, and one-time-use tokens
- **HMAC mode** with corresponding servlet/JSP pages

To deploy the test harness, copy the `AntiCSRFTestHarness/WebContent` directory into a servlet container (e.g., Tomcat) and supply a valid Keyczar key directory at the path configured in `anticsrf.xml`.

---

## Contribution Requirements

All contributions must include a Developer Certificate of Origin (DCO) sign-off:

```bash
git commit -s -m "Your commit message"
```

This adds `Signed-off-by: Your Name <email>` to the commit. See `CONTRIBUTING.md` for the full DCO text.

---

## Roadmap (from `TODO.md`)

- Maven integration
- Automated runtime token injection (similar to OWASP CSRFGuard)
- Form-specific token scope
- SLF4J logging support
- Double cookie submit pattern
- FindBugs/Fortify integration in build
- Developer tool to identify unprotected requests
