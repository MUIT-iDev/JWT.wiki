### **How To Use JWT**

*   **Topics**
    *   [Server REST Detail](#server-rest-detail)
    *   [API Versions (v1 vs v2) & Security Algorithms](#api-versions-v1-vs-v2--security-algorithms)
    *   [Over all REST Method detail](#over-all-rest-method-detail)
    *   [Token Payload Specifications (Claims)](#token-payload-specifications-claims)
    *   [Category Client Authen](#category-client-authen)
        *   [Method Authen](#method-authen)
            *   [/adfs/v1/authen/](#adfsv1authen)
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
| **v1** (Legacy) | **RS512** (RSA-SHA512) | RSA 8192-bit | `/v1/publickey`<br>`/v1/publickeypem` | `/v1/access` | Token signature ~1KB, เข้ากันได้กับระบบเดิมทุกระบบ |
| **v2** (Modern) | **ES512** (ECDSA) | ECDSA NIST P-521 curve | `/v2/publickey`<br>`/v2/publickeypem` | `/v2/access` | Token signature กะทัดรัด, Gen/Verify ไวกว่า ~10-20 เท่า, รองรับ High-throughput & Mobile |

> [!NOTE]
> - Endpoint `/v1/access` และ `/v2/access` รองรับ **Graceful Fallback**: สามารถส่ง Refresh Token ทั้งแบบใหม่ (ES512) หรือแบบเดิม (RS512) เพื่อแลก Access Token ได้อย่างไร้รอยต่อ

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
   <td>/adfs/v1/authen/</td>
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
    *   Client use for generate token key.

    *   ##### **Method Authen**
        *   ##### **/adfs/v1/authen/**
            *   Authen and get token refresh.
                *   Token refresh has expired in 4 hour.
                *   Token refresh send to you system, with redirect on method GET.
            *   **Package**
                *   **systemkey**
                    *   System Key.
            *   **Example.**
                *   Path
                    *   **{domain}<span style="text-decoration:underline;">/adfs/v1/authen/{GuiAuthKey}</span>**
                    *   **{domain}<span style="text-decoration:underline;">/adfs/v1/authen/{GuiAuthKey}?correlationId={UUID}</span>**
                    *   **{domain}<span style="text-decoration:underline;">/adfs/v1/authen/{GuiAuthKey}?correlationId={UUID}&option={optional}</span>**
                *   Receive
                    *   you can custom path for receive token refresh and or option.
                    *   {0} is Token refresh.
                    *   {1} is correlationId.
                    *   {2} is option (optional: string empty).
                    *   `http://localhost:8888/etc/#token={0}&correlationId={1}`
                    *   `http://domain.exp/token/{0}/{1}`
                    *   `http://your.domain/?token={0}&correlationId={1}`
                    *   `http://localhost:8888/etc/#token={0}&correlationId={1}&option={2}`
                    *   `http://domain.exp/token/{0}/{1}/{2}`
                    *   `http://your.domain/?token={0}&correlationId={1}&option={2}`


    *   ##### **Method /v1/access/ & /v2/access/**
        *   Get token access, with used token refresh from authen. And get token access for access API.
            *   Token access has expired in 3 minutes.
            *   Recommend to use token access for access API in 1 time, and request new token access for use API in next time.
        *   **Package**
            *   Base64 all parameter, with “.” (dot).
            *   **tokenRefresh**
                *   Used Data “tokenRefresh” from package **authen** (supports both ES512 and RS512)
            *   **systemkey**
                *   System Key.
        *   **Example**
            *   Function generate package
                *   **package = base64({tokenRefresh}.{GuiAuthKey})**
            *   Path (v1 or v2)
                *   **{domain}/v2/access** (package with header)
                *   **{domain}/v2/access?correlationId={UUID}**
                *   **{domain}/v2/access?package={package}&correlationId={UUID}**
                *   *(Or `{domain}/v1/access` for legacy endpoint)*

    *   ##### **Flow Authen**

[<img src="https://cdn-mahidol.pages.dev/media/5ydoUcDP04XytFWUkbEyu5" width="600">](https://cdn-mahidol.pages.dev/media/5ydoUcDP04XytFWUkbEyu5)


[(top)](#how-to-use-jwt)

---


*   ##### **Category System Authen**
    *   System use for generate token key.
    *   **Method /v1/access/ & /v2/access/**
        *   Get token access, with used API Key. And get token access for access API.
            *   Token access has expired in 3 minutes.
            *   Recommend to use token access for access API in 1 time, and request new token access for use API in next time.
        *   **Package**
            *   No Package.
        *   **Example**
            *   Path
                *   **{domain}/v2/access/{APIKey}**
                *   **{domain}/v2/access/{APIKey}?correlationId={UUID}**
                *   *(Or `{domain}/v1/access/{APIKey}` for legacy endpoint)*
    *   ##### **Flow Authen**

[<img src="https://cdn-mahidol.pages.dev/media/2HdtFKADFKDOUln8hWDBbv" width="600">](https://cdn-mahidol.pages.dev/media/2HdtFKADFKDOUln8hWDBbv)


[(top)](#how-to-use-jwt)

---


*   ##### **Category API Verify Signature**
    *   API Service use for verify signature from token access.
    *   ##### **Method Public Key (v1 & v2)**
        *   **Version 1 (RS512 - RSA 8192-bit):**
            *   `/v1/publickey` (Base64 CSP blob format)
            *   `/v1/publickeypem` (PEM format `-----BEGIN PUBLIC KEY-----`)
        *   **Version 2 (ES512 - ECDSA P-521 curve):**
            *   `/v2/publickey` (Base64 SPKI format)
            *   `/v2/publickeypem` (PEM format `-----BEGIN PUBLIC KEY-----`)
        *   [Document & libraries](https://jwt.io/libraries)
        *   **Package**
            *   Base64 all parameter, with “.” (dot).
            *   **tokenAccess**
                *   Used Data “tokenAccess” from package request API Authorization.
            *   **systemKey**
                *   System key
        *   **Example**
            *   Path
                *   **{domain}/v2/publickey** (package with header)
                *   **{domain}/v2/publickey?package={package}**
                *   **{domain}/v2/publickeypem?package={package}**
                *   *(Or `/v1/...` for RSA endpoints)*
    *   ##### **Flow Verify Signature**

[<img src="https://cdn-mahidol.pages.dev/media/2K93XgDL5s75SjWmOsYAdJ" width="600">](https://cdn-mahidol.pages.dev/media/2K93XgDL5s75SjWmOsYAdJ)


[(top)](#how-to-use-jwt)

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
