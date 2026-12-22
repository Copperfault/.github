# Copperfault

Independent security research and coordinated vulnerability disclosure.

We find memory-safety and logic vulnerabilities in open-source software through source
review and benign, local proof-of-concept validation, and report them privately to
maintainers under coordinated disclosure.

## Published security advisories

| Advisory | Project | Class | Severity | Fixed in | Credit |
|---|---|---|---|---|---|
| [GHSA-m2qc-4jx5-f895](https://github.com/go-gost/x/security/advisories/GHSA-m2qc-4jx5-f895) | GOST — [go-gost/x](https://github.com/go-gost/x) (Go) | Unauthenticated remote DoS — uncontrolled resource consumption (CWE-400/770) | High (7.5) | 0.33.1 | Copperfault LLC (Reporter) |
| [GHSA-8mj7-m9q6-r23m](https://github.com/go-gost/gosocks5/security/advisories/GHSA-8mj7-m9q6-r23m) | GOST — [go-gost/gosocks5](https://github.com/go-gost/gosocks5) (Go) | Remote DoS — out-of-bounds write (CWE-125/787) | High (7.5) | 0.5.1 | Copperfault LLC (Reporter) |
| [GHSA-98mg-3m7j-rp9j](https://github.com/hasenbanck/sevenz-rust2/security/advisories/GHSA-98mg-3m7j-rp9j) | [sevenz-rust2](https://github.com/hasenbanck/sevenz-rust2) (Rust) | Uncontrolled resource consumption (CWE-407) | Low | 0.26.0 | Copperfault-Admin (Reporter) |
| [RUSTSEC-2026-0628](https://rustsec.org/advisories/RUSTSEC-2026-0628.html) | [calamine](https://github.com/tafia/calamine) (Rust) | DoS — panics and unbounded allocation from crafted .xls / .xlsb / .ods files | High (7.5) | 0.39.0 | Copperfault LLC (Reporter) |
| [GHSA-9w8q-9fgj-7659](https://github.com/open-telemetry/opentelemetry-collector-contrib/security/advisories/GHSA-9w8q-9fgj-7659) | OpenTelemetry Collector Contrib — [open-telemetry/opentelemetry-collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib) (Go) | Unauthenticated remote DoS — integer overflow (CWE-190) | High (8.7) | 0.167.0 | Copperfault-Admin (Reporter) |
| [GHSA-qj3f-x6rr-xg75](https://github.com/plgd-dev/go-coap/security/advisories/GHSA-qj3f-x6rr-xg75) | go-coap — [plgd-dev/go-coap](https://github.com/plgd-dev/go-coap) (Go) | Unauthenticated remote DoS — NULL pointer dereference (CWE-476) | High (7.5) | 3.9.1 | Copperfault-Admin (Reporter) |
| [GHSA-w82p-vw47-p7wq](https://github.com/bluenviron/mediamtx/security/advisories/GHSA-w82p-vw47-p7wq) | MediaMTX — [bluenviron/mediamtx](https://github.com/bluenviron/mediamtx) (Go) | Unauthenticated remote DoS — divide by zero (CWE-369) | High | 1.22.0 | Copperfault-Admin (Reporter) |

> More advisories are in coordinated disclosure and will be listed here as they are published.

## Other public disclosures

Credited in a project's public fix history (no standalone advisory page):

- **DCMTK** (DICOM Toolkit) — heap buffer overflow in the dcmimgle pixel converter
  (`DiInputPixelTemplate::convert`, CWE-787), reachable by rendering a crafted DICOM image.
  Fixed November 2026; Copperfault is credited in the
  [fix commit](https://github.com/DCMTK/dcmtk/commit/ecf8ac0abeec5e8814e2cfcb5c25e88b6ccfe681).

## Contact

Security correspondence: security@copperfault.com
