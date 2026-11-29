# MCP Server Planning Document: Fantasy Football Draft Board

This plan builds on my Module 4 plan, [RESTful API Planning: Fantasy Football Draft Board](https://github.com/zachstew/RESTFUL-API-PLAN/blob/main/restful-api-planning-doc.md). In that plan, my Flask backend gets rankings from the Ball Ranks API and keeps a Draft Board of saved players. An AI model cannot call a REST API by itself, so I will build an **MCP (Model Context Protocol) server** that sits between the AI and my Flask API. It turns my API into tools, resources, and prompts the AI can use, and it talks to the AI client using JSON-RPC.

```
AI client (MCP host)  <-->  MCP server (my project)  <-->  Flask API  <-->  Ball Ranks API
     JSON-RPC             async HTTP with httpx          requests.get()
```

## Step 1: Extending My REST API (Full CRUD)

My Module 4 plan had GET, POST, PATCH, and DELETE. I am adding `PUT` and a "get one" route so all four required methods are clear.

| CRUD | Verb | Route | Response |
| ---- | ---- | ----- | -------- |
| Read (list) | GET | `/api/rankings` | `200` rankings from Ball Ranks |
| Read (list) | GET | `/api/board` | `200` array of saved entries |
| Read (one) | GET | `/api/board/<id>` (new) | `200` one entry, or `404` |
| Create | POST | `/api/board` | `201` saved entry, or `400` |
| Update | PUT | `/api/board/<id>` (new) | `200` updated entry, or `404` |
| Delete | DELETE | `/api/board/<id>` | `204` No Content |

A board entry has `playerName`, `position` (QB, RB, WR, TE), `status` (target, avoid, drafted), and `note` (up to 200 characters). Bad data returns `400` with an error message, like in my form plan.

## a. Underlying API Selection

**API chosen:** the Ball Ranks API (`https://ballranks.com/api/v1`), from the public-apis list. It is the same API I picked in Module 4.

**Purpose:** It gives fantasy football rankings and projected points for players. My MCP server uses it to answer draft questions.

**Why it works well for an AI model:**
- An AI does not know this season's rankings. Ball Ranks gives it current facts, so it does not have to guess.
- The field names are clear (`rank`, `positionRank`, `projectedPoints`), so the AI can understand the results without extra explanation.
- The options are short lists (like `ppr`, `half_ppr`, `standard`), so tool inputs are easy to limit to valid choices.
- Results come in pages (`limit` up to 100), so they are small enough for the AI to handle.
- It is read-only, so the AI cannot break the source data.

**Resource identification:** Each resource has its own URI. Ball Ranks uses `/rankings/season` for the list and `/players/{player}/rankings` for one player. My API uses `/api/board/{id}` for one saved entry. I will use these same names in my MCP resource URIs.

**Statelessness:** Every request carries everything the server needs (URL, parameters, headers, and JSON body). Neither Ball Ranks nor my Flask API remembers anything about me between requests. My MCP server follows the same rule: each tool call includes all of its own inputs. The saved board is stored in Flask, not in the MCP server.

## b. MCP Capability Mapping

### How MCP and JSON-RPC are used

- **JSON-RPC:** Every message between the MCP client and my server is JSON-RPC 2.0. A request has `jsonrpc`, `id`, `method`, and `params`. The reply has the same `id` and either a `result` or an `error`. Methods I will use include `initialize`, `tools/list`, `tools/call`, `resources/read`, and `prompts/get`.
- **Transport:** I will use **streamable-http**, which is one endpoint (`/mcp`) that accepts JSON-RPC `POST` requests. It fits a stateless design. For testing on my own computer I will also use **stdio**, where the client starts my server and they exchange messages directly. I will not use the older HTTP+SSE transport.
- **Discovery:** When the client connects, it asks my server what it offers (`tools/list`, `resources/list`, `prompts/list`). The server replies with names, descriptions, and input schemas, so the AI knows what it can call.
- **Resource URIs:** My URIs follow the pattern `scheme://collection/{id}`, such as `draftboard://entries/3` or `rankings://players/jamarr-chase`. This lets the AI ask for one piece of data instead of the whole list. Example request:
  ```json
  {"jsonrpc": "2.0", "id": 3, "method": "resources/read",
   "params": {"uri": "rankings://players/jamarr-chase"}}
  ```

### Tools (`@mcp.tool()`)

| Tool | Input | Returns | REST call |
| ---- | ----- | ------- | --------- |
| `get_season_rankings` | `scoring_format` (ppr, half_ppr, standard), `limit` (1–100) | List of players with rank and projected points | GET `/api/rankings` |
| `list_board_entries` | optional `status`, optional `position` | List of saved entries | GET `/api/board` |
| `add_to_board` | `player_name`, `position`, `status`, `note` | The new entry | POST `/api/board` |
| `update_board_entry` | `entry_id`, `status`, `note` | The updated entry | PUT `/api/board/{id}` |
| `remove_from_board` | `entry_id`, `confirm` (must be true) | A confirmation message | DELETE `/api/board/{id}` |

### Resources (`@mcp.resource()`)

Resources are read-only, and each one is a GET request.

| URI | Maps to |
| --- | ------- |
| `draftboard://entries` | GET `/api/board` |
| `draftboard://entries/{id}` | GET `/api/board/{id}` |
| `rankings://players/{slug}` | GET `/api/rankings/{slug}` |

### Prompts (`@mcp.prompt()`)

- **`draft-day-checkin`:** Tells the AI to look at my board, get the rankings, say which positions I still need, and ask me before adding anyone.
- **`compare-players`:** Takes two player names and tells the AI to look up both and compare their rank and projected points.

These prompts give the AI the right context and input format *before* it uses a tool.

## c. Interaction Data Flow (Textual)

1. **User to host:** I ask, "Who are the best WRs right now?"
2. **Model to MCP client:** The AI decides to use `get_season_rankings`.
3. **Setup (once per connection):** The client sends `initialize` and then `tools/list`.
4. **Client to server:** The client sends a `tools/call` request with the tool name and arguments, such as `{"scoring_format": "ppr", "limit": 10}`.
5. **Validation:** My server checks the arguments against the tool's schema first.
6. **Server to Flask:** The tool makes an async GET request with `httpx`. Flask calls Ball Ranks if it needs to.
7. **Response:** The server checks the data, puts it in the MCP response format, and sends back a JSON-RPC `result`. The AI then writes its answer.

**Async calls:** Every tool is an `async def` function that uses `httpx.AsyncClient` with a 10-second timeout. If a tool needs two requests, I can run them together with `asyncio.gather`.

**Statelessness:** The server keeps no memory of earlier calls. If the AI needs an entry again, it sends the `entry_id` again. Every tool call works on its own using only the values it was given.

**Validation order:** (1) the JSON-RPC message is valid, (2) the arguments match the schema, (3) extra checks pass (for example, `confirm` must be true to delete), (4) only then the REST call is made, (5) the response is checked, and (6) the result is returned.

**Decorator example:**

```python
from typing import Annotated, Literal
from pydantic import Field
from mcp.server.fastmcp import FastMCP
from mcp.server.fastmcp.exceptions import ToolError
import httpx, os

mcp = FastMCP("draft-board-mcp")
client = httpx.AsyncClient(base_url=os.environ["DRAFT_API_BASE_URL"], timeout=10.0)

@mcp.tool(description="Get top fantasy football season rankings with projected points.")
async def get_season_rankings(
    scoring_format: Literal["standard", "half_ppr", "ppr"] = "ppr",
    limit: Annotated[int, Field(ge=1, le=100)] = 25,
) -> dict:
    try:
        r = await client.get("/api/rankings",
                             params={"scoring_format": scoring_format, "limit": limit})
        r.raise_for_status()
        return r.json()
    except httpx.HTTPStatusError as e:
        raise ToolError(error_message_for(e.response.status_code))
    except httpx.TimeoutException:
        raise ToolError("The service took too long to respond. Try again shortly.")

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

The `description` tells the AI when to use the tool. The schema comes from the type hints and `Field` limits. The `await` lets the server keep working while it waits for the HTTP call.

## d. Prompt Context & Parameter Extraction

**Form handling for an AI:** In my web app, a form collects the player name, position, status, and note. In MCP, the `@prompt` templates do this job. They tell the AI which values to collect, what format each should be in (positions as QB/RB/WR/TE, status as target/avoid/drafted, notes under 200 characters), and to ask me **one short question** if something is missing instead of guessing.

**Validation in tools:** The tool inputs use the same rules as my form. If the AI sends bad data, the tool returns an error message that explains how to fix it, so the AI can try again. Example:

> `Invalid input: position must be one of QB, RB, WR, TE. Ask the user which position they mean and try again.`

**Resource safety (keeping jobs separate):**

- **Prompts only ask for information.** They never make HTTP requests or change data.
- **Resources only read.** They use GET only.
- **Tools do the work.** Reading tools use GET. Only `add_to_board`, `update_board_entry`, and `remove_from_board` use POST, PUT, or DELETE.
- Deleting needs `confirm=true`, and the prompts tell the AI to ask me first. I will also turn the write tools off with a setting (`ENABLE_WRITE_TOOLS`) unless I need them.

## Dynamic Context & Error Handling

**Mapping JSON to MCP responses:** I will check the JSON from my REST API, keep only the fields the AI needs, and return it in the MCP `content` format. Long lists are capped at 100 items with a note about how to get more.

**Error handling:** If something goes wrong downstream, my server catches it and sends a short, readable message with `isError: true`. The AI never sees stack traces, internal URLs, or keys.

| REST result | Message sent to the AI |
| ----------- | ---------------------- |
| 400 | `The service rejected the request: <message>. Check the inputs and try again.` |
| 404 | `No matching player or entry was found. Use get_season_rankings or list_board_entries to find a valid one.` |
| 409 | `That player is already on the board. Use update_board_entry instead.` |
| 429 | `The request limit was reached. Wait a bit, or tell the user the data is temporarily unavailable.` |
| 500 | `The service had an internal error. This was not caused by your input. Try once more, then tell the user it is unavailable.` |
| Timeout | `The service took too long to respond. Try again shortly.` |

## e. Technology Stack

- **Language:** Python 3
- **MCP library:** MCP Python SDK with FastMCP (`mcp[cli]`)
- **Server framework:** FastMCP's built-in streamable-http server (runs with Uvicorn), plus stdio for local testing
- **REST calls:** `httpx` (async)
- **Validation:** Pydantic
- **Backend from Module 4:** Flask and `requests`
- **Testing:** pytest, respx (to fake API responses), MCP Inspector, Postman

## f. Implementation Steps

1. **Project setup:** Create the project folder and a virtual environment. Install `mcp[cli]`, `httpx`, `pydantic`, `pytest`, and `respx`. Set `DRAFT_API_BASE_URL` as an environment variable. Add the new Flask routes (GET one and PUT) from Step 1.
2. **Tools:** Build the read tools first (`get_season_rankings`, `list_board_entries`), then the write tools (`add_to_board`, `update_board_entry`, `remove_from_board`). Add the error message helper and write tests as I go.
3. **Resources:** Add `draftboard://entries`, `draftboard://entries/{id}`, and `rankings://players/{slug}`. Cache the rankings for a short time because Ball Ranks limits anonymous use to 50 requests per day. Do not cache the board.
4. **Prompts:** Write `draft-day-checkin` and `compare-players`.
5. **Integration testing:**
   - Use the MCP Inspector to check that the tool, resource, and prompt lists show the right schemas.
   - Write tests that call each tool, including bad input and fake 404, 409, 429, and 500 responses.
   - Test both stdio and streamable-http.
   - Try it with a real AI client and a question like "Who are the best WRs, and what do I still need?"
6. **Final review and deployment:** Write the README listing every tool, resource, and prompt with its inputs and errors. Check that no keys appear in logs. Package it with Docker and deploy it behind HTTPS. Because the server is stateless, I can run more than one copy if needed.

## Repository

- **Public repository URL:** https://github.com/zachstew/mcp-server-planning
- **File:** `mcp-server-planning.md`