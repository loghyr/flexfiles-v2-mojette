# Mojette Transform Encodings for the Flexible File Version 2 Layout Type

Working source for the individual Internet-Draft `draft-haynes-nfsv4-flexfiles-v2-mojette`.
This is an author repository; it is not a working-group adoption or
a Datatracker submission.

This document specifies the systematic and non-systematic Mojette Transform encodings for the Flexible File Version 2 Layout Type.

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

Requirements and Rationale goes first. Layout and Chunks form a
coordinated review group. Encoding Framework and Registry and the
individual encoding specifications form another. Documents may be
scheduled on different IESG telechats. Actual normative references
determine publication holds and can connect these editorial groups
into a larger publication cluster.

- [Requirements and Rationale for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-requirements)
- [The Flexible File Version 2 Layout Type](https://github.com/ietf-wg-nfsv4/flexfiles-v2)
- [Chunk Substrate and Operations for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-chunks)
- [Encoding Framework and Registry for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-encoding-registry)
- [Reed-Solomon Vandermonde Encoding for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-rs-vandermonde)
- [Mojette Transform Encodings for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-mojette)
- [PASSTHROUGH Encoding for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-passthrough)
- [REPLICATED Encoding for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-replicated)
- [XOR Parity Encoding for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-xor-parity)
- [Linux md RAID Encoding for the Flexible File Version 2 Layout Type](https://github.com/loghyr/flexfiles-v2-linux-md-raid)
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
Trusted Stateids and Requirements are independent publication groups.
The base, Chunks, Registry, six encoding documents, Proxy, and Delta
form one eleven-document normative dependency component. The versioned
submission set and exact graph are recorded in the Requirements
repository's PUBLICATION-PLAN.md and PUBLICATION-PLAN.json.
