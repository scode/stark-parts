# Stark Catalog Build Receipt

This catalog was generated from Stark's current US Parts storefront on 2026-12-26 UTC, using its unauthenticated v3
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
c91c65752466c3970e0ba3d42f017251fd7656c76007e638ef8a9384f89aac14  catalog/stark-parts.json5
```
