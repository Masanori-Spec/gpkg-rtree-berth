# GpkgRtreeBerth 1.0

[配布ZIPをダウンロード](./GpkgRtreeBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: README.ja.md） · MIT · Offline command line

A GeoPackage's RTree index can be structurally healthy yet disagree with
the features it indexes. Missing IDs or rectangles that do not contain
the geometry may make a real spatial query miss a feature. Orphan IDs
can remain after an external edit. SQLite's ordinary integrity check and
RTree structural check alone are insufficient to identify this logical
mismatch.

GpkgRtreeBerth repairs only logical rows in an existing supported spatial
index. The actual GeoPackageBinary feature BLOBs (including envelope and
WKB), feature IDs, attributes, other ordinary table contents, registered
extension and maintenance-trigger definitions remain unchanged. It does
not rewrite geometry, drop and recreate an index, or directly modify the
RTree shadow tables.

Actual native evidence（配布ZIP内: examples/overview.png）

## Quick start

Python 3.11+ with stdlib sqlite3 supporting serialize/deserialize, native
float32 RTree and rtreecheck. No additional package or account for the
model CLI, network, external API or fee. Use a trusted, closed, standalone
GeoPackage snapshot with no WAL/journal sidecar; never a concurrently
edited GIS database.

```sh
python gpkg_rtree.py audit examples/missing_ghost_shift/source.gpkg
python gpkg_rtree.py repair examples/missing_ghost_shift/source.gpkg my-copy.gpkg --expect-sha256 HASH_FROM_AUDIT
```

Replace the placeholder with the observed exact source hash. Review the
layer names, missing, orphan and under-containing IDs, old/true/new bounds
in the receipt. The output is a new .gpkg only; source untouched, no
overwriting. Exit 0 = complete; 2 = HOLD. When no row repair is needed,
the result is a byte-identical copy.

By default, an existing finite RTree rectangle that contains the true WKB
envelope stays exactly as-is, even if wider than the local SQLite canonical
rectangle. This avoids replacing harmless outward-rounding differences
between library versions or an existing broader bounding box. To explicitly
normalize such rows to your installed engine's canonical representation,
review with the same option first:

```sh
python gpkg_rtree.py audit examples/containing_tighten/source.gpkg --tighten
python gpkg_rtree.py repair examples/containing_tighten/source.gpkg tight-copy.gpkg --expect-sha256 HASH_FROM_AUDIT --tighten
```

This can also shrink an index-derived default layer extent when no declared
contents bounds exist. It doesn't change the declared gpkg_contents metadata,
last_change, geometry or feature content.

## Exact model

All admitted 2D linear WKB coordinates are original finite binary64. A
straight segment's axis-aligned extrema are at endpoints; polygon bounds
and collection unions follow the vertex minima/maxima. The existing
GeoPackageBinary header envelope, when present, must already agree with
these extrema. SRS and geometry declaration also must agree. If a header
is stale, HOLD rather than repair it concurrently with the index.

For each nonempty indexed geometry, calculate its exact 2D bounding box.
The SQLite RTree engine stores bounds as binary32 with outward rounding,
so merely converting a double to nearest float can produce a too-small
index box. We insert the exact double bounds into a **separate temporary
actual RTree**, read back canonical real32 values, and require those values
to be finite binary32 and contain all original bounds. No hand-derived
rounding algorithm substitutes for the installed engine. The independent
oracle additionally checks theoretical directed adjacent IEEE32 values.

- Missing index row: insert with its exact double geometry bounds, letting
  native SQLite encode the outward box.
- Extra ID without nonempty geometry (including NULL/empty feature):
  delete that index row.
- Existing box that doesn't contain its true geometry bounds: replace
  that logical row.
- Existing containing box: preserve unless explicit tighten.
- Reopen the repaired database; the complete schema/ordinary logical
  snapshots and every expected indexed row must match. WKB and all feature
  BLOB bytes remain exact. RTree structural check before and after.
- Only SQL against the existing virtual RTree is used. SQLite owns its
  node/parent/rowid shadow tables; untouched-index shadows are additionally
  compared. Physical database page bytes may change. No feature edit,
  other-table mutation or timestamp update. No data erasure claim.

For a closed rectangular **overlap** query, a true intersecting feature
box can only be included by an outer-rounded stored box. Thus containment
prevents false negatives at this coarse index layer. False positives are
possible and expected, especially with a broader existing box or outward
float32 rounding. This does not guarantee exact geometry-filter semantics,
a contained-within query, or every GIS implementation. Actual GDAL native
tests exercise independent known rectangles/points/segments/collections
with real query results; do not generalize them to arbitrary features.

## Supported scope / HOLD

- GeoPackage 1.2/1.3 with the recognized GDAL 3.10 stock six RTree maintenance
  triggers, exact recognized RTree virtual table and shadow-table schema,
  matching registered gpkg_rtree_index extension (write-only). Other
  valid trigger profiles and 1.4 are conservatively held. Mixed indexed
  and unindexed feature layers are permitted; at least one recognized
  index required. Max 32 MiB, 24 feature layers, 20,000 feature rows,
  40,000 total index rows and 250,000 vertices.
- 2D finite linear Point, LineString, Polygon, MultiPoint, MultiLineString,
  MultiPolygon, GeometryCollection, NULL and correctly encoded top-level
  empty nonpoint geometries. Unknown/Z/M/curve/empty Point or empty
  nested geometry HOLD. No reprojection, CRS assumptions, dateline handling,
  topology validity, winding, self-intersection or geodesic bounds claims.
- Existing contents extent must be absent (all NULL) or finite, ordered and
  contain the WKB union; it may be intentionally wider and is never rewritten.
  Positive INTEGER rowid alias feature IDs, bounded simple attributes,
  ordinary SQL tables and core metadata. Known standard constraints on
  empty stock tile tables and consistent optional GDAL feature-count
  insert/delete triggers allowed.
- Unknown extension/trigger, nonempty metadata extension or tile data,
  explicit indexes (other than registered RTree), views, generated/hidden
  columns, unexpected schema, corrupt RTree structure, nonfinite stored
  index rows or impossible finite/outward native float32 values HOLD.
  Do not bypass these guards by deleting triggers or shadow rows.
- Trusted passive snapshot only: no live database, no schema or sidecar
  mutation. In-memory copy with SQLite extension loading and trusted
  schema disabled, exact known trigger/virtual-table grammar, bound
  SQL values and integrity/foreign-key checks. Not a scanner or
  security recovery tool; not proof against malformed database parser bugs.

## Existing software and primary documentation

- [SQLite RTree module](https://sqlite.org/rtree.html) defines outward
  rounding and rtreecheck structural verification, and cautions about
  contained-within queries. [SQLite file format](https://sqlite.org/fileformat.html)
  and [PRAGMA](https://sqlite.org/pragma.html) document storage and checks.
- [OGC GeoPackage 1.3.1](https://www.geopackage.org/spec131/) Annex F.3
  defines RTree extension, virtual table and maintenance triggers;
  [OGC 1.3](https://www.geopackage.org/spec130/) defines GeometryBinary.
- [GDAL GeoPackage driver](https://gdal.org/en/stable/drivers/vector/gpkg.html)
  already supports DisableSpatialIndex/CreateSpatialIndex. Real full
  rebuild also restored the synthetic query. The practical difference
  is a minimal, receipt-backed logical row repair without dropping
  the index or rewriting schema/geometry. No speed-superiority claim.
- [GDAL vector C API](https://gdal.org/en/stable/api/vector_c_api.html)
  documents native filter behavior. [Python sqlite3](https://docs.python.org/3.11/library/sqlite3.html)
  provides serialized in-memory copy support.
- Prior GpkgEnvelopeBerth repairs stale feature header envelopes and
  explicitly holds indexed databases. This project repairs the RTree
  rows only and explicitly holds stale headers. Do not chain them
  mechanically on an indexed file. Limited portfolio search, not novelty
  or universal conformance.

## Reproduce

All geometry points and attributes are invented abstract units, no actual
locations or maps, personal data or external datasets. Native tests require
installed libgdal/OGR, ogrinfo, ogr2ogr, gdal_rasterize, gdal_translate,
Pillow and DejaVu Sans. Native GPKG 1.2 and 1.3 writer cases test actual
future insert/update/FID-update/NULL/delete triggers on disposable copies.

```sh
sh tests/verify_release.sh fresh-replay
```

See VERIFICATION.md（配布ZIP内: docs/VERIFICATION.md）. Other GDAL/SQLite versions,
large-size performance, QGIS/Windows/GUI and market demand are unverified.
MIT; the reused GpkgEnvelopeBerth helpers retain their original MIT notice.
