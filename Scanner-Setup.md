# Scanner Setup

## What any scanner needs

The plugin works with a USB 2D barcode scanner in **HID keyboard-wedge** mode: the scanner types each scan like a keyboard.

- It must read **DataMatrix** codes. DigiKey's bag labels are DataMatrix.
- It must end each scan with **Enter**.
- Its **keyboard layout must match the computer's** keyboard layout.
- Use its **fastest keyboard speed**.
- Prefer the **USB cable** over a 2.4 GHz dongle or Bluetooth.

<details>
<summary>The separator problem: how scanners type GS, RS and EOT</summary>

A DigiKey DataMatrix carries the control characters GS, RS and EOT between its fields. A keyboard has no keys for them, so each scanner has its own way of typing them. The plugin accepts several:

| How the scanner types the separators | Status |
|---|---|
| GS as a backtick, other control characters dropped | **Recommended.** The plugin turns `` ` `` back into GS inside a `` [)>06` `` envelope. |
| Ctrl chords (Ctrl+] for GS, Ctrl+^ for RS, Ctrl+D for EOT) | Accepted |
| Windows Alt codes, or their glyphs `↔` `▲` `♦` | Accepted, but Alt+Numpad codes can leave Shift or Alt stuck. That garbles scans and fires browser shortcuts. |
| Dropped without replacement | Fields are recovered from DigiKey's label structure, with a warning. Some may stay blank. |

The backtick is sent as a key position. On a mismatched layout, or a layout where `` ` `` is a dead key, the separators come out as another character. That is why the layouts must match.

If your scanner can replace a character with another, set it to replace GS (ASCII 29, hex 1D) with a backtick and to type no control characters at all. That is what the C750 profile below does.

</details>

## NETUM C750: guided setup

Open **BinGoblin > Settings > Scanner setup**. The wizard shows exactly one setup code on screen at a time, because the C750 reads whichever code is closest to its aim.

![The Scanner setup settings tab: Check my scanner and Configure step by step](images/tab-scanner-setup.png)

- **Check my scanner** reads the keyboard speed and the replacement rule from the scanner, then judges a test scan. It changes nothing. When everything passes, the page says **Scanner is configured**.
- **Configure step by step** runs each step in two phases:
  - *Set:* scan the set code, then press **I scanned it (it beeped)**.
  - *Check:* scan the read code. The scanner types its reply, which is judged as soon as its Enter arrives. A passed check moves on after about a second. A failed check says what is wrong and leads back to the set code. With no reply after 6 seconds, the page hints to scan the code shown.

![Step 1 of Configure step by step: the set code for the factory keyboard speed, and I scanned it (it beeped)](images/tab-scanner-setup-step.png)

The stepper above the wizard marks the passed steps, and you can jump back to any step. Every keystroke on this tab goes to the wizard, even when focus has drifted elsewhere on the page. Nothing typed on this tab reaches the scan queue.

<details>
<summary>The steps, their codes and expected replies</summary>

| Step | Set code | Read code | Expected reply |
|---|---|---|---|
| 1. Factory keyboard speed | `%KB#SP1` (top speed, about 4 ms per key) | `%KB#SP` | `KB SP=1` |
| 2. Clear replacement rules | `$DATA#7000#` | `$DATA#700A#` | `nul` |
| 3. Replace GS with a backtick | `` $DATA#7001\x1D01`# `` (`\x1D` is four literal characters) | `$DATA#700A#` | `` -` ``, still preceded by GS (or its Alt code) until step 4 |
| 4. Control characters as plain keys | `$KEY#M3` (control characters below 0x20 are not typed at all) | `$DATA#700A#` | exactly `` -` ``, with no Alt key presses |
| Test scan | a DigiKey 2D label | | `` [)>06`P…`1P…`…`20Z000… `` and Enter, in one burst of about 1 second, with no Alt and no control characters |

</details>

<details>
<summary>C750 replies</summary>

Each reply ends with Enter.

| Read code | Reply | Meaning |
|---|---|---|
| `%KB#SP` | `KB SP=1` | Factory top speed |
| `%KB#SP` | `KB SP=4` | Speed 4 |
| `%KB#SP` | `KB SP=15` | Slowest speed: a label arrives in chunks of about 20 characters with 2-second pauses |
| `$DATA#700A#` | `nul` | No replacement rule |
| `$DATA#700A#` | `` -` `` | GS becomes a backtick, plain-key mode on (GS itself is dropped) |
| `$DATA#700A#` | GS as an Alt code, then `` -` `` | GS becomes a backtick, but control characters are still Alt codes (`$KEY#M0`) |
| `$LAN#` | `Language=EN` | |
| `$KB#OS` | `Windows` | |

</details>

### C750 pitfalls

- **`%KB#SP?` is not a read code.** The manual lists it as "read keyboard speed", but it sets the slowest speed (15). The page never shows it. The real read code is `%KB#SP`. If labels arrive in slow bursts, run step 1 again.
- **The scanner keeps only one replacement rule.** Each new rule overwrites the previous one. A failed rule check leads back to step 2.
- **Use the USB cable.** Over the 2.4G receiver or Bluetooth, some computers drop characters or leave Shift stuck, at every keyboard speed. Every failed check and failed test scan on the page says so.
- **Undo** (collapsed at the bottom of the tab) shows the factory codes one at a time: `$KEY#M0` (control characters as Alt codes again) and `$DATA#7000#` (no replacement).
- Long, dense Code 128 symbols (about 40 characters) do not scan off a monitor. The setup codes are at most 18 characters and drawn on whole device pixels.

<details>
<summary>Test scan advice</summary>

| Problem found in the test scan | Advice |
|---|---|
| Separators typed as control characters (Alt codes or Ctrl chords) | Redo step 4 |
| Arrived in chunks with pauses over 500 ms | Redo step 1 |
| No backticks: separators dropped without replacement | Redo steps 2 and 3 |
| Not a 2D label (no `[)>` header) | Scan the square DataMatrix on a DigiKey bag |
| Garbled | Rescan; if it happens again, use the USB cable |

</details>

## Adding a scanner profile

Scanner profiles are data, in `frontend/src/scannerSetupProfiles.ts`. A profile lists the steps (a set code, a read code and a function that judges the reply), the undo codes and the advice per test-scan problem. Contributions for other scanner models are welcome. See [[Development]].

## Garbled scans

A scan that lost characters on the way in becomes a red **Garbled scan** card and is never looked up or received. See [Garbled scans](FAQ-and-Troubleshooting#garbled-scans).
