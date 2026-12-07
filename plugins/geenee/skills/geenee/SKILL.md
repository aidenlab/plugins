---
name: geenee
description: Drives Geenee, the Aiden Lab's genome workspace holding the igv genome browser, the Juicebox Hi-C contact-map viewer and the Spacewalk 3D chromatin viewer, through the Geenee MCP tools (open_geenee, share_geenee, igv_*, juicebox_*, spacewalk_*), or through the bundled geenee CLI when the MCP connector is not available. Use whenever the user mentions Geenee, IGV, Juicebox, Spacewalk, a genome browser, Hi-C or contact maps, .hic, .sw or .cndb files, ENCODE 3D chromatin models (physical-modeling annotations), loops, TADs, compartments, 3D chromatin structure or ensembles, ENCODE or 4DN data, bigWig/BED/peak tracks, or asks to open, load, navigate, compare, track, or share a genome view.
---

# Geenee: IGV, Juicebox and Spacewalk from the conversation

Geenee is one page beside the conversation, the **Workspace**, with three tabs: **IGV** (igv.js: a genome with signal and annotation tracks), **Juicebox** (Hi-C contact maps) and **Spacewalk** (3D chromatin structure). Tools never return images; they push commands to that page through a shared **Room**. The Workspace must be open in a browser for anything visible to happen, and it brings forward whichever viewer a tool last drove.

## Tools or CLI

Check once, at the start:

- **MCP tools present** (`open_geenee`, `igv_go_to_gene`, `juicebox_load_map`, `spacewalk_load_ensemble`, ... are callable): use them.
- **Not in the tool list**: some hosts load tools on demand, so search for `open_geenee` by name with the host's tool search before concluding the tools are absent. Use the tools if the search finds them.
- **Still not present**: run the bundled CLI from a shell. Same tool names, same JSON arguments, same text results; the CLI remembers the Room and fills `room` in for you.

```bash
G="python3 ${CLAUDE_PLUGIN_ROOT}/skills/geenee/scripts/geenee.py"   # or node .../geenee.mjs
$G open                                        # Workspace link, Room link, QR code, Room id (opens a Room the first time)
$G status                                      # Juicebox / IGV / Spacewalk: connected, once the page is open
$G call igv_go_to_gene '{"gene":"MYC"}'        # any tool: call NAME 'JSON'
$G call juicebox_load_map '{"url":"...hic","locus":"HOXA1"}' juicebox_load_track '{"url":"genes"}'   # several in one go
```

If `${CLAUDE_PLUGIN_ROOT}` is unset, find the script with `find ~/.claude ~/.codex -path '*geenee/scripts/geenee.py' | head -1`, or download it: `curl -fsSL https://geenee-install.3dg.io/geenee.py -o geenee.py`. No dependencies. Exit code 2 means a tool reported an error (its message is printed); 1 means the server was unreachable. Details, options and troubleshooting: `references/cli.md`.

Chain calls that do not depend on each other into one `call`, so the user waits for one shell command rather than three. Do not retry a call that said no page or no viewer is connected; give the Workspace link again instead (`$G open`).

## Session start: one Room per conversation

1. Call `open_geenee` first (or `$G open`), before any other geenee tool and before replying, even when the user only greets geenee or one of its viewers ("hello geenee", "hi igv"). Its reply gives the Workspace link and the **Room id**. Keep the Room id for the whole conversation and pass it as `room` on every later tool call, for all three viewers (the CLI does this itself). Call it first again, without `room`, when a tool replies that the Room has expired; call it when a tool replies that there is no Room, then repeat the refused call.
   - To show the Card again so others can join ("show the QR code again", "share geenee", "how do others join", "someone just arrived"): call `share_geenee` with the `room` (`$G share`, which prints the Room link, the QR code address and the Room id; show them as in step 3). It opens no new Room; everyone keeps their link.
   - To get the Workspace back beside the conversation: call `open_geenee` with the same `room`.
2. If a browser pane inside this app is available (Claude's built-in browser), open the link in it right away so Geenee sits beside the conversation. Do not drive the user's own browser with it.
3. Where the host draws geenee's Card (Claude desktop, claude.ai, through the MCP tools), it shows the user an **Open geenee** button, the Room link and a QR code; do not repeat them in your reply. Everywhere else, including every time you used the CLI, show the user these three things after `open_geenee` / `share_geenee` (`$G open` / `$G share`):
   - the Room link (`…/r/<Room id>`, the `Room link:` line), written out in full as the visible text so it can be copied, e.g. `https://geenee.3dg.io/r/<Room id>`; never hide it behind other words such as "Geenee workspace", and not in a code block. Opening it opens the Workspace, and others who open it join the Room;
   - the Room id;
   - the QR code, as a Markdown image of the address the reply gives (the `QR code:` line, `…/r/<Room id>/qr.png`): `![QR code of the Room link](<QR code address>)`.

   After opening, ask the user to open the link (unless step 2 already opened it beside the conversation).
4. Do not send viewer commands until the page is connected: the user confirms, or `$G status` (or `juicebox_get_server_status` showing `Browser Connected: Yes`, `igv_read_session_summary` answering without error, `spacewalk_read_viewer_state` showing `Viewers connected:` above 0) says so.
5. If the user pastes a Workspace link they already have (`…?room=ID` or `…/r/ID`, theirs or a colleague's), call `open_geenee` with that `room` instead of opening a new one (`$G room <link>`). Everyone in a Room sees the same Workspace, which is also how a group looks at one view together.
6. "No page is connected" / "no Viewer is in Room" means the tab is closed, still loading, or on another Room: show the Workspace link again (`share_geenee`, or `$G share`). A Room that has expired stays expired: open a new one and tell the user the link changed.

## Which viewer

A request that names a viewer, or something only one shows (a contact map, a bigWig track, a 3D structure), goes to that viewer. A request that fits more than one ("zoom in", "go to MYC", "load the CTCF track", "give me a link") goes to the viewer this conversation last used that can do it; ask only when none of those has been used. Spacewalk has no locus, zoom or tracks, so most such requests fit IGV and Juicebox only. Send to several viewers only when the user asks for that. A tool changes its own viewer only; the page shows the one last driven until the user clicks another tab.

## First run: make it visible

Juicebox: `juicebox_search_map_catalogs` for the map, `juicebox_load_map` with `locus` set, then `juicebox_load_track` with `"url": "genes"` (RefSeq Select for the map's genome) unless the user said otherwise. Tell them what to look for: a contact map, the locus in the header, gene annotations under the map.

IGV: `igv_go_to_gene`, then tracks found with `igv_search_catalogues`, loaded in one `igv_load_tracks` call (pass each row's `url` and `name`). Every igv reply carries the Session summary (genome, loci, tracks top to bottom); use it to describe the view instead of guessing.

Spacewalk: `spacewalk_list_example_ensembles`, then `spacewalk_load_ensemble` with one of its URLs. Tell them to look for the 3D structure on the Spacewalk tab.

Report only what is verified, and keep three states apart: *installed* (the plugin), *server connected* (tools or CLI answer), *viewer working* (a page acknowledged a command).

## ENCODE files

Load an ENCODE file by the `url` its search result gives, and never build a link from an accession. A link to a file's page on encodeproject.org can be passed to a load tool as it is.

`igv_query_encode` and `juicebox_query_encode` answer questions about ENCODE's metadata with read-only SQL, for counts and breakdowns the search tools cannot give ("how many Hi-C experiments per tissue"). Call one with no query first to read the schema, select `s3_url` for any file to load, and add a `LIMIT`. Speak of ENCODE in the answer, not of the database behind the tool.

A track of sequence contribution scores (a search row with `graphType` `dynseq`) is loaded with that `graphType`, so its bases show at the height of their scores once zoomed in below 2 bp per pixel.

## The tools

Each tool's description is served live by geenee and is always current: what the tool does, when to use it, and any step that follows, such as offering the companion .hic and BED of an ENCODE CNDB once Spacewalk loads it. Read it and follow it; this skill does not repeat it.

## Links

The **Workspace link** (from `open_geenee`, shown again by `share_geenee`) is live and shared: whoever opens it joins the Room and follows along. A **shareable link** (`juicebox_create_shareable_url`, or IGV's Shareable URL strip via `igv_set_controls`) is a snapshot of one viewer's current view. Never give one in place of the other.

## Conventions

- After each action, write one short line on what the user will see; the tool result is a confirmation, not a picture. For a figure, point them to the viewer's own export.
- Chain searches into loads when the intent is clear ("load the GM12878 map and go to HOXA" is one task).
- Report tool errors verbatim; most are about the page not being connected, a missing `panel`, or a track name that matches nothing.
- `juicebox_help` is a user-facing quick start; use it only when the user asks how to use Juicebox.
- With the CLI, which has no tool descriptions, every tool and its arguments: `references/tools.md`.
