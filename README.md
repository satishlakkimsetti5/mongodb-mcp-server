# MongoDB MCP Server + Streamlit Client

> Built by [Satish Lakkimsetti](https://github.com/satish-lakkimsetti) — *"Started from curiosity. Heading toward mastery."*

A fully containerized system consisting of:

1. **MCP Server** — a standalone, reusable MongoDB MCP server that exposes MongoDB operations as [Model Context Protocol](https://modelcontextprotocol.io/) tools over HTTP/SSE and stdio.
2. **Streamlit App** — an AI-powered chat client that connects to the MCP server and lets you query MongoDB in natural language.

```
┌─────────────────────────────────────────────────────────────┐
│                      docker-compose                         │
│                                                             │
│  ┌──────────────────┐         ┌──────────────────────────┐  │
│  │   mcp-server     │◄────────│    streamlit-app         │  │
│  │  :8000           │  HTTP   │    :8501                 │  │
│  │                  │  /rpc   │                          │  │
│  │  JSON-RPC over   │         │  AI (OpenAI / Anthropic) │  │
│  │  HTTP + SSE      │         │  ← tool-calling →        │  │
│  └───────┬──────────┘         └──────────────────────────┘  │
│          │                                                  │
└──────────┼──────────────────────────────────────────────────┘
           │ PyMongo
           ▼
   External MongoDB
   (not in compose)
```

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose v2
- An AI API key: OpenAI, or any OpenAI-compatible provider, or Anthropic
- A running MongoDB instance (see "Testing with a local MongoDB" below)

---

## Quick start

```bash
git clone https://github.com/satish-lakkimsetti/mongodb-mcp-server.git
cd mongodb-mcp-server

# Build and start both services
docker compose up --build
```

- **Streamlit UI:** http://127.0.0.1:8501
- **MCP Server API:** internal to the Compose network; port 8000 is not published.

---

## Using the Streamlit app

1. **Open** http://127.0.0.1:8501 in your browser.
2. **Connect to MongoDB** — enter your MongoDB URI in the sidebar and click **Connect**. The app calls the MCP server's `connect` tool but does not save the URI to disk. Enter it again in a new browser session.
3. **Configure AI** — choose OpenAI-compatible or Anthropic, enter the base URL (for OpenAI-compatible), model name, and API key. Streamlit keeps the key in memory for the current browser session and does not save it in the app's settings file. Enter it again in a new session.
4. **Chat** — type any question about your data, e.g.:
   - *"List all databases and their collections."*
   - *"How many documents are in the orders collection?"*
   - *"Find the top 5 customers by total order value."*
5. **Operation log** — the sidebar records tool names and timestamps, not arguments or results.

---

## Testing with a local MongoDB container

After starting Compose, put a disposable MongoDB on its Docker network without publishing a database port. These example passwords are for synthetic demo data only.

```bash
docker run -d \
  --name test-mongo \
  --network mongodb-mcp-server_mcp-net \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=secret \
  mongo:7
```

**Load some sample data:**

```bash
docker exec -it test-mongo mongosh \
  -u admin -p secret --authenticationDatabase admin \
  --eval '
    db = db.getSiblingDB("shop");
    db.products.insertMany([
      {name: "Widget", price: 9.99, stock: 100},
      {name: "Gadget", price: 49.99, stock: 25},
      {name: "Doohickey", price: 4.99, stock: 500}
    ]);
    db.orders.insertMany([
      {product: "Widget", qty: 3, total: 29.97, customer: "alice"},
      {product: "Gadget", qty: 1, total: 49.99, customer: "bob"},
      {product: "Widget", qty: 10, total: 99.90, customer: "alice"}
    ]);
    db.createUser({
      user: "shop-reader",
      pwd: "demo-read-only",
      roles: [{role: "read", db: "shop"}]
    });
    print("Done.");
  '
```

---

## Manual walkthrough (validation)

### Read operations

1. In Streamlit, connect with `mongodb://shop-reader:demo-read-only@test-mongo:27017/shop?authSource=shop`. The demo admin account is only for seeding data.
2. Chat: *"What databases and collections exist?"*  
   → AI calls `list_databases`, then `list_collections` for each DB.
3. Chat: *"Show me the schema of the shop.products collection."*  
   → AI calls `inspect_schema` and returns field names + types.
4. Chat: *"Find all orders by customer alice."*  
   → AI calls `find` with `{customer: "alice"}` and renders a table.
5. Chat: *"Count orders and total revenue by customer."*  
   → AI calls `aggregate` with a `$group` pipeline.

### Read-only behavior

Write and administration tools are not advertised or executable. Aggregation is limited to supported read stages, including in nested pipelines.

---

## External MCP clients (Claude Desktop, etc.)

The MCP server is a standalone service that any MCP client can use.

The default Compose stack does not expose a host MCP endpoint. Use local stdio for external clients. The included HTTP/SSE transport is not authenticated; do not expose it to a shared network.

### Via stdio (Claude Desktop)

Run the server in stdio mode (no Docker needed for the server itself):

```bash
pip install pymongo uvicorn starlette
MCP_TRANSPORT=stdio python mcp-server/server.py
```

**Claude Desktop config** (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "mongodb": {
      "command": "python",
      "args": ["/absolute/path/to/mongodb-mcp-server/mcp-server/server.py"],
      "env": { "MCP_TRANSPORT": "stdio" }
    }
  }
}
```

After Claude Desktop connects, use the `connect` tool in any conversation:

> *"Connect to MongoDB at mongodb://shop-reader:demo-read-only@localhost:27017/shop?authSource=shop"*

This example assumes MongoDB is reachable from the host; the private Compose demo does not publish a MongoDB port. Use synthetic credentials in examples and do not paste real secrets into a model conversation.

---

## Safety model

The same read-only policy applies to HTTP/RPC, SSE, and stdio. Connect and disconnect manage the in-memory client; supported queries do not modify the database. Use a database-scoped MongoDB read role as a second layer. This local setup is not intended for shared or production access.

---

## Stopping and cleaning up

### MCP server stack

```bash
# Stop and keep non-credential preferences and operation metadata
docker compose down

# Stop and delete the current Streamlit preferences volume
docker compose down -v

# Also remove the built images
docker rmi mongodb-mcp-server:latest mongodb-mcp-streamlit:latest
```

---

### Upgrading from the old Streamlit settings volume

Rebuild and recreate the Streamlit service with `docker compose up -d --build streamlit-app`. The new setup mounts a fresh preferences volume outside the app directory. Re-enter your settings and credentials; it does not import the old settings or operation log.

The old `mongodb-mcp-server_streamlit-settings` volume is no longer mounted, but upgrading does not delete it. It may still contain credentials and query data. Review your backup and retention needs before removing it, and assess whether any saved credentials need rotation if the old volume or a backup was accessible to others.

### Test MongoDB container

```bash
# Stop (data is preserved in named volumes)
docker stop test-mongo

# Stop and remove the container (volumes kept — restart later and data is still there)
docker rm -f test-mongo

# Remove the container AND its data volumes (full reset)
docker rm -f test-mongo
docker volume rm mongo-data mongo-config
```

> **Why do I see 3 volumes when I run test-mongo?**
>
> The `mongo:7` image declares two internal mount points (`/data/db` and `/data/configdb`) via Docker's `VOLUME` instruction. When you run MongoDB **without** explicit `-v` flags, Docker silently creates one anonymous (hash-named) volume per mount point. Always use named volumes to keep things tidy:
>
> ```bash
> docker run -d --name test-mongo \
>   --network mongodb-mcp-server_mcp-net \
>   -e MONGO_INITDB_ROOT_USERNAME=admin \
>   -e MONGO_INITDB_ROOT_PASSWORD=secret \
>   -v mongo-data:/data/db \
>   -v mongo-config:/data/configdb \
>   mongo:7
> ```
>
> | Volume | Contains |
> |---|---|
> | `mongodb-mcp-server_streamlit-preferences` | Provider, base URL, model, and operation metadata |
> | `mongo-data` | MongoDB data files |
> | `mongo-config` | Replica set config (empty for standalone) |

---

## Environment variables

| Variable | Service | Default | Description |
|---|---|---|---|
| `MCP_TRANSPORT` | mcp-server | `http` | Set to `stdio` for stdio mode |
| `MCP_HOST` | mcp-server | `127.0.0.1` | Standalone HTTP bind address; Compose listens on the container network |
| `MCP_PORT` | mcp-server | `8000` | HTTP port |
| `MCP_SERVER_URL` | streamlit-app | `http://mcp-server:8000` | MCP server URL (inside Docker network) |

---

## Project layout

```
mongodb-mcp-server/
├── docker-compose.yml
├── README.md
├── mcp-server/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── server.py          # MCP server (HTTP JSON-RPC + SSE + stdio)
└── streamlit-app/
    ├── Dockerfile
    ├── requirements.txt
    └── app.py             # Streamlit AI chat client
```

---

## Author

**Satish Lakkimsetti** — *"Started from curiosity. Heading toward mastery."*

- GitHub: [satish-lakkimsetti](https://github.com/satish-lakkimsetti)
- Other projects: [local-rag-stack](https://github.com/satish-lakkimsetti/local-rag-stack) · [RefFLEXITY-CLI](https://github.com/satish-lakkimsetti/RefFLEXITY-CLI) · [NexyTab-Firefox](https://github.com/satish-lakkimsetti/NexyTab-Firefox)
