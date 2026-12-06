# Architecture and Data Model

Provider adapters normalize into a canonical model. SQLite is authoritative;
FTS5, previews, and exports are derived and rebuildable. Application services
own import, search, browse, organization, export, deletion, backup, restore,
and retention boundaries.

See the repository's architecture documents and ADRs for the durable contract.
