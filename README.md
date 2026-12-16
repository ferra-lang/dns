# Ferra DNS

A minimal DNS resolver for [Ferra](https://github.com/ferra-lang/ferra).

Ferra DNS resolves hostnames to literal IP addresses using ordinary Ferra code on top of `std::net` and `std::fs`. No compiler support is needed.

## Features

- Literal IPv4 and IPv6 addresses are returned without a lookup.
- `/etc/hosts` lookup (exact name match, IPv4 before IPv6).
- A and AAAA queries to the first nameserver in `/etc/resolv.conf`.
- UDP first, with DNS-over-TCP fallback (RFC 7766) when the UDP send fails or the reply is truncated.
- CNAME chains (up to 8 hops) and name compression pointers.
- `join_host_port` to build `std::net` addresses, with IPv6 brackets.
- No external dependencies.

## Install

```sh
ferra add dns
```

Packages are published through the [Ferra registry](https://github.com/ferra-lang/registry).

## Quick start

```ferra
let addrs = dns::lookup_host("example.com")?;
// e.g. ["93.184.216.34", "2606:2800:220:1:248:1893:25c8:1946"]

let addr = dns::join_host_port(&addrs[0], 443);
// "93.184.216.34:443", or "[::1]:443" for an IPv6 address
let stream = std::net::TcpStream::connect(&addr);
```

## API overview

| Function | Description |
| --- | --- |
| `lookup_host(name: &str) -> Result<Vec<String>, String>` | Resolve a hostname to IP address strings (IPv4 first, IPv6 without brackets) |
| `join_host_port(ip: &str, port: i32) -> String` | `"127.0.0.1" + 80` -> `"127.0.0.1:80"`, `"::1" + 80` -> `"[::1]:80"` |

`lookup_host` errors:

| Error | Cause |
| --- | --- |
| `"invalid hostname"` | Empty name, bad characters, or over 253 bytes |
| `"unknown host"` | No records or NXDOMAIN |
| `"dns lookup failed"` | No readable nameserver, IO error, malformed reply, or timeout on both transports |

## Build and test

```sh
ferra build
ferra test
```

Run the example:

```sh
cd examples/demo
ferra run
```

## Current scope

- Only the first nameserver in `/etc/resolv.conf` is used. Platforms without `/etc/hosts` and `/etc/resolv.conf` can only resolve literal addresses.
- A and AAAA records only. Each transport has a fixed 2-second read timeout.
- No caching. `/etc/hosts` is read again on every call.
- The TCP fallback exists because the dev sandbox blocks UDP `sendto` (EPERM).
- There are no `#[test]` cases in this package yet.

## License

See [LICENSE](LICENSE).
