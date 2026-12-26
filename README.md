# ClusterBoundaryBerth v1.0

[配布ZIPをダウンロード](./ClusterBoundaryBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Keep logical links stable while reorganizing nested scene or system diagrams.**

A small offline Graphviz authoring/preflight tool for story maps, game region
diagrams, production dependencies and architecture sketches. A real edge still
joins two fixed nodes; its visible endpoints may clip to deliberately chosen
cluster borders. Reparent groups or nodes, recalculate exclusive boundaries,
protect certain endpoints across revisions, and verify the resulting native
Graphviz output. No arbitrary DOT parser or layout optimizer.

## Run
Python 3.12 standard library only for generation. Installed Graphviz dot
2.42.4 tested for native review. Free, offline, no API keys or fees.

    python3 -B cluster_boundary_berth.py examples/01-demo.json my-graph
    python3 -B native_review.py my-graph my-native

Destination directories must not exist. Original input is never overwritten.
plan.json identifies real endpoints, ordered ancestor paths, eligible clusters,
selection, lock flags and specific HOLD reasons for before and after.
before-raw.dot / after-raw.dot always show the authored logical structure
without compound clipping. A complete revision candidate emits before.dot or
after.dot. A revision with any failed side or lock emits no candidate DOT.
Raw DOT is a reference, not an approved candidate. Exit 0 means both
revisions are candidates, 2 means one or more HOLD or invalid input.
Invalid input produces no directory.

Review uses actual dot -Tjson and -Tsvg for raw and candidate layouts.
The new review directory holds per-revision JSON/SVG, and receipt.json.
Only a candidate whose checked requirements agree and has no native warnings
or raw validation issues yields before-approved.svg / after-approved.svg.
Exit 0 only if both revisions NATIVE_APPROVED, 2 otherwise; a prior valid
revision may still be approved even when the other is an INPUT_HOLD.
Native engine failure is UNVERIFIED rather than approval. Use approved SVG
for the declared boundary contract, not a guarantee of visual quality.
Open only tool-generated DOT from your own project, not untrusted arbitrary DOT.

## JSON model
See examples/01-demo.json. Root version=1, groups, nodes, before, after, edges.
- groups: 1..80 stable IDs → {label,color} where RGB #RRGGBB; nodes: 2..160
  stable IDs → {label}. IDs start with ASCII letter and contain letters,
  digits, underscore or hyphen, ≤48 chars. Labels 1..64 printable ASCII,
  no backslashes or < > markup; quotes allowed. No custom attributes,
  hyperlinks, file includes, image paths or HTML labels.
- before/after: {parents, membership,rankdir}. parents maps every group to
  parent stable group ID or null (root). membership maps every real node to
  one group or null (root). All groups must have descendant nodes,
  strict acyclic tree/forest, ≤8 levels. rankdir LR/TB/RL/BT.
  Same stable groups and nodes across revisions, membership/parents can change.
- edges: 1..320 explicit records with stable unique id, tail/head real node
  IDs, label, tail_boundary, head_boundary, lock_tail, lock_head (booleans),
  dir (forward/both/none). Self-loops excluded in this profile; named parallel
  edges allowed. Real endpoint pair, label and arrow direction are preserved.
  Each boundary policy:
  - none: real node boundary.
  - inner: deepest exclusive ancestor cluster; outer: shallowest exclusive
    ancestor cluster. If no exclusive cluster exists, return real node.
  - inner!/outer!: same, but if no eligible cluster HOLD.
  - exact:GROUPID: that exact group must contain this endpoint but not the
    other endpoint; otherwise HOLD. Unknown group is invalid input.
  A lock requires the chosen boundary (including real node/null) to be the
  same before and after. A failed before boundary cannot be reused by lock.
  No heuristic or silent relaxation. If before fails without a lock, after may
  independently succeed. ≤2 MB input, duplicate JSON keys rejected.

## Algorithm and native check
For each node compute its enclosing cluster path from root to leaf. At an
edge side, remove ancestors shared with the opposite endpoint. This is
equivalent to the set of clusters containing this endpoint exclusively.
Choose deepest/shallowest or the explicit requested member. Real endpoints
are always encoded as node IDs, never replaced by dummy nodes; group names
and node IDs have distinct hex-encoded namespaces. The selected ltail/lhead
becomes the logical clipping boundary in dot with compound=true. A side
without selected cluster uses actual node. The DOT edge remains at root level
to avoid accidentally redeclaring endpoints inside another cluster.
Neither rank positions nor spline routes are fixed between revisions.

Native JSON object IDs/gvids and descendants are checked against the declared
paths, along with nested bounding-box containment, real edge pair, labels,
direction and ltail/lhead metadata. Spline pos s/e tags (arrow tip) or first/
last numeric points (no arrow) are compared with the actual cluster bb or
actual rectangular node polygon. Euclidean distance to the finite boundary
segments ≤1.1 pt; raw and candidate labels must agree, and SVG must contain
all rendered identities. This checks endpoint attachment only, not all curve
segments, route aesthetics, intersections, labels/edge overlaps, accessibility,
layout invariance or editability in another app. Multi-spline/unknown data
holds rather than guesses. Other Graphviz versions/layout engines,
physical output, arbitrary real graphs and non-rectangular nodes untested.

## Verified
31 synthetic inputs (28 valid, 3 invalid); 14 additional malformed and
existing-destination tests. 56 revisions, 42 candidates and 14 policy HOLDs;
808 planned side decisions: 517 selected clusters, 291 real-node choices,
23 side errors including 2 locked boundary changes. Independent subtree-set
closure and actual DOT inspection for 671 seeded extra projects:
1,342 revisions; 868 candidates, 474 held; 21,752 side decisions
(10,349 selected cluster, 11,403 real-node, 1,737 errors; 82 locked changes).

Actual dot 2.42.4: 56 raw graphs, 42 candidate graphs. Every candidate passed
the defined native gate: 612 candidate endpoints (388 cluster, 224 node);
all within 1.1 pt, maximum observed 0.48 pt. Raw 808 endpoints also verified.
79 group-path changes and 35 unlocked/valid selected-boundary changes.
Three actual wrong-DOT controls detected:
1. Valid but wrong inner boundary: ltail mismatch and endpoint misses expected outer boundary.
2. Shared ancestor as logical tail: Graphviz warning (head inside tail cluster)
   plus boundary mismatch.
3. A different real head with an otherwise plausible group: real endpoint mismatch.
Mixed valid-before/locked-after-HOLD CLI verified with exit 2. Overview PDF
uses native Graphviz PNGs and is not a rendering-equivalence claim.
No browser rendering, UI design, real game data, public release or fabrication.

See examples, results, verification, overview.pdf, SOURCES.md. All original
synthetic data, MIT, no upstream source copied or bundled dependencies.
Full replay: `bash tests/verify_release.sh /new/proof` with same Python,
Graphviz dot and ReportLab (overview). Every regenerated file is byte-checked.
