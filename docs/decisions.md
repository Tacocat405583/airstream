# Decision Log

A running record of what I've built, what I chose, and why. Newest entries at the top.

**Template**

```
## YYYY-MM-DD - Short title
**Context:** what problem or question came up
**Decision:** what I chose
**Alternatives:** what else I considered
**Why:** the reasoning
**Result / numbers:** what happened, anything measured (fill in later)
```

---

## Progress

- [x] Repo tooling: packaging, CI, README (2026-10-22)
- [x] OpenSky: create an API client on the account page (client_id / client_secret) (2026-12-17)
- [ ] OpenSky: get a token (in progress: `TokenManager` in `opensky_client.py`)
  - [ ] Fix `self.expires_in` -> local `expires_in` in `_refresh` (ruff F841)
  - [ ] Fix `load_env` -> `load_dotenv` in `main.py`
  - [ ] Remove duplicate `TOKEN_URL = TOKEN_URL =`
  - [ ] Add a `timeout` to `requests.post`
  - [ ] Pass client_id / secret into `__init__` instead of module constants (dependency inversion)
  - [ ] Create `.env` from `.env.example`; call the token manager from `main.py`
- [ ] OpenSky: bounding-box query + save raw snapshots
- [ ] OpenSky: study the response (null rates, update frequency, credit cost)
- [ ] Parse state vectors into `FlightState` + tests against a saved snapshot
- [ ] Data quality checks based on what the data actually showed
- [ ] Kafka streaming layer
- [ ] Join flights to NWS weather
- [ ] Live map + pipeline-health dashboard
- [ ] Extension: GOES wildfire smoke segmentation

## Open questions

- How many API credits does polling a SoCal box every N seconds cost per day?
- Which state-vector fields are null often enough to matter?
- Partition key for flight topics: `icao24`? Something else?
- How do I join fast-moving flight data to slower-updating hourly weather?

---

## 2026-12-21 - Version 0.2.0
**Context:** Renamed `TokenManager.refresh` to `_refresh` (an interface change).
**Decision:** Bumped the version from 0.1.0 to 0.2.0 in `pyproject.toml` and `__init__.py`.
**Why:** Under semver, a breaking change while still on 0.x bumps the minor number. 1.0.0 waits
until the pipeline's interface is stable.

## 2026-12-21 - Adapt OpenSky's documented TokenManager example
**Context:** Writing token handling fully from scratch was slowing down getting the first fetch working.
**Decision:** Start from the `TokenManager` example in the OpenSky REST docs and change it as needed.
Still not using the official `opensky-api` package (it isn't on PyPI and is GPL-3.0).
**Alternatives:** Write it entirely from scratch (the 2026-10-22 plan); install `opensky-api`.
**Why:** Gets a working token quickly. Planned improvements to make it my own: monotonic time,
request timeouts, credentials passed in, a shared session, 401 retry.

## 2026-12-21 - Credentials via `.env` and `os.environ`
**Context:** OpenSky gives a `credentials.json`; the code needs the client ID and secret.
**Decision:** Copy the values into `.env`, load it with `python-dotenv`, read them with `os.environ`.
**Alternatives:** Read `credentials.json` directly.
**Why:** Environment variables are how CI and Docker pass secrets, so the code won't need to
change later. Both `.env` and `credentials.json` are gitignored.

## 2026-10-24 - Write all the code myself
**Context:** The initial scaffold had code stubs (client classes, models, quality checks, tests)
with class names, method signatures, and TODOs already chosen.
**Decision:** Removed all code stubs and runtime dependencies. Kept only the tooling (pyproject,
CI, README, this log). I'll design and write every class and module from a blank file.
**Why:** Interviews focus on OOP and design, not just algorithms. I need to be able to explain
why every class and method exists, and that only works if I made those choices myself.

## 2026-10-22 - Run locally now, containerize later
**Context:** Deciding whether to use Docker from day one.
**Decision:** Develop in a local venv for now. Add Docker when the Kafka layer comes in.
**Alternatives:** Docker from the start; local only forever.
**Why:** Keeps the API work simple while I'm learning the data. Docker matters once there are
multiple services (Kafka, producers, consumers) to run together.

## 2026-10-22 - Build the streaming layer myself
**Context:** The initial scaffold included Kafka producer/consumer stubs and a docker-compose file.
**Decision:** Removed them. I'll design and build the streaming layer from scratch.
**Why:** It's the core of the project and the part I most want to be able to explain in depth.

## 2026-10-22 - Start with OpenSky before NWS
**Context:** Two data sources to integrate.
**Decision:** Build the OpenSky client first.
**Why:** It's the more constrained API (OAuth2 tokens that expire after 30 min, credit limits),
so its limits will shape the polling design. NWS has no auth and is easier to add later.

## 2026-10-22 - OAuth2 client credentials for OpenSky
**Context:** OpenSky dropped username/password basic auth.
**Decision:** Use the client credentials flow and write my own token handling instead of the
official Python client.
**Alternatives:** Official `opensky-api` client, which handles token refresh automatically.
**Why:** Handling token fetching, caching, and expiry myself is worth learning and explaining.

## 2026-10-22 - Limit queries to a SoCal bounding box
**Context:** `/states/all` with no box returns the whole world.
**Decision:** Query a Southern California box: lat 32.5 to 35.0, lon -120.5 to -114.0.
**Why:** Fewer API credits, smaller payloads, and it fits the project question about how weather
and wildfire smoke affect air traffic over SoCal.
