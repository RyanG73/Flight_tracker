# Test Coverage Analysis — Flight Tracker

## Current State

The repository is in its initial state with no source code or tests. This document establishes the test coverage strategy to be followed as the project is built out.

**Current coverage: 0%** — no test suite exists.

---

## Proposed Test Coverage Areas

### 1. Flight Data Models

**What to test:**
- Creation of `Flight`, `Airport`, `Aircraft`, and `Route` objects with valid data
- Field validation (e.g., IATA/ICAO code format, altitude ranges, timestamp types)
- Equality and comparison logic between model instances
- Serialization / deserialization (to/from dict, JSON)

**Test type:** Unit

**Key scenarios:**
- Valid flight with all fields populated
- Flight with optional fields missing/None
- Invalid ICAO code raises `ValueError`
- Two flights with same identifier are considered equal

**Edge cases:**
- Midnight-crossing flight durations (e.g., departs 23:50, arrives 00:20)
- Flights with unknown aircraft type
- Codeshare flights sharing the same physical aircraft

---

### 2. External API / Data Ingestion Layer

**What to test:**
- Successful data fetch returns expected parsed result
- HTTP error codes (400, 401, 403, 429, 500, 503) are handled and raise appropriate exceptions
- Rate limiting: retry logic with backoff on 429 responses
- Network timeout triggers retry or raises `TimeoutError`
- API response schema changes (missing keys) are handled gracefully

**Test type:** Unit (with mocked HTTP using `responses` or `httpretty`), Integration (against a sandbox/dev API endpoint)

**Key scenarios:**
- `get_flight("AA100")` returns a populated `Flight` object
- API returns 401 → raises `AuthenticationError`
- API returns 429 → retries up to N times then raises `RateLimitError`
- Malformed JSON response → raises `ParseError`

**Edge cases:**
- API returns empty list for a valid but currently-not-operating flight
- Pagination: API splits large result sets across multiple pages
- Stale/cached data returned by provider

---

### 3. Data Parsing & Transformation

**What to test:**
- Raw API JSON/dict → domain model conversion produces correct field mapping
- Unit conversion: knots → km/h, feet → meters, UTC → local time
- Handling of nullable/optional API fields
- Transformation of airline codes to airline names using lookup tables

**Test type:** Unit

**Key scenarios:**
- Nominal API response maps correctly to `Flight` dataclass
- Missing `altitude` field defaults to `None`, not 0
- Unix timestamp converts correctly to `datetime` with timezone
- Unknown airline ICAO code does not raise error, returns raw code

**Edge cases:**
- Altitude reported as negative (ground level below sea level)
- Speed of 0 (parked on tarmac)
- Latitude/longitude values at polar extremes

---

### 4. Search & Filtering Logic

**What to test:**
- Filter by origin airport returns only matching flights
- Filter by destination airport returns only matching flights
- Filter by airline works case-insensitively
- Filter by flight status (`en-route`, `landed`, `scheduled`, `cancelled`)
- Filter by time range: departure or arrival within a window
- Combined filters (AND logic) narrow results correctly
- No-match scenario returns empty list, not an error

**Test type:** Unit

**Key scenarios:**
- `search(origin="JFK")` returns only JFK-departing flights
- `search(status="cancelled")` excludes active flights
- `search(depart_after=t1, depart_before=t2)` returns flights within window
- `search(origin="JFK", airline="AA")` intersects both filters

**Edge cases:**
- Search with no filters returns all flights
- Filters with no matching results return `[]`
- Time range where `start > end` raises `ValueError`
- Case sensitivity: `"jfk"` matches `"JFK"`

---

### 5. Real-Time Update Handling

**What to test:**
- Polling loop fetches data at the configured interval
- Stale data detection: same flight position triggers no-change callback
- Updated position triggers update callback with delta
- Polling stops cleanly on shutdown signal
- WebSocket/streaming reconnect logic on disconnect

**Test type:** Unit (with mocked time and async helpers), Integration

**Key scenarios:**
- After N seconds, new position data is fetched and processed
- Duplicate position update does not fire the `on_update` callback
- Connection drop triggers reconnect within timeout window
- `stop()` called mid-poll completes the current fetch then halts

**Edge cases:**
- Flight disappears from feed mid-track (landed / out of range)
- Two rapid updates for the same flight within one poll cycle
- Clock drift between client and API server

---

### 6. Storage & Persistence

**What to test:**
- `save_flight()` persists a `Flight` record to the database
- `get_flight_by_id()` retrieves the correct record
- `delete_flight()` removes the record and subsequent lookup returns `None`
- Duplicate inserts are handled (upsert vs. error)
- Query returns correct subset when filtering stored flights
- Cache hit avoids database call; cache miss triggers database call

**Test type:** Unit (in-memory SQLite or mocked), Integration (against real DB)

**Key scenarios:**
- Round-trip: save then retrieve returns identical object
- Update an existing flight record changes only the modified fields
- Cache expires after TTL and triggers a fresh fetch

**Edge cases:**
- Database connection failure raises `StorageError`
- Concurrent writes to the same flight record
- Very large result set pagination

---

### 7. CLI / Output Formatting

**What to test:**
- Valid command-line arguments are parsed correctly
- Invalid arguments produce helpful error messages and non-zero exit code
- Flight list output is formatted correctly (columns aligned, no truncation)
- `--json` flag outputs valid, parseable JSON
- `--verbose` flag includes additional fields

**Test type:** Unit (with `argparse` introspection), Integration (subprocess invocation)

**Key scenarios:**
- `flight-tracker track AA100` fetches and displays flight AA100
- `flight-tracker search --origin JFK` lists JFK departures
- Unknown flight number prints "Flight not found" and exits 1
- `--json` output parses without errors

**Edge cases:**
- Very long flight number or airline name does not break table formatting
- Terminal width < minimum required gracefully wraps or truncates

---

### 8. Configuration Management

**What to test:**
- Config loaded from environment variables is applied correctly
- Missing required env vars (e.g., `API_KEY`) raises `ConfigError` at startup
- Config file values are overridden by environment variables
- Sensitive values (API keys) are not logged

**Test type:** Unit

**Key scenarios:**
- `API_KEY=abc123` in environment → client uses `abc123`
- Missing `API_KEY` → startup fails with clear message
- `LOG_LEVEL=DEBUG` enables debug output
- Default values are applied when optional vars are absent

**Edge cases:**
- Config file with invalid syntax raises parse error with file/line info
- Empty string env var treated as "not set"

---

## Tooling Recommendations

| Tool | Purpose |
|---|---|
| `pytest` | Primary test runner |
| `pytest-cov` / `coverage.py` | Coverage measurement and reporting |
| `responses` | Mock HTTP requests to external APIs |
| `pytest-asyncio` | Testing async polling/streaming code |
| `freezegun` | Control time in tests (polling intervals, TTLs) |
| `factory_boy` | Generate `Flight`/`Airport` test fixtures |
| `sqlite3` (in-memory) | Fast DB tests without external dependencies |

### Suggested Coverage Targets

| Layer | Target |
|---|---|
| Data models | 95%+ |
| Parsing / transformation | 95%+ |
| Search / filtering | 90%+ |
| API client | 85%+ |
| Storage | 85%+ |
| CLI | 80%+ |
| Real-time updates | 75%+ |

---

## Priority Order for Implementation

1. **Data models** — everything depends on these; test first
2. **Parsing layer** — high bug risk with external data shapes
3. **Search & filtering** — core user-facing logic
4. **API client** — mock-heavy but critical for reliability
5. **Storage** — needed once data persistence is added
6. **CLI** — surface area grows with features
7. **Real-time updates** — complex async logic, test as implemented
8. **Configuration** — validate early to prevent runtime surprises
