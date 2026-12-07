System Network Integration

Purpose

Use operating-system network settings to provide centralized network configuration and security for Chromium-based applications.

Supported settings

1. Proxy settings
    * HTTP/HTTPS
    * SOCKS4/SOCKS5
    * PAC configuration
    * System proxy discovery
2. SSL/TLS settings
    * TLS protocol policies
    * Cipher suite policies
    * Secure connection validation
3. Certificate revocation
    * CRL
    * OCSP
    * Certificate status verification
4. Certificate and private key stores
    * Root certificates
    * Intermediate certificates
    * User certificates
    * OS-backed private keys

Architecture

Chromium Application
|
Chromium Network Service
|
System Network Integration Layer
|
Operating System Security and Network APIs
|
External Network

Design requirements

* Respect operating-system proxy configuration.
* Preserve certificate validation.
* Integrate with native certificate stores.
* Respect administrator security policies.
* Avoid bypassing system trust policies.
* Support platform-specific implementations.

LMLM / Web4browser integration

Implement a System Network Integration Layer containing:

* Proxy Manager
* TLS Manager
* Certificate Manager
* Key Store Adapter
* Revocation Manager
* Network Policy Engine
