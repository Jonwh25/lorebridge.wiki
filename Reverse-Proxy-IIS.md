# Reverse proxy — IIS (Windows)

IIS can proxy to the LoreBridge backend using the **Application Request Routing
(ARR)** and **URL Rewrite** extensions.

> [!NOTE]
> Caddy for Windows is simpler to configure and handles TLS automatically.
> Consider [using Caddy](Reverse-Proxy-Caddy) on Windows unless you have an
> existing IIS deployment.

## Requirements

The reverse proxy must:

- Terminate TLS and forward requests over HTTP to `127.0.0.1:3210`
- Strip the `/lorebridge-api` path prefix before proxying
- Forward the `Authorization` header without modification
- Proxy WebSocket connections (used by the Foundry module adapter)
- Pass `X-Forwarded-For` and related headers

## Prerequisites

1. Install **IIS** via Windows Features or Server Manager.
2. Install **Application Request Routing (ARR)** from the
   [IIS downloads page](https://www.iis.net/downloads/microsoft/application-request-routing).
3. Install **URL Rewrite** from the
   [IIS downloads page](https://www.iis.net/downloads/microsoft/url-rewrite).
4. Obtain a TLS certificate for your domain and bind it to your IIS site.

## Enable proxy in ARR

1. Open **IIS Manager**.
2. Select the server node.
3. Open **Application Request Routing Cache**.
4. In the **Actions** pane, select **Server Proxy Settings**.
5. Check **Enable proxy** and select **Apply**.

## URL Rewrite rule

Add the following to your site's `web.config`. If your Foundry site already has
a `web.config`, add the LoreBridge rule inside the existing
`<rewrite><rules>` section, before any catch-all rule.

```xml
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <!-- LoreBridge — must appear before Foundry catch-all -->
        <rule name="LoreBridge API" stopProcessing="true">
          <match url="^lorebridge-api/(.*)" />
          <action type="Rewrite" url="http://127.0.0.1:3210/{R:1}" />
          <serverVariables>
            <set name="HTTP_X_FORWARDED_PROTO" value="https" />
          </serverVariables>
        </rule>

        <!-- Your existing Foundry rule below -->
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

## WebSocket support

1. In IIS Manager, select the site.
2. Open **Application Request Routing Cache → Server Proxy Settings**.
3. Ensure **WebSocket** support is enabled (available in ARR 3.0+).

Alternatively, install the **WebSocket Protocol** Windows Feature:

```powershell
Install-WindowsFeature Web-WebSockets
```

## Verify

```powershell
Invoke-RestMethod https://<YOUR_DOMAIN>/lorebridge-api/health
```

Expected response:

```
status          : ok
service         : lorebridge-backend
version         : 0.2.0
pairingEnabled  : True
```

Do not open port 3210 directly to the internet. All external traffic must go
through the reverse proxy.

## Next step

[Pair the Foundry module](Foundry-Pairing)
