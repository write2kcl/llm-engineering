# Google Maps API Key Setup

How to set up a Google Maps API key for `07-api-vs-mcp-maps-agent.ipynb`.

The notebook calls three Google services, and **each one must be enabled separately**:

| Used for | Endpoint | API to enable | Service name |
|---|---|---|---|
| Search places (API version) | `places.googleapis.com/v1/places:searchText` | **Places API (New)** | `places.googleapis.com` |
| Walking time | `routes.googleapis.com/directions/v2:computeRoutes` | **Routes API** | `routes.googleapis.com` |
| Maps MCP server | `mapstools.googleapis.com/mcp` | **Maps Grounding Lite API** | `mapstools.googleapis.com` |

---

## Step 1: Create or pick a Google Cloud project

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project, or select an existing one.
3. Note the **Project ID**. You need it for the `gcloud` commands below.

## Step 2: Link a billing account

Google Maps Platform APIs **require billing to be enabled**, even if you stay within the free tier.

- Go to **Billing** → link a billing account to the project.

## Step 3: Enable the three APIs

In **APIs & Services → Library**, search for and **Enable** each of these:

1. **Places API (New)**: <https://console.cloud.google.com/apis/library/places.googleapis.com>
2. **Routes API**: <https://console.cloud.google.com/apis/library/routes.googleapis.com>
3. **Maps Grounding Lite API**: <https://console.cloud.google.com/apis/library/mapstools.googleapis.com>

Or do it from the terminal:

```bash
gcloud services enable \
  places.googleapis.com \
  routes.googleapis.com \
  mapstools.googleapis.com \
  --project=YOUR_PROJECT_ID
```

> ⚠️ **"Places API (New)" is not the same service as the older "Places API".** Enabling the old one does not help. The notebook needs the **New** one.

## Step 4: Create the API key

1. Go to **APIs & Services → Credentials → Create credentials → API key**.
2. Copy the key.

## Step 5: Restrict the key (recommended)

Open the key under **APIs & Services → Credentials**:

- Under **API restrictions**, choose **Restrict key** and allow **all three** APIs:
  - Places API (New)
  - Routes API
  - Maps Grounding Lite API
- Click **Save**.

> If you restrict the key but leave one of these out, calls to that service fail with **403 Permission denied**.

## Step 6: Add the key to `.env`

In the repo root, add this to `.env`:

```env
GOOGLE_MAPS_API_KEY=your-key-here
```

The notebook loads it with `load_dotenv(override=True)`. Never commit `.env` to git.

## Step 7: Wait, then run the notebook

API and key changes take **1–5 minutes** to take effect. After that, re-run the cells. You don't need to restart the kernel.

---

## Troubleshooting: errors we hit and how we fixed them

### 1. `403 PERMISSION_DENIED` from `places.googleapis.com`

```json
{ "error": { "code": 403, "message": "Permission denied on the service.",
  "details": [{ "reason": "ACCESS_DENIED", "metadata": { "service": "places.googleapis.com" } }] } }
```

**Cause:** Places API (New) is not enabled in the project, or the key's API restrictions don't include it.
**Fix:** Do Step 3 (enable **Places API (New)**) and Step 5 (add it to the key's allowed APIs). Also check that billing is linked (Step 2).

### 2. `403 PERMISSION_DENIED` from `routes.googleapis.com` (walking time tool)

```
{'error': 'Routes API returned 403: { "error": { "code": 403, "message": "Permission denied on the service.",
  "status": "PERMISSION_DENIED", "details": [{ "reason": "ACCESS_DENIED", "metadata": { "service": "routes.googleapis.com" } }] } }'}
```

**Cause:** The `walking_time` tool calls the **Routes API**, which is a separate service from Places. If place search works but walking time fails, the key and billing are fine. Only this service is blocked. Either:

- the **Routes API** is not enabled in the project, or
- the key's **API restrictions** don't include Routes API.

**Fix:**

1. Enable **Routes API** (Step 3): <https://console.cloud.google.com/apis/library/routes.googleapis.com>. Make sure the right project is selected at the top. Or from the command line:

   ```bash
   gcloud services enable routes.googleapis.com
   ```

   > ⚠️ The older **Directions API** is a different service. Enabling it does not fix this.

2. If the key is restricted, go to **APIs & Services → Credentials**, open the key, and under **API restrictions** add **Routes API** next to Places API (New) (Step 5). Save.
3. Wait 1–5 minutes, then re-run the walking-time cell. You don't need to restart the kernel, because the key itself has not changed.

**Tip:** Print the full error response. Its `metadata` shows `"service": "routes.googleapis.com"` and sometimes includes a direct link to the page where you enable the API.

### 3. `400 INVALID_ARGUMENT`: "FieldMask is a required parameter"

```json
{ "error": { "code": 400, "message": "FieldMask is a required parameter. ...", "status": "INVALID_ARGUMENT" } }
```

**Cause:** Places API (New) requires an `X-Goog-FieldMask` header that lists the fields you want back. This error also means the Places 403 in #1 is fixed.
**Fix:** In the notebook this failure is **intentional**: cell 4 leaves the header out to show the error. Run the next cell, **"A2. Tool #1: search places (the working version)"**, which sends the header. To make a request succeed, include it:

```python
headers = {
    "X-Goog-Api-Key": GOOGLE_MAPS_API_KEY,
    "X-Goog-FieldMask": "places.id,places.displayName,places.rating",  # or "*" for quick testing
}
```

### 4. MCP agent says "MCP tool returned an error."

```
MCP tool returned an error.
| I couldn't retrieve results | — | — |
```

**Cause:** The Maps MCP server (`mapstools.googleapis.com/mcp`) needs its own API, **Maps Grounding Lite API**. Without it, *listing* the MCP tools still works, but *calling* a tool such as `search_places` returns:

```json
{"result":{"content":[{"text":"Permission denied on the service."}],"isError":true}}
```

**Fix:** Enable **Maps Grounding Lite API** (Step 3) and add it to the key's allowed APIs (Step 5). Wait 1–5 minutes, then re-run the MCP agent cell.

**Tip: see the real MCP error.** The agent hides the underlying error. To see it, call the tool directly in a notebook cell:

```python
async with MCPServerStreamableHttp(params=maps_mcp_params, client_session_timeout_seconds=30) as s:
    print(await s.call_tool("search_places", {"textQuery": "coffee near Connaught Place"}))
```

---

## Quick checklist

- [ ] Billing account linked to the project
- [ ] Places API (New) enabled
- [ ] Routes API enabled
- [ ] Maps Grounding Lite API enabled
- [ ] API key created, and its restrictions (if any) include all three APIs
- [ ] `GOOGLE_MAPS_API_KEY` set in `.env`
- [ ] Waited 1–5 minutes after making changes
