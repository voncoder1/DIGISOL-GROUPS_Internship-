# Gateway and Backend Demonstration Evidence

The screenshots in `screenshots/` document the observed gateway and application behaviour.

- `gateway-tls-certificate.png` shows the certificate details for `13.60.223.54`, including the Digisol organization and Network Engineering unit. The matching subject and issuer indicate a self-signed certificate.
- `backend-2-response-through-gateway.png` shows the public gateway address returning the Backend 2 application message. The browser address bar shows HTTP for this particular capture.
- `gateway-http-timeout.png` records a browser timeout when requesting the gateway over HTTP. It is included as troubleshooting evidence and is not presented as a successful page-load test.

The backend instances use private addresses in the VPC. The backend security group allows TCP 5000 from `Digisol-Nginx-SG`, rather than from the public internet. The rule configuration is documented in `Project-2-Secure-VPC/security-rules.md`.

Use the certificate screenshot as evidence of the configured TLS certificate, not as proof by itself that the browser successfully loaded the complete site over HTTPS.
