# Stark Catalog Build Receipt

This catalog was generated from Stark's current US Parts storefront on 2026-12-09 UTC, using its unauthenticated v3
catalog API, including mounting hardware.

Build command:

```sh
RUST_LOG=stark_parts=info,stark_parts_catalog=warn cargo run --locked -p stark-parts-cli -- catalog update
```

Relevant output:

```text
catalog written: catalog/stark-parts.json5
```

Generated catalog hash:

```sh
sha256sum catalog/stark-parts.json5
```

Relevant output:

```text
281fa9664d3e9ee1448ca38fef0efa35b2746951cc5971e79e5276b77c4fa90e  catalog/stark-parts.json5
```
