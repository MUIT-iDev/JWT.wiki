### **How To Use JWT**

*   **Topics**
    *   [Server REST Detail](#server-rest-detail)
    *   [API Versions (v1 vs v2) & Security Algorithms](#api-versions-v1-vs-v2--security-algorithms)
    *   [Over all REST Method detail](#over-all-rest-method-detail)
    *   [Token Payload Specifications (Claims)](#token-payload-specifications-claims)
    *   [Category Client Authen](#category-client-authen)
        *   [Method Authen](#method-authen)
            *   [/saml/v1/authen/](#samlv1authen)
        *   [Method Access (v1 & v2)](#method-v1access--v2access)
        *   [Flow Authen](#flow-authen)
    *   [Category System Authen](#category-system-authen)
        *   [Flow Authen](#flow-authen-1)
    *   [Category API Verify Signature (v1 & v2)](#category-api-verify-signature)
        *   [Method Public Key (v1 & v2)](#method-public-key)
        *   [Flow Verify Signature](#flow-verify-signature)
    *   [Verify Signature Code Examples](#verify-signature-code-examples)
---

*   ##### **Server REST Detail**
    *   Domain
        *   {domain}
    *   Protocol
        *   https
    *   Port
        *   443
    *   Exp.
        *   `https://domain.name`

[(top)](#how-to-use-jwt)

---

*   ##### **API Versions (v1 vs v2) & Security Algorithms**

| Version | Signature Algorithm | Key Spec / Curve | Public Key Endpoints | Access Endpoint | Performance & Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **v1** (Legacy) | **RS512** (RSA-SHA512) | RSA 8192-bit | `/v1/publickey`<br>`/v1/publickeypem` | `/v1/access` | Token signature ~1KB; backward compatible with all legacy applications |
| **v2** (Modern) | **ES512** (ECDSA) | ECDSA NIST P-521 curve | `/v2/publickey`<br>`/v2/publickeypem` | `/v2/access` | Compact token signature, ~10-20x faster gen/verify, optimal for high-throughput & mobile apps |

#### **Why ECDSA ES512 (NIST P-521) is Shorter Yet Superior to RSA**
A common observation when comparing public keys is that ECDSA keys appear dramatically shorter than RSA keys. However, in modern cryptography, **key length does not directly correlate with security strength across different mathematical families**:

1. **Security Strength Equivalence (NIST Guidelines)**:
   - **ECDSA P-521 (521 bits)** provides a symmetric security strength of **~256 bits of entropy**.
   - To achieve the equivalent 256-bit security level using RSA, an astronomical **15,360-bit key** would be required.
   - Traditional RSA-2048 only delivers ~112 bits of security, and RSA-4096 delivers ~128 bits. P-521 far surpasses both while maintaining a compact physical footprint.

2. **Underlying Mathematics**:
   - **RSA** relies on the integer factorization problem ($N = p \times q$). Sub-exponential factorization methods (like the General Number Field Sieve / GNFS) require RSA keys to be exceptionally long (2048 to 8192+ bits) to defend against factoring attacks.
   - **ECDSA (P-521)** relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP). No sub-exponential algorithm exists to solve ECDLP; breaking it requires exponential time ($\mathcal{O}(\sqrt{n})$ using Pollard's rho algorithm). Consequently, every single bit of the curve delivers raw cryptographic strength.

3. **Performance & Network Efficiency**:
   - **Compact Header Footprint**: ES512 signatures are only 132 bytes (raw $r, s$ points), whereas RS512 / RSA-8192 signatures weigh over 1,024 bytes (1 KB). This drastically reduces bandwidth consumption across microservices and HTTP Authorization headers.
   - **10x–20x Higher Verification Throughput**: ECC mathematical operations require far fewer CPU cycles than multi-thousand-bit modular exponentiation in RSA, freeing CPU overhead on downstream API Gateways and Resource Servers.
   - **CNSA Compliance**: NIST P-521 is approved under the NSA Commercial National Security Algorithm (CNSA) Suite for protecting top-secret classification data.

> [!NOTE]
> - Both `/v1/access` and `/v2/access` endpoints feature **Graceful Fallback**: clients may exchange either modern **ES512** refresh tokens or legacy **RS512** refresh tokens seamlessly without disruption.

[(top)](#how-to-use-jwt)

---

*   ##### **Over all REST Method detail**

<table>
  <tr>
   <td rowspan="2"><strong>Category</strong></td>
   <td rowspan="2"><strong>Version</strong></td>
   <td rowspan="2"><strong>Method GET</strong></td>
   <td colspan="2"><strong>Parameter</strong></td>
   <td rowspan="2"><strong>Parameter Detail</strong></td>
  </tr>
  <tr>
   <td><strong>Query</strong></td>
   <td><strong>Header</strong></td>
  </tr>
  <tr>
   <td rowspan="3"><strong>Client Authen</strong></td>
   <td>v1</td>
   <td>/saml/v1/authen/</td>
   <td colspan="2">-</td>
   <td>GuiAuthKey</td>
  </tr>
  <tr>
   <td>v1</td>
   <td>/v1/access/</td>
   <td colspan="2">package</td>
   <td>tokenRefresh<strong>.</strong>GuiAuthKey (RS512 / ES512)</td>
  </tr>
  <tr>
   <td>v2</td>
   <td>/v2/access/</td>
   <td colspan="2">package</td>
   <td>tokenRefresh<strong>.</strong>GuiAuthKey (ES512 / RS512)</td>
  </tr>
  <tr>
   <td rowspan="3"><strong>System Authen</strong></td>
   <td>v1</td>
   <td>/v1/regToken/</td>
   <td colspan="2">-</td>
   <td>token</td>
  </tr>
  <tr>
   <td>v1</td>
   <td>/v1/access/</td>
   <td colspan="2">-</td>
   <td>SystemAuthKey</td>
  </tr>
  <tr>
   <td>v2</td>
   <td>/v2/access/</td>
   <td colspan="2">-</td>
   <td>SystemAuthKey</td>
  </tr>
  <tr>
   <td rowspan="4"><strong>API Verify Signature</strong></td>
   <td>v1 (RSA)</td>
   <td>/v1/publickey/</td>
   <td colspan="2">package</td>
   <td>tokenAccess.ApiVerifyKey (Base64 CSP Blob)</td>
  </tr>
  <tr>
   <td>v1 (RSA)</td>
   <td>/v1/publickeypem/</td>
   <td colspan="2">package</td>
   <td>tokenAccess.ApiVerifyKey (PEM Format)</td>
  </tr>
  <tr>
   <td>v2 (ECDSA)</td>
   <td>/v2/publickey/</td>
   <td colspan="2">package</td>
   <td>tokenAccess.ApiVerifyKey (Base64 SPKI)</td>
  </tr>
  <tr>
   <td>v2 (ECDSA)</td>
   <td>/v2/publickeypem/</td>
   <td colspan="2">package</td>
   <td>tokenAccess.ApiVerifyKey (PEM Format)</td>
  </tr>
</table>

[(top)](#how-to-use-jwt)

---

*   ##### **Token Payload Specifications (Claims)**
    *   JSON data structure inside the Token after decoding.
    *   **Token Refresh Payload (`AuthenPayloadRefresh`)**
        *   Used for requesting a new Token Access without re-authenticating (Expires in 4 hours).
        *   Signed using **ES512 (ECDSA NIST P-521)** for high performance and lightweight payload.
```json
{
  "ProcessId": "uuid-string",      // Unique Identifier (Nonce) for the authentication process
  "Type": "refresh",               // Token type
  "Exp": 17250000000000000,        // Expiration time in DateTime.Ticks format
  "Id": "uuid-string",             // Token Id
  "Staff": true,                   // true = Staff, false = Non-staff / Student / Others
  "Service": "ADFS"                // Authentication Service type (e.g., ADFS, SSO, ThaID)
}
```
    *   **Token Access Payload (`AuthenPayloadAccess`)**
        *   Used as a Token Access attached to the API Request header (Expires in 3 minutes).
```json
{
  "ProcessId": "uuid-string",
  "Type": "access",
  "Exp": 17250000000000000,
  "Id": "uuid-string",
  "Staff": true,                   // true = Staff, false = Non-staff / Student / Others
  "SystemKey": "your-system-key",
  "Service": "UAS",                
  "AccessType": "system",          // Access type (e.g., "system" or "client")
  "NameEn": "John Doe",            // User's English name
  "NameTh": "จอห์น โด",             // User's Thai name
  "Email": ["john.doe@mahidol.edu"], // Array of user's emails
  "UID": "1234567",                // User ID (e.g., Student ID or Staff ID)
  "SystemKeyRefresh": "your-system-key" 
}
```
*(Note: If the Service is `ADFS:ThaID`, additional claims like `FirstTh`, `MidTh`, `LastTh`, `FirstEn`, `MidEn`, `LastEn` are included).*

[(top)](#how-to-use-jwt)

---

*   ##### **Category Client Authen**
    *   Client authentication to obtain tokens.

    *   ##### **Method Authen**
        *   ##### **/saml/v1/authen/**
            *   Authenticate and receive a refresh token.
                *   Token refresh expires in 4 hours.
                *   Token refresh is returned to your system via HTTP GET redirection.
            *   **Package**
                *   **systemkey**
                    *   System Key.
            *   **Example.**
                *   Path
                    *   **{domain}<span style="text-decoration:underline;">/saml/v1/authen/{GuiAuthKey}</span>**
                    *   **{domain}<span style="text-decoration:underline;">/saml/v1/authen/{GuiAuthKey}?correlationId={UUID}</span>**
                    *   **{domain}<span style="text-decoration:underline;">/saml/v1/authen/{GuiAuthKey}?correlationId={UUID}&option={optional}</span>**
                *   *(Note: Legacy requests to `/adfs/v1/authen/` will be automatically 302-redirected to `/saml/v1/authen/` for seamless backward compatibility).*
                *   Receive
                    *   You can customize the destination path to receive token refresh and/or optional parameters:
                    *   `{0}` is Token refresh.
                    *   `{1}` is correlationId.
                    *   `{2}` is option (optional: empty string).
                    *   `http://localhost:8888/etc/#token={0}&correlationId={1}`
                    *   `http://domain.exp/token/{0}/{1}`
                    *   `http://your.domain/?token={0}&correlationId={1}`
                    *   `http://localhost:8888/etc/#token={0}&correlationId={1}&option={2}`
                    *   `http://domain.exp/token/{0}/{1}/{2}`
                    *   `http://your.domain/?token={0}&correlationId={1}&option={2}`


    *   ##### **Method /v1/access/ & /v2/access/**
        *   Obtain a token access using the refresh token received from authentication.
            *   Token access expires in 3 minutes.
            *   Recommended practice: use token access for one API session/call, and request a fresh token access for subsequent calls.
        *   **Package**
            *   Base64 encoded parameters, separated by a dot (`.`):
            *   **tokenRefresh**
                *   Refresh token value obtained from authentication (supports both ES512 and RS512).
            *   **systemkey**
                *   System Key.
        *   **Example**
            *   Generate package function:
                *   **package = base64({tokenRefresh}.{GuiAuthKey})**
            *   Path (v1 or v2):
                *   **{domain}/v2/access** (package in request header)
                *   **{domain}/v2/access?correlationId={UUID}**
                *   **{domain}/v2/access?package={package}&correlationId={UUID}**
                *   *(Or `{domain}/v1/access` for legacy endpoint)*

    *   ##### **Flow Authen**

[<img src="https://cdn-mahidol.pages.dev/media/5ydoUcDP04XytFWUkbEyu5" width="600">](https://cdn-mahidol.pages.dev/media/5ydoUcDP04XytFWUkbEyu5)


[(top)](#how-to-use-jwt)

---


*   ##### **Category System Authen**
    *   System-to-system authentication for generating access tokens.
    *   **Method /v1/access/ & /v2/access/**
        *   Obtain a token access using an authorized API Key.
            *   Token access expires in 3 minutes.
            *   Recommended practice: request a fresh token access per API interaction batch.
        *   **Package**
            *   No Package required.
        *   **Example**
            *   Path:
                *   **{domain}/v2/access/{APIKey}**
                *   **{domain}/v2/access/{APIKey}?correlationId={UUID}**
                *   *(Or `{domain}/v1/access/{APIKey}` for legacy endpoint)*
    *   ##### **Flow Authen**

[<img src="https://cdn-mahidol.pages.dev/media/2HdtFKADFKDOUln8hWDBbv" width="600">](https://cdn-mahidol.pages.dev/media/2HdtFKADFKDOUln8hWDBbv)


[(top)](#how-to-use-jwt)

---


*   ##### **Category API Verify Signature**
    *   API Services use public keys to verify signatures of incoming access tokens.
    *   ##### **Method Public Key (v1 & v2)**
        *   **Version 1 (RS512 - RSA 8192-bit):**
            *   `/v1/publickey` (Base64 CSP blob format)
            *   `/v1/publickeypem` (PEM format `-----BEGIN PUBLIC KEY-----`)
        *   **Version 2 (ES512 - ECDSA P-521 curve):**
            *   `/v2/publickey` (Base64 SPKI format)
            *   `/v2/publickeypem` (PEM format `-----BEGIN PUBLIC KEY-----`)
        *   [Document & libraries](https://jwt.io/libraries)
        *   **Package**
            *   Base64 encoded parameters, separated by a dot (`.`):
            *   **tokenAccess**
                *   Token access extracted from the incoming API Authorization request.
            *   **systemKey**
                *   System Key.
        *   **Example**
            *   Path:
                *   **{domain}/v2/publickey** (package in request header)
                *   **{domain}/v2/publickey?package={package}**
                *   **{domain}/v2/publickeypem?package={package}**
                *   *(Or `/v1/...` for RSA endpoints)*
    *   ##### **Flow Verify Signature**

[<img src="https://cdn-mahidol.pages.dev/media/2K93XgDL5s75SjWmOsYAdJ" width="600">](https://cdn-mahidol.pages.dev/media/2K93XgDL5s75SjWmOsYAdJ)


[(top)](#how-to-use-jwt)

---

*   ##### **Best Practice: Inspect JWT Header (`alg`) Before Fetching Public Key**

When supporting both **v2 (`ES512`)** and **v1 (`RS512`)** tokens during migration, **do not** blindly call `/v2/publickey` first and fall back to `/v1/publickey` on exception. Doing so wastes an unnecessary HTTP round-trip and incurs exception-handling CPU overhead for every v1 token.

Instead, inspect the unverified JWT Header (the first segment before `.`) in memory (microseconds, zero network cost):
- Base64Url-decode the first segment and read the `"alg"` claim:
  - If `alg == "ES512"` $\rightarrow$ call `/v2/publickey` (or `/v2/publickeypem`) once.
  - If `alg == "RS512"` $\rightarrow$ call `/v1/publickey` (or `/v1/publickeypem`) once.
  - *(Optional Safety Net)*: Only fall back if `"alg"` is missing or unrecognized.

---

*   ##### **Verify Signature Code Examples**

#### **C# (.NET 8 / 9 / 10) - Verify ES512**
```csharp
using System.Security.Cryptography;
using Jose;

// 1. Get Public Key PEM from GET /v2/publickeypem
string pem = await httpClient.GetStringAsync("https://{domain}/v2/publickeypem?package=" + package);

// 2. Import ECDSA P-521 Public Key
using var ecdsa = ECDsa.Create();
ecdsa.ImportFromPem(pem);

// 3. Decode & Verify ES512
string payloadJson = JWT.Decode(tokenAccess, ecdsa, JwsAlgorithm.ES512);
```

#### **Node.js (jsonwebtoken / jose) - Verify ES512**
```javascript
const jwt = require('jsonwebtoken');

// 1. Get Public Key PEM from GET /v2/publickeypem
const publicKeyPem = await fetch('https://{domain}/v2/publickeypem?package=' + package).then(r => r.text());

// 2. Verify Token
try {
  const decoded = jwt.verify(tokenAccess, publicKeyPem, { algorithms: ['ES512'] });
  console.log('Valid claims:', decoded);
} catch (err) {
  console.error('Signature invalid:', err.message);
}
```

#### **Python (PyJWT) - Verify ES512**
```python
import jwt

# 1. Get Public Key PEM from GET /v2/publickeypem
public_key_pem = requests.get(f"https://{domain}/v2/publickeypem?package={package}").text

# 2. Verify Token
try:
    payload = jwt.decode(token_access, public_key_pem, algorithms=["ES512"])
    print("Valid claims:", payload)
except jwt.InvalidSignatureError:
    print("Invalid signature!")
```

[(top)](#how-to-use-jwt)
