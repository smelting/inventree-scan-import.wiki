# Development

## Setup

You need `git`, [`uv`](https://docs.astral.sh/uv/) and network access. For the frontend, Node.js and npm.

```bash
git clone https://github.com/smelting/inventree-bingoblin.git
cd inventree-bingoblin
scripts/create_inventree_test_environment.sh
```

This clones InvenTree 1.7.4 into `.dev/`, creates a uv virtual environment (Python 3.14), and installs InvenTree's requirements, its dev requirements, Playwright with Chromium, and this plugin in editable mode. Override the versions with `INVENTREE_TARGET_VERSION` or `PYTHON_VERSION`.

## Backend tests

```bash
scripts/run_tests.sh                                                        # full suite, InvenTree's test runner, sqlite
scripts/run_tests.sh bingoblin.tests.test_plugin_integration   # one module
```

Unit tests that need no InvenTree database (decoding, the DigiKey client and lookup, matching):

```bash
.dev/venv/bin/python -m unittest bingoblin.tests.test_barcode_decoding \
    bingoblin.tests.test_digikey_api_client bingoblin.tests.test_digikey_api_identity_check \
    bingoblin.tests.test_digikey_label_lookup bingoblin.tests.test_inventree_matching \
    bingoblin.tests.test_identify_label
```

No test reaches DigiKey. They answer from recorded responses in `bingoblin/tests/digikey_api_responses/` through a scripted transport. Those responses were scrubbed of account, pricing-agreement and trace data before they were committed.

## Frontend

```bash
cd frontend
npm install
npm test          # unit tests (node --test)
npm run build     # tsc -b && vite build --emptyOutDir, writes into bingoblin/static
npm run dev       # vite dev server using vite.dev.config.ts
```

React and Mantine come from the InvenTree frontend at runtime and are externals in the bundle. **Commit the rebuilt `static/` directory**: installs rely on it, because they do not run Node.

## Dev server with a fake DigiKey

```bash
scripts/start_inventree_dev_server.sh
```

This prepares, idempotently, and runs a throwaway InvenTree at `http://127.0.0.1:8765` with the plugin active. Sign in as `admin` with password `bingoblin-e2e-throwaway`. Preparation runs migrations, creates the admin user, enables URL and interface plugin integration, activates the plugin, collects static files, and downloads InvenTree's prebuilt web frontend once (`invoke frontend-download --tag 1.7.4`). Data lives in `.dev/e2e-data` (sqlite).

Every DigiKey API call from this server is answered from the recorded test responses (`e2e/fake_digikey_api.py`, installed by `scripts/run_inventree_server_with_fake_digikey.py`). So you can scan the test labels end to end without DigiKey credentials.

To use the live DigiKey API instead:

```bash
BINGOBLIN_DEV_SERVER_DIGIKEY=live scripts/start_inventree_dev_server.sh
```

Then enter real credentials in its plugin settings. The identify browser tests refuse to run against such a server.

Options:

| Variable | Effect |
|---|---|
| `BROWSER_TEST_SERVER_PORT` | Port (default 8765) |
| `BINGOBLIN_BUNDLE_GIT_REF=<ref>` | Serve the frontend bundle as committed at a git ref, instead of the working tree |

## Browser tests

Playwright tests in `e2e/` type scans into the real BinGoblin page of the throwaway InvenTree and check what the page sends and shows. Keystrokes go through the Chrome DevTools Protocol (`Input.dispatchKeyEvent`), so they are trusted events at scanner speed (about one key per millisecond), and Chrome inserts the text natively. They live outside the plugin package, so `scripts/run_tests.sh` does not run them.

```bash
scripts/run_browser_tests.sh                                  # start InvenTree if needed, run e2e/ headless, stop it
scripts/run_browser_tests.sh -k recorded -x                   # extra arguments go to pytest (--headed, -k, -x, ...)
BINGOBLIN_BUNDLE_GIT_REF=<ref> scripts/run_browser_tests.sh # test the bundle as committed at a git ref
BROWSER_TEST_CPU_THROTTLING_RATE=6 scripts/run_browser_tests.sh   # slow the page's CPU like a weak PC
```

`run_browser_tests.sh` reuses a server already listening on `BROWSER_TEST_SERVER_PORT`. Restart that server after rebuilding the frontend. The identify tests set throwaway DigiKey credentials only after checking that the running server is the fake-DigiKey launcher, and clear them afterwards.

If Chromium lacks system libraries and you have no root, `scripts/provide_chromium_system_libraries.sh` unpacks them into `.dev/` (Debian/Ubuntu). With root, `sudo .dev/venv/bin/playwright install-deps chromium` is the cleaner fix.

### Where the test scans come from

- `e2e/recordings/*.json`: real scanner sessions captured in Chrome on Windows. Each holds the keystrokes with their timing, the barcode they type, and every browser event logged. `e2e/test_keystroke_replay_fidelity.py` checks that the replay fires exactly those events.
- `keystrokes_typing_barcode()` in `e2e/keystroke_scripts.py`: any barcode string, for example from `bingoblin/tests/barcode_payloads.py`, with a separator mode (Alt code delivered only as keypress, Alt-code glyph inserted, control character inserted, Ctrl chord) and an inter-key delay.

`e2e/test_scanner_setup_tab.py` screenshots every setup barcode at device scale 1, 1.25 and 2 and decodes it with zxing-cpp, which must return its exact content.

### Adding a recording

Log a scan in Chrome on Windows with a page that writes `+Xms keydown key=... code=... mods=...` lines (keydown, keypress, beforeinput, input, keyup). Then convert it. **Replace real order and invoice numbers with dummies of the same length:**

```bash
.dev/venv/bin/python e2e/convert_windows_key_event_log.py scan-log.txt e2e/recordings/<name>.json \
    --description "What was scanned, the scanner and its settings" \
    --replace-digits 1K<sales-order>=1K10000001 --replace-digits 10K<invoice>=10K200000002
```

### Adding a misbehaving scan

Add it to `bingoblin/tests/barcode_payloads.py`, byte for byte, with a test. Anonymise order and invoice numbers.

## Wiki screenshots

The screenshots in this wiki are taken by a script, not by hand:

```bash
./scripts/take_wiki_screenshots.sh ../inventree-bingoblin.wiki/images
```

It uses the browser-test environment, a throwaway InvenTree on port 8791 and the fake DigiKey, so nothing reaches DigiKey. It receives, stock-checks and part-checks a hand-written 1500 pF capacitor (`e2e/wiki_screenshot_digikey_responses/`) with dummy order numbers, and writes small 256-colour PNGs at a 1280×900 viewport. The scenes are in `e2e/wiki_screenshots.py`; it is not a `test_*.py` file, so CI never runs it. Look at every image before committing it to the wiki.

## Live DigiKey smoke check

`scripts/digikey_api_smoke.py` is an opt-in live check. It reads `DIGIKEY_CLIENT_ID` and `DIGIKEY_CLIENT_SECRET` from a `.env` file in the repository root (ignored by git; never commit it). It prints only HTTP status, rate-limit headers and identity fields, never a credential or token.

```bash
.dev/venv/bin/python scripts/digikey_api_smoke.py <DigiKey part number> --mpn <MPN>
.dev/venv/bin/python scripts/digikey_api_smoke.py <DigiKey part number> --save-fixtures <dir>   # write scrubbed fixtures
```

## Architecture

The backend is split so that most logic runs without Django.

| Path | Content |
|---|---|
| `bingoblin/plugin.py` | Plugin registration, settings, URLs, the page route and the navigation item |
| `bingoblin/scanner/` | Pure-Python decoding: keyboard-wedge normalisation, ISO/IEC 15434 envelope, DigiKey parsing, garbled-scan detection |
| `bingoblin/suppliers/digikey_api/` | DigiKey Product Information v4 client, no Django: token, transport, rate limit, products, the label-versus-DigiKey identity check (`identity_check.py`), the full lookup with follow-up answers (`label_lookup.py`), one client per process (`client_provider.py`) |
| `bingoblin/receiving/` | Identification without Django (`identify_label.py`, `inventree_matching.py`, `manufacturer_similarity.py`), the response JSON, the InvenTree database adapter and remembered manufacturers (`django_catalog.py`), remembered categories, the receive plan (`receive_plan.py`) and the writer (`receive_writer.py`) |
| `bingoblin/api/` | REST views: scan, identify, receive, pickers and remembered choices |
| `bingoblin/static/` | The built frontend bundle |
| `frontend/src/` | The BinGoblin page (`ReceivePage.tsx`) with its Scan and Settings tabs (`pageTabs.ts`), scan and receive queues, outcome presentation, the receive panel, the remembered-choice tabs, keyboard-wedge capture and scanner-burst diversion, the Scanner setup settings tab, scanner profiles as data (`scannerSetupProfiles.ts`), test-scan diagnosis, and a Code 128 encoder |
| `e2e/` | Playwright browser tests, keystroke recordings, CDP keystroke replay, the fake DigiKey API |
| `scripts/` | Environment setup, test runners, dev server |

## REST API

All endpoints are under `/plugin/bingoblin/`, need a signed-in user and speak JSON. They are internal to the page and may change between versions.

| Method | Path | Purpose |
|---|---|---|
| POST | `scan/` | Decode only. Takes `barcode`, or `supplier` plus `supplier_sku`. |
| POST | `identify/` | Decode, look up at DigiKey and match to InvenTree. Answers with one `outcome`, and a `receive_plan` for a receivable result. Never writes. Stateless: the page resends the scan with the user's accumulated answers. |
| POST | `receive/` | Everything `identify/` takes, plus location, category, quantity and the duplicate flag. Re-runs identification and writes in one transaction. |
| GET | `part-categories/`, `stock-locations/` | Picker data |
| GET, DELETE | `remembered-manufacturers/`, `remembered-manufacturers/<digikey_manufacturer_id>/` | List or forget remembered manufacturers |
| GET, DELETE | `remembered-categories/`, `remembered-categories/<digikey_category_id>/` | List or forget remembered categories |

DigiKey problems come back as outcomes with status 200, never 500. Status 400 is only for a malformed request or a scan that is not a supported label.

## Contributing

- Open an issue before a large change.
- Keep the [[Design Decisions]]: exact identity, nothing guessed, the user decides.
- Add tests with every change. Add misbehaving scans as payloads.
- Rebuild and commit `static/` when you change the frontend.
- Never commit credentials, or real order and invoice numbers.
