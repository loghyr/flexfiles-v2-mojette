---
title: Mojette Transform Encodings for the Flexible File Version 2 Layout Type
abbrev: Mojette Encodings
docname: draft-haynes-nfsv4-flexfiles-v2-mojette-latest
category: std
date: {DATE}
consensus: false
ipr: trust200902
area: Web and Internet Transport
workgroup: Network File System Version 4
keyword: Internet-Draft
stand_alone: true
pi:
- toc
- sortrefs
- symrefs
- docmapping
- comments
venue:
  group: Network File System Version 4
  type: Working Group
  mail: nfsv4@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/nfsv4/
  github: loghyr/flexfiles-v2-mojette
author:
- ins: T. Haynes
  name: Thomas Haynes
  email: loghyr@gmail.com
  org: Hammerspace
normative:
  I-D.haynes-nfsv4-flexfiles-v2:
    title: Parallel NFS (pNFS) Flexible File Layout Version 2
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-10
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-10
    display: BASE
  I-D.haynes-nfsv4-flexfiles-v2-chunks:
    title: Chunk Substrate and Operations for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-chunks-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-chunks-00
    display: CHUNKS
  I-D.haynes-nfsv4-flexfiles-v2-encoding-registry:
    title: Encoding Framework and Registry for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-encoding-registry-00
    display: ENCODINGS
informative:
  I-D.haynes-nfsv4-flexfiles-v2-requirements:
    title: Requirements and Rationale for the Flexible File Version 2 Layout
      Type
    author:
    - ins: T. Haynes
      name: Thomas Haynes
    seriesinfo:
      Internet-Draft: draft-haynes-nfsv4-flexfiles-v2-requirements-00
    date: '2026-12-24'
    target: https://datatracker.ietf.org/doc/html/draft-haynes-nfsv4-flexfiles-v2-requirements-00
    display: REQUIREMENTS
  KATZ:
    title: Questions of Uniqueness and Resolution in Reconstruction from Projections
    author:
    - name: M. Katz
    date: 1978
    seriesinfo:
      Springer: ''
  NORMAND:
    title: A Geometry Driven Reconstruction Algorithm for the Mojette Transform
    author:
    - name: N. Normand
    - name: A. Kingston
    - name: P. Evenou
    date: 2006
    seriesinfo:
      LNCS: 4245, pp. 122-133, DGCI 2006
submissiontype: IETF

--- abstract

This document specifies the systematic and non-systematic Mojette Transform encodings for the Flexible File Version 2 Layout Type.
It is part of a family of specifications extending Parallel NFS
(pNFS), which separates metadata management from data access.

--- note_Note_to_Readers

This is an individual submission and does not reflect Working Group
consensus. Source and discussion information appear above.

--- middle

# Introduction

Parallel NFS (pNFS) separates file metadata management from data
access on storage devices. This document specifies the systematic and non-systematic Mojette Transform encodings for the Flexible File Version 2 Layout Type.

The layout and chunk protocol are specified in
{{I-D.haynes-nfsv4-flexfiles-v2}} and
{{I-D.haynes-nfsv4-flexfiles-v2-chunks}}.

The encoding framework and registry are specified in
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}.

# Requirements Language

{::boilerplate bcp14-tagged}

# Mojette Transform Encoding (FFV2_ENCODING_MOJETTE_SYSTEMATIC, FFV2_ENCODING_MOJETTE_NON_SYSTEMATIC) {#sec-mojette-encoding}

## Overview

The Mojette Transform is an erasure coding technique based on discrete
geometry rather than algebraic field operations.  It computes 1D
projections of a 2D grid along selected directions.  Given enough
projections, the original grid can be reconstructed exactly.

The transform operates on fixed-width words combined with bitwise
XOR -- the additive group of `(GF(2))^(W*8)` where W is the
element width in bytes.  Encoders and decoders MUST use XOR;
modular integer addition is not equivalent and is not
interoperable.  XOR has no carry chain, is its own inverse (so
the residual subtraction in reconstruction is identical to the
forward accumulation), and scales straightforwardly to wider
SIMD lanes (NEON, SSE, AVX, AVX-512) without requiring
multiplicative Galois field operations.

For interoperability, this specification pins the element width
to `W = 8` bytes (64 bits) for both
FFV2_ENCODING_MOJETTE_SYSTEMATIC and
FFV2_ENCODING_MOJETTE_NON_SYSTEMATIC in this revision.  All
implementations MUST use W = 8; a future revision (or a distinct
registered encoding type) may lift the fixed width, at which
point it becomes a wire-visible parameter.  Fixing W in this
revision prevents an interoperability hazard: the same shard
input XOR'd at W = 4 versus W = 8 produces different bin values
that appear "close but wrong" to a mismatched decoder.

## Grid Structure

Data is arranged as a P x Q grid of unsigned integer elements,
where P is the number of columns and Q is the number of rows.
For k data shards of S bytes each with W-byte elements:

~~~
P = S / W       (columns per row)
Q = k           (rows = data shards)
~~~

## Directions

A direction is a pair of coprime integers (p_i, q_i).  This
specification pins all directions to q_i = 1 for both Mojette
encoding types (systematic and non-systematic) in this
revision.  Non-unity q_i values may be introduced by a future
distinct registered encoding type.

For n = k + m total shards (Mojette non-systematic) or m parity
shards (Mojette systematic), the direction set is determined by
the following mandatory rule on the shard count N (N = n for
non-systematic, N = m for systematic).

For N even (N = 2t):
:  `directions = { (p, 1) : p in {-t, -t+1, ..., -1, 1, 2, ..., t} }`
   -- symmetric around zero, giving `|directions| = 2t = N`.

For N odd (N = 2t + 1):
:  `directions = { (p, 1) : p in {-t, -t+1, ..., -1, 1, 2, ..., t, t+1} }`
   -- asymmetric by including one additional positive magnitude
   so that `|directions| = 2t + 1 = N`.

Direction slots are then sorted by `p_i` ascending (most-negative
p first, most-positive p last) to give the canonical direction
order.  The direction in slot i is used to compute the projection
for shard slot (k + i) in systematic form, or for shard slot i in
non-systematic form.  Examples:

- N = 4 (even): p = {-2, -1, 1, 2}
- N = 6 (even): p = {-3, -2, -1, 1, 2, 3}
- N = 3 (odd):  p = {-1, 1, 2}
- N = 5 (odd):  p = {-2, -1, 1, 2, 3}

Two implementations that follow this algorithm on the same N
generate identical direction sets in identical slot order and
therefore identical shard layouts.  Implementations MUST NOT
diverge from this algorithm (e.g., by using a different
tie-breaking rule for odd N) without registering a distinct
encoding type.

## Forward Transform (Encoding)

For each direction (p_i, q_i), the forward transform computes a 1D
projection.  Each bin XORs the grid elements that lie on a discrete
line through the grid.  This specification adopts the bin
convention of {{NORMAND}}: a grid cell at (row, col) maps to bin

~~~
b = row * p + col * q - off
~~~

where off is chosen so that the smallest reachable bin index is 0
(off = min over all (row, col) in [0, Q) x [0, P) of row * p + col * q).
All implementations MUST use this convention -- the alternative
"transposed" convention `b = col * p - row * q + off` produces a
different bin ordering and is not interoperable.

The full forward transform along direction (p, q) is then:

~~~
Projection(b, p, q) = XOR over all (row, col) where
                       row * p + col * q - off = b
                       of Grid[row][col]
~~~

The number of bins B in a projection is:

~~~
B(p, q, P, Q) = |p| * (Q - 1) + |q| * (P - 1) + 1
~~~

For q = 1, this simplifies to:

~~~
B = abs(p) * (Q - 1) + P
~~~

The byte size of the projection is B * W.

## Katz Reconstruction Criterion

Reconstruction from a set of `n` projections is possible if and
only if the Katz criterion {{KATZ}} holds over those `n`
projections:

~~~
SUM(i=1..n) |q_i| >= Q    OR    SUM(i=1..n) |p_i| >= P
~~~

With q_i = 1 pinned for every direction (see the Directions
subsection above), the q-sum simplifies to n >= Q.

For the non-systematic form, `n = k + m` and every direction
counts toward the criterion.  The criterion holds for the
initial encoding (design-time check on the direction set) and
must continue to hold after any losses; the surviving
projections must satisfy Katz over the same grid dimensions
(P, Q).

For the systematic form, the raw data rows act as
"projections at direction (p=0, q=1)": row `r` is `Grid[r]` and
contributes `q = 1` toward the q-sum of the Katz criterion.
For an arbitrary loss pattern with `r` data-row losses and `s`
parity-projection losses (with `r + s <= m`), the surviving set
comprises `k - r` data rows (each `q_i = 1`) and `m - s` parity
projections.  Decoding proceeds by:

1. Subtracting the contributions of the `k - r` surviving data
   rows from the `m - s` surviving parity projections (the
   "residual").
2. Applying the corner-peeling algorithm over the residual to
   recover the `r` missing rows.

Step 2 succeeds if and only if the Katz criterion holds over
the `m - s` residual projections against the `r x P` unknown
sub-grid.  Substituting: the criterion reduces to
`m - s >= r` (q-sum, since q_i = 1 for every parity direction
and the unknown-grid Q is r) OR the analogous p-sum condition
over the residual.  Because the mandatory direction algorithm
above generates `m` projections with distinct nonzero p values,
the p-sum condition also holds for any loss pattern with
`r + s <= m`; the systematic form therefore achieves
Maximum-Distance-Separable-like recovery up to `m` combined
data-row and parity-projection losses.

## Inverse Transform (Decoding)

The choice of inverse algorithm is purely an implementer concern:
all correct inverses produce byte-identical plaintext from the same
shards and bin layout, so the choice has no on-the-wire impact.
Two well-known algorithms apply.

The corner-peeling algorithm:

1. Count how many unknown elements contribute to each bin.
2. Find any bin with exactly one contributor (singleton).
3. Recover the element, XOR it back through all projections.
4. Repeat until all elements are recovered.

Corner peeling runs in O(n * P * Q) and is the simplest correct
inverse.  Implementations MAY instead use the geometry-driven
inverse of {{NORMAND}}, which precomputes a recurrence over the
sorted projection slopes and walks each line once: it eliminates
the inner singleton search and runs substantially faster on the
parameter ranges typical of flexible file v2 layout deployments (high redundancy,
wide stripes), with no change to the shards or to the
reconstructed plaintext.

## Systematic Mojette

In the systematic form (FFV2_ENCODING_MOJETTE_SYSTEMATIC), the first
k shards are the original data rows and the remaining m shards are
projections.  Healthy reads require no decoding.

Reconstruction of missing data rows proceeds via the
corner-peeling algorithm of {{NORMAND}}:

1. Load available parity projections.
2. Subtract contributions of present data rows (residual).
3. Corner-peel the residual to recover missing rows.

Reconstruction cost is O(m * k) -- a fundamental advantage over RS
at wide geometries (k >= 8).

## Non-Systematic Mojette

In the non-systematic form (FFV2_ENCODING_MOJETTE_NON_SYSTEMATIC),
all k + m shards are projections.  Every read requires the full
inverse transform.  This provides constant performance regardless of
failure count, but at higher baseline read cost than systematic.

## Mojette Shard Sizes and Layout

Slot-to-direction mapping:

: The canonical shard layout for Mojette is:

  Systematic (FFV2_ENCODING_MOJETTE_SYSTEMATIC):

  : shard slots `0..k-1` carry the k data rows (row r in slot
    r); shard slots `k..k+m-1` carry the m parity projections
    in the canonical direction order defined in the Directions
    subsection above (direction slot i occupies shard slot
    `k + i`).

  Non-systematic (FFV2_ENCODING_MOJETTE_NON_SYSTEMATIC):

  : shard slots `0..k+m-1` carry the n = k + m parity
    projections in the canonical direction order (direction
    slot i occupies shard slot i).

Bin ordering within a projection:

: Within a projection shard the bins are serialized in
  ascending bin-index order (bin 0 first, bin B-1 last), with
  no gap or header.  Each bin value is `W = 8` bytes wide; the
  W-byte element is serialized in big-endian byte order (the
  same order the data-row shards present their W-byte grid
  elements in).

Projection sizes:

: Unlike Reed-Solomon, Mojette parity shard sizes vary by
  direction:

| Direction (p, q) | Bins (B) for P=512, Q=4 | Size (bytes, W=8) |
|---
| (-3, 1) | 521 | 4168 |
| (-2, 1) | 518 | 4144 |
| (-1, 1) | 515 | 4120 |
| (1, 1) | 515 | 4120 |
| (2, 1) | 518 | 4144 |
| (3, 1) | 521 | 4168 |
{: #tbl-mojette-proj-sizes title="Mojette projection sizes for 4+2, 4KB shards, W=8"}

Chunk sizing for variable-length projections:

: When a projection shard is written via `CHUNK_WRITE` /
  `CHUNK_FINALIZE` / `CHUNK_COMMIT`, the shard is divided into
  chunks by the following mapping.  Let `shard_bytes = B * W`
  be the projection shard's total byte size (where B is the
  number of bins per the B formula above
  ({{tbl-mojette-proj-sizes}} uses it) applied to the shard's
  direction (p, q) and the grid dimensions (P, Q)):

  - `num_chunks = ceil(shard_bytes / chunk_size)`
  - Chunk `j` (for j = 0..num_chunks-1) covers the shard byte
    range `[j * chunk_size, min((j+1) * chunk_size,
    shard_bytes))`.
  - The final chunk (chunk `num_chunks - 1`) MAY be shorter
    than `chunk_size` if `shard_bytes` is not a multiple of
    `chunk_size`; all other chunks are exactly `chunk_size`
    bytes.

The `chunk_size` value is a per-mirror parameter and does not
vary across the parity projections of a single file, even
though the shard sizes vary.  For a file with parity
projections of sizes `S_i = B_i * W`, the number of chunks per
shard is `ceil(S_i / chunk_size)` per shard; a reader that
requests chunk offset `>= S_i` on shard i receives
`NFS4ERR_PAYLOAD_LOST` (per {{Section 8.1.5 of I-D.haynes-nfsv4-flexfiles-v2-chunks}}) with a
short read reporting the shard's true byte length.

# Security Considerations

An encoding provides redundancy against data loss. It does not
authenticate a writer or establish the integrity of reconstructed
data. The chunk checksum, authorization, and repair validation
requirements in {{I-D.haynes-nfsv4-flexfiles-v2-chunks}} and
{{I-D.haynes-nfsv4-flexfiles-v2}} apply to each encoding defined here.
An implementation validates the layout's geometry and bounds
before allocating buffers or processing encoded data.

# IANA Considerations

This document supplies the encoding specification for values
2 (FFV2_ENCODING_MOJETTE_SYSTEMATIC) and
3 (FFV2_ENCODING_MOJETTE_NON_SYSTEMATIC)
in the registry established by
{{I-D.haynes-nfsv4-flexfiles-v2-encoding-registry}}. The registry
document contains the initial assignment table.

--- back

# Acknowledgments
{:numbered="false"}

The contributors to the original flexible file v2 layout draft
made these specifications possible. The full acknowledgments
appear in {{I-D.haynes-nfsv4-flexfiles-v2-requirements}}.

The Mojette Transform specification was contributed by Pierre
Evenou, drawing on the work of Nicolas Normand, Benoit Parrein,
and the discrete geometry research group at the University of Nantes.
