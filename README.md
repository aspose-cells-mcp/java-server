# Aspose.Cells for Java MCP Server

Deploy the Aspose context engine with the Aspose.Cells for Java extraction plugin registered, then connect an MCP-compatible AI client to documentation and API tools.

This repository supplies a pinned engine/plugin composition, its catalog, and setup, launch, and ingestion helpers. It does not bundle indexed documentation, provision infrastructure, or supply a hosted endpoint.

[Setup](docs/setup.md) · [Source preparation](docs/ingestion.md) · [Connect a client](docs/clients.md)

## Project family

These repositories work together to provide documentation-backed MCP services for Aspose.Cells for Java. The **aspose-core-mcp** organization maintains the shared engine, and **aspose-cells-mcp** maintains the Cells/Java components.

| Repository | Responsibility |
| --- | --- |
| [context-engine](https://github.com/aspose-core-mcp/context-engine) | Shared documentation ingestion, indexing, retrieval, and MCP infrastructure |
| [java-plugin](https://github.com/aspose-cells-mcp/java-plugin) | Aspose.Cells for Java documentation and API extraction and retrieval configuration |
| [java-server](https://github.com/aspose-cells-mcp/java-server) **(this repository)** | Deployment helpers that combine pinned engine and plugin versions |
| [java-client-copilot-agent](https://github.com/aspose-cells-mcp/java-client-copilot-agent) | GitHub Copilot agent for Aspose.Cells for Java |

## Get the server

```sh
git clone https://github.com/aspose-cells-mcp/java-server.git
cd java-server
```

The engine and plugin are pinned to specific commits. Setup initializes only these immediate components. Do not clone recursively: the engine retains historical documentation submodules that this deployment does not need.

## Setup and verification

Requires Git and Python 3.12 or newer. Run from this repository root:

```sh
./scripts/setup.sh
```

Setup initializes only `engine` and `plugins/cells-java`, installs the engine into `.venv`, creates a separate plugin interpreter, and verifies catalog registration, retrieval-profile loading, and fixture extraction. It does not download source corpora or publish content.

The pinned engine must include Java serving: retrieval profiles that accept `com.<product>.` symbols and the `/cells/java/mcp/v1/streamable-http` route (merged into engine `main` with [context-engine#22](https://github.com/aspose-core-mcp/context-engine/pull/22) on 21 December 2026). `verify_registration.py` fails if either is missing.

## Run the server

Configure runtime stores, credentials, and embeddings as described in [setup](docs/setup.md), then:

```sh
./scripts/run-engine.sh -m uvicorn adcs.api.main:app --host 127.0.0.1 --port 8080
```

For queued ingestion, run the worker in another terminal:

```sh
./scripts/run-engine.sh -m celery -A adcs.worker.celery_app:celery_app worker --loglevel=info
```

Always use the wrapper: it selects this deployment's plugin catalog for both product composition and retrieval profiles and runs from `engine/` so relative runtime paths resolve consistently.

## Populate content and connect

Follow [source preparation and ingestion](docs/ingestion.md), validate extraction, and explicitly publish indexed content. Then configure a client with your deployment's endpoint:

```text
https://YOUR_MCP_HOST/cells/java/mcp/v1/streamable-http
```

The example host is a placeholder. See [client setup](docs/clients.md) for the local URL, authentication guidance, and Copilot configuration.

## Scope

Only `aspose.cells.java` is registered; the catalog has no compositions. The Cells/Java route fixes the product and `language="java"`. The plugin's retrieval profile excludes the web grid packages `com.aspose.gridweb` and `com.aspose.gridjs` at retrieval time, as the Cells/.NET deployment excludes its grid and LowCode namespaces. The inherited engine still defines generic, Words, TeX, and Total compatibility routes; this repository does not remove those routes. Restrict externally exposed paths in your ingress if required. Registration alone neither populates indexes nor grants access to documentation sources.

## Files

| Path | Purpose |
| --- | --- |
| `engine/` | Pinned context-engine submodule |
| `plugins/cells-java/` | Pinned Cells/Java plugin submodule |
| `config/product-platform-plugins.json` | Deployment registration catalog |
| `scripts/setup.sh` | Initialize components and verify registration |
| `scripts/run-engine.sh` | Launch engine commands with deployment catalogs |
| `scripts/ingest.sh` | Cells ingestion with explicit workspace and interpreter |
| `scripts/verify_registration.py` | Fixture-based integration check |

Gitlinks pin exact revisions. Updating an upstream branch does not update this deployment automatically. Review component updates and run registration and plugin tests before changing the pins.

## Validation and licenses

GitHub Actions fetches both pinned components without repository credentials and runs the engine route tests, registration checks, and plugin regression suite on Python 3.12.

Engine and plugin license texts and notices are supplied by their respective pinned repositories. Preserve them when distributing those components. This repository is licensed under [MIT](LICENSE), copyright (c) 2001–2026 Aspose Pty Ltd.
