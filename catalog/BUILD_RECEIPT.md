# Stark Catalog Build Receipt

This catalog was generated from Stark's current US Parts storefront on 2026-12-20 UTC, using its unauthenticated v3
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
4286e1a7c668315bc772202ef298ab5e43870ac54a07d8262f5171cb5ea67332  catalog/stark-parts.json5
```
