### **How To Use JWT**

*   **Topics**
    *   [Server REST Detail](#server-rest-detail)
    *   [Over all REST Method detail](#over-all-rest-method-detail)
    *   [Token Payload Specifications (Claims)](#token-payload-specifications-claims)
    *   [Category Client Authen](#category-client-authen)
        *   [Method Authen](#method-authen)
            *   [/adfs/v1/authen/](#adfsv1authen)
        *   [Method /v1/access/](#method-v1access)
        *   [Flow Authen](#flow-authen)
    *   [Category System Authen](#category-system-authen)
        *   [Flow Authen](#flow-authen-1)
    *   [Category API Verify Signature](#category-api-verify-signature)
        *   [Method /v1/publickey/](#method-v1publickey)
        *   [Flow Verify Signature](#flow-verify-signature)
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

*   ##### **Over all REST Method detail**



<table>
  <tr>
   <td rowspan="2" >
<strong>Category</strong>
   </td>
   <td rowspan="2" ><strong>Method Get</strong>
   </td>
   <td colspan="2" ><strong>Parameter</strong>
   </td>
   <td rowspan="2" ><strong>Parameter Detail</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Query</strong>
   </td>
   <td><strong>Header</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" ><strong>Client Authen</strong>
   </td>
   <td>/adfs/v1/authen/
   </td>
   <td colspan="2" >-
   </td>
   <td>GuiAuthKey
   </td>
  </tr>
  <tr>
   <td>/v1/access/
   </td>
   <td colspan="2" >package
   </td>
   <td>tokenRefresh<strong>.</strong>GuiAuthKey
   </td>
  </tr>
  <tr>
   <td rowspan="2"><strong>System Authen</strong>
   </td>
   <td>/v1/regToken/
   </td>
   <td colspan="2" >-
   </td>
   <td>token
   </td>
  </tr>
<tr>
   <td>/v1/access/
   </td>
   <td colspan="2" >-
   </td>
   <td>SystemAuthKey
   </td>
  </tr>
  <tr>
   <td><strong>API Verify Signature</strong>
   </td>
   <td>/v1/publickey/
   </td>
   <td colspan="2" >package
   </td>
   <td>tokenAccess.ApiVerifyKey 
   </td>
  </tr>
</table>

[(top)](#how-to-use-jwt)

---

*   ##### **Token Payload Specifications (Claims)**
    *   JSON data structure inside the Token after decoding.
    *   **Token Refresh Payload (`AuthenPayloadRefresh`)**
        *   Used for requesting a new Token Access without re-authenticating (Expires in 4 hours).
```json
{
  "ProcessId": "uuid-string",      // Unique Identifier (Nonce) for the authentication process
  "Type": "refresh",               // Token type
  "Exp": 17250000000000000,        // Expiration time in DateTime.Ticks format
  "Id": "uuid-string",             // Token Id
  "Staff": true,                   // true = Staff, false = Non-staff / Student / Others
  "SystemKey": "your-system-key",  // System Key of the requesting system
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


    *   ##### **Method /v1/access/**
        *   Get token access, with used token refresh from authen. And get token access for access API.
            *   Token access has expired in 3 minutes.
            *   Recommend  to use token access for access API in 1 time, and request new token access for use API in next time.
        *   **Package**
            *   Base64 all parameter, with “.” (dot).
            *   **tokenRefresh**
                *   Used Data “tokenRefresh” from package **authen**
            *   **systemkey**
                *   System Key.
        *   **Example**
            *   Function generate package
                *   **package = base64({tokenRefresh}.{GuiAuthKey})**
            *   Path
                *   **{domain}/v1/access** (package with header)
                *   **{domain}/v1/access?correlationId={UUID}**
                *   **{domain}/v1/access?package={package}&correlationId={UUID}**
    *   ##### **Flow Authen**

[<img src="https://drive.google.com/uc?id=1mJO0gcaQRAiyKVhx5WiFHSfx6wkqK0qk" width="600">](https://drive.google.com/uc?id=1mJO0gcaQRAiyKVhx5WiFHSfx6wkqK0qk)
<img width="7192" height="5262" alt="image" src="https://github.com/user-attachments/assets/ebda901a-81f8-4c11-9bd1-a7273bdb877d" />


[(top)](#how-to-use-jwt)

---


*   ##### **Category System Authen**
    *   System use for generate token key.
    *   **Method /v1/access/**
        *   Get token access, with used API Key. And get token access for access API.
            *   Token access has expired in 3 minutes.
            *   Recommend  to use token access for access API in 1 time, and request new token access for use API in next time.
        *   **Package**
            *   No Package.
        *   **Example**
            *   Path
                *   **{domain}/v1/access/{APIKey}**
                *   **{domain}/v1/access/{APIKey}?correlationId={UUID}**
    *   ##### **Flow Authen**

[<img src="https://drive.google.com/uc?id=1Pglj3KNwfhzEgVtXhXo06GQGXPU9agzl" width="600">](https://drive.google.com/uc?id=1Pglj3KNwfhzEgVtXhXo06GQGXPU9agzl)
<img width="7192" height="5150" alt="image" src="https://github.com/user-attachments/assets/1a8d1b0f-8b45-4bc5-8b77-eac758552ecd" />


[(top)](#how-to-use-jwt)

---


*   ##### **Category API Verify Signature**
    *   API Service use for verify signature from token access.
    *   ##### **Method /v1/publickey/**
    *   ##### **Method /v1/publickeypem/**
        *   Get public key for verify signature token access.
        *   [Document & libraries](https://jwt.io/libraries)
        *   **Package**
            *   Base64 all parameter, with “.” (dot).
            *   **tokenAccess**
                *   Used Data “tokenAccess” from package request API Authorization.
            *   **systemKey**
                *   System key
        *   **Example**
            *   Path
                *   **{domain}/v1/publickey** (package with header)
                *   **{domain}/v1/publickey?package={package}**
                *   **{domain}/v1/publickey?package={package}&correlationId={UUID}**
    *   ##### **Flow Verify Signature**

[<img src="https://drive.google.com/uc?id=1WA2Eyb2Sv_bpPX-sjH85rOuAZPXFYC8i" width="600">](https://drive.google.com/uc?id=1WA2Eyb2Sv_bpPX-sjH85rOuAZPXFYC8i)
<img width="7192" height="5150" alt="image" src="https://github.com/user-attachments/assets/10a52bc4-4eb3-465a-9cf2-7587c784e6dd" />


[(top)](#how-to-use-jwt)
