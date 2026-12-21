# AGENTS.md

Instructions for coding agents and humans who change this repository.
CHIRP is radio programming software written in Python 3. Most changes are
radio drivers in `chirp/drivers/`.

This file summarises the project documentation. The wiki and the files in
this repository are the authority. If this file disagrees with them, they
win; fix this file.

## Where the documentation is

Wiki pages (`https://chirpmyradio.com/projects/chirp/wiki/<PageName>`):

- [Developers](https://chirpmyradio.com/projects/chirp/wiki/Developers):
  entry page, how to help, translations.
- [DevelopersAdd_a_Radio](https://chirpmyradio.com/projects/chirp/wiki/DevelopersAdd_a_Radio):
  how to write a new driver, step by step.
- [DevelopersDriverNotes](https://chirpmyradio.com/projects/chirp/wiki/DevelopersDriverNotes):
  rules for difficult driver situations. Read it before you write or review
  driver code.
- [DevelopersToneModes](https://chirpmyradio.com/projects/chirp/wiki/DevelopersToneModes):
  how CHIRP models tone modes.
- [DevelopersPython3Environment](https://chirpmyradio.com/projects/chirp/wiki/DevelopersPython3Environment):
  development setup and how to run the tests.
- [MemoryEditorColumns](https://chirpmyradio.com/projects/chirp/wiki/MemoryEditorColumns):
  what each memory column means to the user.
- [Error-NO_RESPONSE](https://chirpmyradio.com/projects/chirp/wiki/Error-NO_RESPONSE):
  the page a user sees after `RadioNoResponse`.

Files in this repository:

- `.github/pull_request_template.md`: the pull request (PR) rules.
- `tools/check_commit.sh`: the automated checks of the "PR Checks" job.
- `tox.ini`: the test environments.
- `chirp/drivers/template.py`: a commented example of a clone-mode driver.
- `chirp/locale/README.md`: how to add or update a translation.
- `tests/driver_xfails.yaml`: driver tests that are expected to fail.
- `tests/driver_setting_docs.yaml`: radios whose settings must all have a
  description.
- `README.developers`: `chirp.config` options for the developer tools in the
  UI.

## Set up and run

The wiki page DevelopersPython3Environment has the steps for Windows, macOS
and Linux. In short:

```
python3 -m pip install -e .[wx]
python3 -m pip install tox
./chirpwx.py              # run CHIRP from source
```

On Debian/Ubuntu the wiki recommends distribution packages, at least for
wxPython. With a Homebrew Python, use `pipx` instead of `pip`.

Tests run through tox:

```
tox                           # everything (style, unit, driver)
tox -e style                  # style checks and mypy
tox -e unit                   # unit tests in tests/unit
tox -e fast-driver            # driver tests, only drivers changed since origin/master
tox -e driver -- -k ic2820    # driver tests of one module
tox -e driver -- -k Icom      # driver tests of one vendor
```

CI runs `style`, `unit` (without the network tests) and `fast-driver` on
each PR, and `tools/check_commit.sh` as the "PR Checks" job. Run the same
check before you push:

```
./tools/check_commit.sh origin/master
```

It needs `gettext` and `wdiff`. It rebuilds the locale files and writes
temporary files to the working directory, so look at `git status` afterwards.

## Project rules

Source: `.github/pull_request_template.md`.

- All tests must pass. The "PR Checks" job is speculative, but it generally
  needs to pass.
- Rebase commits on the current `master`. Do not put merge commits in a PR.
- Commits in one PR must be related. Squash intermediate commits into
  logical units; a "fix tests" commit does not need to survive.
- Keep cleanup commits separate from functional changes.
- A major feature or bug fix references a
  [CHIRP issue](https://chirpmyradio.com/projects/chirp/issues) in the commit
  message, as `Fixes #1234` or `Related to #1234`. The ticket system links
  the commit through this pattern.
- Commit message format: a short first line, a blank line, then the body.
  The first line is emailed to the users' list after each build, so it must
  mean something to a regular user. Examples: `thd74: Fixed tone decoding`,
  `uv5r: Added settings support`.
- A new driver comes with a test image in `tests/images`. Thin aliases of a
  driver that is already tested are the exception.
- All new drivers use `MemoryMapBytes`.
- All files are GPLv3 licensed or contain no license text. No additional
  usage restrictions (for example "noncommercial").
- No new Python 2 compatibility code (`six`, `future`, and so on).

### What `tools/check_commit.sh` rejects

In added Python lines:

- imports of `six`, `builtins` or `past`, and the word `future`;
- `MemoryMap(` (use `MemoryMapBytes`);
- `print(`;
- `eval(`;
- `_(` with an argument that is not a string literal. Translated strings
  must be literals.
- a line that contains "license" and is not GPL text.

In added lines of `chirp/drivers/*.py`:

- an import of `wx`. Drivers do not import GUI components and do not
  manipulate the GUI.
- `subprocess` or `webbrowser`. Drivers do not spawn external commands.

In the change as a whole:

- merge commits;
- a file with CRLF line endings. Files use LF.
- additions to `tools/cpep8.manifest` or `tools/cpep8.blacklist`. Fix the
  code instead.
- stale locale files. If you add or change a translated string, run
  `make -C chirp/locale clean all` and commit the result.
- a new Python file in `chirp/drivers/` without a new file in
  `tests/images`;
- a change that modifies an existing test image and a `.py` file together.
  That combination can hide a break for users who upgrade.
- a new Python file that shares more than 51% of its text (measured with
  `wdiff`) with an existing driver.

In each commit message:

- a first line that is not under 99 characters;
- a second line that is not blank.

### Tests that are expected to fail

`tests/driver_xfails.yaml` lists expected failures per radio class ID, each
with `class`, `test` and `reason`. `tox.ini` sets `xfail_strict`, so a
listed test that passes fails the run: remove the entry when you fix the
driver. The wiki asks for help with these drivers.

A radio listed in `tests/driver_setting_docs.yaml` must give a description
(`set_doc()`) to every setting. Keep the list sorted.

## Driver guidelines

Sources: DevelopersAdd_a_Radio and DevelopersDriverNotes.

### Before you write code

- Do not copy a driver. If the radio is similar to a supported radio,
  subclass that driver. Refactor the existing driver first if that makes it
  easier to reuse.
- Read `chirp/drivers/template.py`, the whole file.
- Read DevelopersDriverNotes.

### Clone mode and live mode

- Use clone mode if the radio can transfer its memory as a block.
- A clone-mode driver downloads the whole memory of the radio if possible,
  also the regions it does not support yet, and also if the vendor software
  reads less.
- If a region must not be written, exclude it only on upload. The download
  stays a full image.
- Use live mode only for radios that give access memory by memory. Start
  from `chirp/drivers/kenwood_live.py`.

### Serial line discipline

- Keep the default timeout (about 500 ms). Do not make it shorter.
- Read the exact number of bytes you expect.
- If a read returns fewer bytes, report an error. Do not try to recover.
- Do not write your own non-blocking read loop or read buffer on top of a
  short timeout.
- Do not "clear the input buffer" or read and discard junk. The need for it
  usually means that part of the protocol is missing.
- Do not change line parameters, the timeout included, during a transfer.

### Communication errors

- Raise `chirp.errors.RadioError` or a subclass for communication errors in
  `sync_in()` and `sync_out()`.
- Raise `chirp.errors.RadioNoResponse` only when the radio sent no response
  at all. It sends the user to the Error-NO_RESPONSE page; read that page
  for the criteria.
- If the radio needs an "exit clone mode" command, send it in a `finally`
  block, so that it runs on success and on failure.

### Logging

- Do not trace serial data into the debug log. CHIRP traces serial
  communication itself, into a separate file per session.
- Use `self.pipe.log()` to annotate that trace, for example with the block
  you request.

### Reuse common code

- Checksums: `chirp/checksum.py`.
- Kenwood-style tone encoding, which many low-cost radios use:
  `chirp/kenwood_tone.py`.
- GMRS and other North American channel definitions: `chirp/bandplan_na.py`.

### Memories

- `get_memory()` never changes the radio memory. If the stored data is
  invalid, correct it in the `chirp_common.Memory` object you return.
- `set_memory()` never changes its input. The UI calls `get_memory()`
  afterwards, and that call shows what the driver stored.
- Immutable fields: set `mem.immutable = ['mode']` (for example) when the
  location of the memory fixes a value, such as a per-mode call channel or
  fixed GMRS channels. If the rule depends on other content of the memory,
  implement `validate_memory()` instead.
- To make a `mem.extra` setting immutable, call
  `RadioSettingValue.set_mutable(False)`. Do not put `extra` into
  `mem.immutable`.
- Implied modes (the radio selects the mode from the frequency, for example
  AM in the airband): list the mode in `valid_modes`, coerce `Memory.mode`
  in that range, and return a `chirp_common.ValidationWarning` from
  `validate_memory()` on a mismatch. Use the exact message strings from
  DevelopersDriverNotes to keep the translation work small.
- Radios that store only TX and RX frequencies: the driver must still
  support Duplex `+`/`-` with an offset. Use
  `chirp_common.split_to_offset()`. A TX/RX separation of 70 MHz or less is
  a duplex; a larger separation is Duplex `split`.
- Special channels (scan limits, call channel, and so on): list their names
  in `RadioFeatures.valid_special_chans`. `get_memory()` receives the name
  or the index. Set `Memory.number` to an index above the last regular
  memory, unique per special channel, with no holes in the sequence.

### Settings

- Use `MemSetting` for new radio settings and for `mem.extra`. It binds a
  setting to a field of the memory map.
- `set_settings()` then calls `settings.apply_to(self._memobj)`. The call
  returns the settings that are not `MemSetting`; handle those by hand.

### Features, detection and the UI

- `get_features()` must be cheap. CHIRP calls it often. It does not query
  the radio and does not dig through memory.
- New drivers do not implement `match_model()`. CHIRP identifies its images
  by their metadata. The exception is a driver that must detect a foreign
  file format, such as a file of the vendor software.
- The driver implements the CHIRP model; the GUI implements the view. Do not
  try to steer display or presentation, and do not depend on a specific UI
  behaviour.

### Test images

- Save the image as `tests/images/Vendor_Model.img`.
- Make it a "torture test": some empty memories, unusual tuning steps,
  RX-only bands and sub-bands, non-default modes, and extra settings with
  varied values.

## Tone modes

Source: DevelopersToneModes. `Memory.tmode` selects the mode:

- empty: no tone is sent or required.
- `Tone`: transmit a CTCSS tone, receive with carrier squelch.
- `TSQL`: transmit a tone and require the same tone on receive.
- `DTCS`: transmit a DCS code and require the same code on receive.
- `TSQL-R`, `DTCS-R`: squelch when the tone or code is received, carrier
  squelch otherwise. They use the same field as `TSQL` and `DTCS`.
- `Cross`: transmit and receive differ; `Memory.cross_mode` holds the
  combination as `TX->RX`.

The field that holds a value depends on the features `has_ctone` and
`has_rx_dtcs`:

| Mode | `rtone` | `ctone` | `dtcs` | `rx_dtcs` |
|---|---|---|---|---|
| `Tone` | used | | | |
| `TSQL` | if not `has_ctone` | if `has_ctone` | | |
| `DTCS` | | | if not `has_rx_dtcs` | if `has_rx_dtcs` |
| Cross `->Tone` | if not `has_ctone` | if `has_ctone` | | |
| Cross `->DTCS` | | | if not `has_rx_dtcs` | if `has_rx_dtcs` |
| Cross `Tone->` | used | | | |
| Cross `Tone->Tone` | used (TX) | used (RX) | | |
| Cross `Tone->DTCS` | used | | if not `has_rx_dtcs` | if `has_rx_dtcs` |
| Cross `DTCS->` | | | used | |
| Cross `DTCS->Tone` | if not `has_ctone` | if `has_ctone` | used | |
| Cross `DTCS->DTCS` | | | used (TX) | used (RX) |

Convention: use Cross `Tone->Tone` only when the two tones differ, and
`TSQL` when they are equal. In the same way, use Cross `DTCS->DTCS` only
when the two codes differ, and `DTCS` when they are equal.

Radios that always store separate TX and RX values (many Wouxun and Baofeng
style radios) are in effect always in Cross mode. Their drivers detect the
common cases and present them as `Tone`, `TSQL` or `DTCS`.

## Maintainer review feedback

These points are not wiki text. The maintainer stated them in the review of
a recent driver PR.

- Do not add "Unknown" entries to a list to cover invalid stored values. Let
  the settings UI flag the invalid value.
- In `set_memory()`, write all fields every time. Do not try to preserve
  existing bytes of the memory.
- Do not add wrapper classes around `chirp_common.Status`.
- In transfer code, prefer a `for` loop over a known list of blocks to an
  open `while` loop.
