### **How To Use JWT**

*   **Topics**
    *   [Server REST Detail](#server-rest-detail)
    *   [Over all REST Method detail](#over-all-rest-method-detail)
    *   [Category Client Authen](#category-client-authen)
        *   [Method Authen](#method-authen)
            *   [/v1/authen/](#v1authen)
            *   [/adfs/v1/authen/](#adfsv1authen)
        *   [Method /v1/access/](#method-v1access)
        *   [Method /v1/status/](#method-v1status)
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
        *   https://{domain}/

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
   <td rowspan="4" ><strong>Client Authen</strong>
   </td>
   <td>/v1/authen/
   </td>
   <td colspan="2" >package
   </td>
   <td>username<strong>.</strong>password<strong>.</strong>systemKey
   </td>
  </tr>
  <tr>
   <td>/adfs/v1/authen/
   </td>
   <td colspan="2" >-
   </td>
   <td>systemKey
   </td>
  </tr>
  <tr>
   <td>/v1/access/
   </td>
   <td colspan="2" >package
   </td>
   <td>tokenRefresh<strong>.</strong>systemKey
   </td>
  </tr>
  <tr>
   <td>/v1/status/
   </td>
   <td colspan="2" >package
   </td>
   <td>statusAuthen<strong>.</strong>systemKey
   </td>
  </tr>
  <tr>
   <td><strong>System Authen</strong>
   </td>
   <td>/v1/access/
   </td>
   <td colspan="2" >-
   </td>
   <td>APIKey
   </td>
  </tr>
  <tr>
   <td><strong>API Verify Signature</strong>
   </td>
   <td>/v1/publickey/
   </td>
   <td colspan="2" >package
   </td>
   <td>tokenAccess.systemKey
   </td>
  </tr>
</table>

[(top)](#how-to-use-jwt)

---


*   ##### **Category Client Authen**
    *   Client use for generate token key.

    *   ##### **Method Authen**
        *   ##### **/v1/authen/**
            *   Authen and get token refresh.
                *   Token refresh has expired in 12 hour.
                *   When fail 3 time in 10 minutes, system has lock your username 1 hour, and then automatic unlock for your username.
            *   **Package**
                *   Base64 all parameter, with “.” (dot).
                *   **username **
                    *   reverse(base64(username)) same MU account.
                *   **password**
                    *   reverse(base64(password)) same MU account.
                *   **systemkey**
                    *   System Key.
            *   **Example.**
                *   Function generate package
                    *   **package** = base64({**username**}.{**password**}.{**systemkey**})
                *   Path
                    *   **{server}<span style="text-decoration:underline;">/v1/authen?package=</span>**{**package**}

        *   ##### **/adfs/v1/authen/**
            *   Authen and get token refresh.
                *   Token refresh has expired in 12 hour.
                *   Token refresh send to you system, with redirect on method GET.
            *   **Package**
                *   **systemkey**
                    *   System Key.
            *   **Example.**
                *   Path
                    *   **server<span style="text-decoration:underline;">/adfs/v1/authen/{systemkey}</span>**
                *   Receive
                    *   you can custom path for receive token refresh.
                    *   {0} is Token refresh.
                    *   `http://localhost:8888/etc/#token={0}`
                    *   `http://domain.exp/token/{0}`
                    *   `http://your.domain/?token={0}`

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
                *   **package** = base64({**tokenRefresh**}.{**systemkey**})
            *   Path
                *   **{server}<span style="text-decoration:underline;">/v1/access?package=</span>**{**package**}
    *   ##### **Method /v1/status/**
        *   Get status detail from authen **package**(tokenRefresh).
        *   **Package**
            *   Base64 all parameter, with “.” (dot).
            *   **statusAuthen**
                *   Used Data “statusAuthen” from package **authen**
            *   **systemkey**
                *   System Key.
        *   **Example.**
            *   Function generate package
                *   **package** = base64({**statusAuthen**}.{**systemkey**})
            *   Path
                *   **{server}<span style="text-decoration:underline;">/v1/status?package=</span>**{**package**}
    *   ##### **Flow Authen**

![](https://drive.google.com/uc?export=view&id=1SGZODm_0lpVBFhYik73eQOAT-4fghGz_)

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
                *   **{server}<span style="text-decoration:underline;">/v1/access/{APIKey}</span>**
    *   ##### **Flow Authen**

![](https://drive.google.com/uc?export=view&id=1UWfsWJXuswK-XIWL2AMyE1TkmXVaOdtI)

[(top)](#how-to-use-jwt)

---


*   ##### **Category API Verify Signature**
    *   API Service use for verify signature from token access.
    *   ##### **Method /v1/publickey/**
    *   ##### **Method /v1/publickeypem/**
        *   Get public key for verify signature token access.
        *   **Package**
            *   Base64 all parameter, with “.” (dot).
            *   **tokenAccess**
                *   Used Data “tokenAccess” from package request API Authorization.
            *   **systemKey**
                *   System key
        *   **Example**
            *   Path
                *   **{server}<span style="text-decoration:underline;">/v1/publickey?package=</span>**{**package**}
    *   ##### **Flow Verify Signature**

![](https://drive.google.com/uc?export=view&id=16PoSp0Xa0BB0Blk30iULH7DB3lpKpVC3)

[(top)](#how-to-use-jwt)