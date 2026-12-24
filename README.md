# Mojette Transform Encodings

Working source for the individual Internet-Draft `draft-haynes-nfsv4-flexfiles-v2-mojette`.
This is an author repository; it is not a working-group adoption or
a Datatracker submission.

This document specifies encoding identifiers or byte transformations
independently of the consuming storage protocol. Requirements is
background; FFv2 framing, XDR parameter carriage, NFS errors, and
recovery operations belong to the Base and Chunks specifications.

## Build

```sh
make                  # paginated text and HTML
make pdf              # PDF using the same RFC pagination
make check-source     # draft structure and reference checks
make xdr              # extract this document's XDR declarations
```

The build uses [i-d-template](https://github.com/martinthomson/i-d-template).
See its [setup instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md)
for dependencies. CI checks the source and saves rendered artifacts.
It does not submit a draft or publish a website.

## Family and review sequence

Requirements and Rationale goes first. Base and Chunks form one
coordinated review group; Registry and the six encoding specifications
form another. Trusted Stateids, Requirements, the encoding track,
core, Proxy Server, and Delta Writes are six planned tracks. Normative
references determine publication holds; the core can publish before
the optional Proxy and Delta extensions.

- [Requirements and Rationale for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-requirements)
- [The Flexible File Version 2 Layout Type](https://github.com/ietf-wg-nfsv4/flexfiles-v2)
- [Chunk Substrate and Operations for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-chunks)
- [Encoding Framework and Registry](https://github.com/loghyr/flexfiles-v2-encoding-registry)
- [Reed-Solomon Vandermonde Encoding](https://github.com/loghyr/flexfiles-v2-rs-vandermonde)
- [Mojette Transform Encodings](https://github.com/loghyr/flexfiles-v2-mojette)
- [PASSTHROUGH Encoding](https://github.com/loghyr/flexfiles-v2-passthrough)
- [REPLICATED Encoding](https://github.com/loghyr/flexfiles-v2-replicated)
- [XOR Parity Encoding](https://github.com/loghyr/flexfiles-v2-xor-parity)
- [Linux md RAID Encoding](https://github.com/loghyr/flexfiles-v2-linux-md-raid)
- [pNFS Trusted Stateid Control Protocol](https://github.com/loghyr/trusted-stateids)

The existing [proxy](https://github.com/ietf-wg-nfsv4/flexfiles-v2-proxy-server)
and [delta-write](https://github.com/ietf-wg-nfsv4/flexfiles-v2-delta-writes)
companions remain separate. Their source citations now identify the
owning split specifications. Submission and publication are separate
steps.

## Provenance

Extracted from the flexible file v2 layout source at commit
`c3bf1ac8c101` on 2026-12-23. `SOURCE-MAP.json` records source
section ownership and hashes. The historical split supplied the
boundaries; the extracted protocol text comes from the current source.
Operation numbers, error values, flags, and wire declarations are
preserved. See [STYLE.md](STYLE.md) and [CONTRIBUTING.md](CONTRIBUTING.md).


## Submission and publication identity

The base remains draft-haynes-nfsv4-flexfiles-v2 and continues its
revision history; the separate layout-named candidate is retired.
The six planned tracks are Trusted Stateids; Requirements; Registry
and six encoding specifications; Base and Chunks; Proxy Server; and
Delta Writes. The encoding track is independent of the consuming
protocols. Proxy and Delta depend on the core, without a dependency
from core to either extension. Base and Chunks form the only
multi-document normative cycle. Exact edges and submission versions
are recorded in the Requirements repository's PUBLICATION-PLAN.md
and PUBLICATION-PLAN.json.
