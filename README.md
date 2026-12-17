# MASQUE HTTP/3 client example

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/152-masque-http3-go.png)](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=masque-http3-go-example&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=masque-http3-go-example&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=masque-http3-go-example&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=masque-http3-go-example&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What is MASQUE?](#what-is-masque)
- [Build and usage](#build-and-usage)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is MASQUE?

MASQUE is the IETF framework for tunnelling UDP and IP traffic over HTTP/3, defined for UDP by [RFC 9298 CONNECT-UDP](https://www.rfc-editor.org/rfc/rfc9298.html). The client opens an HTTP/3 connection to the proxy and sends a `CONNECT` request with `:protocol = connect-udp`; once the proxy answers `200`, UDP datagrams flow on that request stream.

For HTTP/3 it is the route that keeps the protocol intact end to end. A TCP-based proxy — HTTP `CONNECT` or SOCKS over TCP — forces a downgrade to HTTP/1.1 or HTTP/2, because there is no UDP underneath to carry QUIC. MASQUE keeps a QUIC connection all the way through the exit node, so the target sees genuine HTTP/3, and the same tunnel carries any other UDP traffic: DNS, WebRTC, SIP.

The Oxylabs MASQUE service listens on `masque.oxylabs.io:50000` and needs outbound UDP on port 50000. Authentication is HTTP Basic in the `Proxy-Authorization` header, using the usual proxy credentials, so location and session parameters in the username work exactly as they do over HTTP. One detail catches everyone the first time: a second QUIC stack runs inside the tunnel, so packet sizes have to be fixed and Path MTU Discovery disabled on both — the [protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=masque-http3-go-example&groupid=877) gives the exact numbers.

## Build and usage

This is an example in Go on how to proxy HTTP/3 requests through a MASQUE CONNECT-UDP capable proxy.

To build and run from source, have Go installed (https://go.dev/doc/install), then:

```shell
git clone https://github.com/oxylabs/masque-http3-go-example
cd masque-http3-go-example
go build -o masque-h3 .
./masque-h3 -u USERNAME -p PASSWORD [-t ipv4.oxylabs.io]
```

Usage (type `./masque-h3 --usage` after build):

```shell
  -insecure-origin
        skip TLS verification for the origin (default: false)
  -insecure-proxy
        skip TLS certificate verification for the proxy (default: false)
  -p string
        proxy password
  -proxy string
        proxy host (default "masque.oxylabs.io:50000")
  -t string
        target host (default "cloudflare-quic.com")
  -timeout duration
        timeout (default 30s)
  -tp int
        target port (default 443)
  -u string
        proxy user
```

*Google is a restricted target to use with UDP connection.*

## Practical use cases

| Use case | What the example shows |
| --- | --- |
| Confirming the tunnel | A request through `masque.oxylabs.io:50000` to a target of your choice |
| Authenticating | `-u` and `-p`, sent as HTTP Basic in `Proxy-Authorization` |
| Choosing a target | `-t` and `-tp`, defaulting to `cloudflare-quic.com` on port 443 |
| Building from source | `go build -o masque-h3 .` after cloning |
| Timeouts | `-timeout`, for connections that hang rather than fail |
| Testing against a lab endpoint | `-insecure-origin` and `-insecure-proxy`, for development only |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS, SOCKS5 over TCP and UDP, and HTTP/3 over MASQUE, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.95% success rate on residential traffic, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What do I need to build it?

A Go toolchain, and outbound UDP allowed on port 50000. Clone the repository and run `go build`.

### Why use MASQUE instead of SOCKS5 UDP?

Because it is the native HTTP/3 route: one QUIC connection end to end, no SOCKS header wrapping, and the same tunnel carries any UDP traffic. SOCKS5 `UDP ASSOCIATE` remains available at `socks.pr.oxylabs.io:7777` for clients that already speak it.

### Why does my connection hang with no error?

Almost always packet sizing. A second QUIC stack runs inside the tunnel, so Path MTU Discovery must be disabled and the packet sizes fixed on both stacks; otherwise the inner handshake packet exceeds the outer datagram limit and is dropped silently. The [protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=masque-http3-go-example&groupid=877) gives the values.

### Can I use location and session parameters?

Yes — they go in the username exactly as with HTTP proxies, for example `customer-USERNAME-cc-us-sessid-abc123`.

### Are there restricted targets?

Google is a restricted target over UDP connections, as the note above says. The documentation lists the current restrictions.

## Learn more

- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=masque-http3-go-example&groupid=877) — the pool behind the MASQUE endpoint
- [Protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=masque-http3-go-example&groupid=877) — MASQUE setup, packet sizes and status codes
- [residential-proxies](https://github.com/oxylabs/residential-proxies) — the product repository
- [gohttp3viaSOCKS5UDP](https://github.com/oxylabs/gohttp3viasocks5udp) — HTTP/3 over SOCKS5 UDP instead
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=masque-http3-go-example&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=masque-http3-go-example&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
