# Copperfault

Independent security research and coordinated vulnerability disclosure.

We find memory-safety and logic vulnerabilities in open-source software through source
review and benign, local proof-of-concept validation, and report them privately to
maintainers under coordinated disclosure.

## Published security advisories

| Advisory | Project | Class | Severity | Fixed in | Credit |
|---|---|---|---|---|---|
| [GHSA-98mg-3m7j-rp9j](https://github.com/hasenbanck/sevenz-rust2/security/advisories/GHSA-98mg-3m7j-rp9j) | [sevenz-rust2](https://github.com/hasenbanck/sevenz-rust2) (Rust) | Uncontrolled resource consumption (CWE-407) | Low | 0.26.0 | Copperfault-Admin (Reporter) |

> More advisories are in coordinated disclosure and will be listed here as they are published.

## Other public disclosures

Credited in a project's public fix history (no standalone advisory page):

- **DCMTK** (DICOM Toolkit) — heap buffer overflow in the dcmimgle pixel converter
  (`DiInputPixelTemplate::convert`, CWE-787), reachable by rendering a crafted DICOM image.
  Fixed November 2026; Copperfault is credited in the
  [fix commit](https://github.com/DCMTK/dcmtk/commit/ecf8ac0abeec5e8814e2cfcb5c25e88b6ccfe681).

A live list of every advisory in the GitHub Advisory Database that credits our account:
**https://github.com/advisories?query=credit%3ACopperfault-Admin**
(Repository advisories appear in that search once GitHub ingests them into the global
database, which can lag publication.)

## Contact

Security correspondence: security@copperfault.com
