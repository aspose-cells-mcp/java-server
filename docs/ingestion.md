# Prepare sources and publish content

Run from the deployment repository root after setup. Source URLs, branches, and prefixes are defined by `plugins/cells-java/plugin.json`; keep this manifest authoritative when updating component pins.

With the currently pinned plugin:

```sh
mkdir -p engine/sources
git clone -c core.longpaths=true --filter=blob:none --sparse --branch master https://github.com/aspose-cells-mcp/docs.git engine/sources/documentation
git -C engine/sources/documentation sparse-checkout set english/java
git clone --filter=blob:none --sparse --branch main https://github.com/aspose-cells-mcp/reference.git engine/sources/api-reference
git -C engine/sources/api-reference sparse-checkout set english/java
```

Record both source commits and ensure the source working trees are clean before ingestion. Cells/Java documentation paths reach 220 characters below `english/java`; on Windows keep `core.longpaths=true` and a short checkout directory.

## Prepare external examples

```sh
PYTHONPATH=plugins/cells-java/src plugins/cells-java/.venv/bin/python \
  -m adcs_cells_java.gist_examples \
  --source-root engine/sources/documentation/english/java \
  --cache plugins/cells-java/sources/gist-examples.json
```

This network step prepares pinned Gist examples. The cache belongs beside the plugin, while source repositories belong under the `engine/` ingestion workspace. Retain cache provenance with publication records. Extraction uses the cache offline; do not run concurrent cache preparation against the same file.

## Validate

```sh
./scripts/ingest.sh --source-kind docs
./scripts/ingest.sh --source-kind apiref
```

Validation may write operation metadata but does not publish indexed content. `--stage` writes review staging. Configure runtime stores and embeddings before publication.

## Publish explicitly

After reviewing validation results:

```sh
./scripts/ingest.sh --source-kind docs --publish
./scripts/ingest.sh --source-kind apiref --publish
```

Use `--enqueue` with an active worker for durable queued jobs. Read an operation using:

```sh
./scripts/run-engine.sh -m adcs.plugins.cli --workspace "$PWD/engine" --job-status YOUR_OPERATION_ID
```

Source content, caches, credentials, and generated runtime data must not be committed. Verify actual documentation citations and API symbols through the deployed server after publication.
