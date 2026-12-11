# Geenee tool reference

Generated from the live server's `tools/list` (72 tools) by `scripts/gen-tools-md.py`. Call them as MCP tools when the connector is present, or as `geenee.py call <name> '<json>'` otherwise; names and arguments are identical. Every tool except `open_geenee` also takes `room` (string, required): the Room id from the reply of `open_geenee`. It is left out of the argument lists below; the CLI fills it in.

## Contents

- Opening and sharing the Workspace: `open_geenee`, `share_geenee`
- IGV: navigation: `igv_go_to_gene`, `igv_go_to_locus`, `igv_zoom_in`, `igv_zoom_out`, `igv_change_genome`
- IGV: tracks and data: `igv_search_catalogues`, `igv_query_encode`, `igv_load_tracks`, `igv_remove_track`, `igv_set_track_height`
- IGV: track appearance: `igv_rename_track`, `igv_set_track_color`, `igv_set_data_range`, `igv_set_signal_style`, `igv_set_display_mode`, `igv_set_color_by`, `igv_group_reads`, `igv_show_track_parts`, `igv_set_visibility_window`, `igv_set_arcs`
- IGV: view, state and sharing: `igv_set_crosshairs`, `igv_set_centre_line`, `igv_set_controls`, `igv_read_session_summary`
- Juicebox: status and help: `juicebox_get_server_status`, `juicebox_help`
- Juicebox: finding data: `juicebox_search_map_catalogs`, `juicebox_get_map_details`, `juicebox_search_encode_hic`, `juicebox_search_encode`, `juicebox_query_encode`, `juicebox_list_data_sources`, `juicebox_get_data_source_statistics`
- Juicebox: maps and navigation: `juicebox_load_map`, `juicebox_load_control_map`, `juicebox_goto_locus`, `juicebox_zoom_in`, `juicebox_zoom_out`, `juicebox_select_normalization`, `juicebox_set_color_scale`, `juicebox_set_map_foreground_color`, `juicebox_set_map_background_color`
- Juicebox: panels: `juicebox_list_panels`, `juicebox_close_panel`, `juicebox_unload_map`, `juicebox_show_panel_controls`
- Juicebox: tracks: `juicebox_load_track`, `juicebox_list_tracks`, `juicebox_remove_track`, `juicebox_set_track_color`, `juicebox_set_track_name`, `juicebox_set_track_data_range`, `juicebox_set_track_autoscale`, `juicebox_set_track_log_scale`
- Juicebox: sessions and sharing: `juicebox_save_session`, `juicebox_load_session`, `juicebox_create_shareable_url`
- Spacewalk: ensembles and state: `spacewalk_list_example_ensembles`, `spacewalk_load_ensemble`, `spacewalk_select_ensemble_group`, `spacewalk_load_session`, `spacewalk_read_viewer_state`
- Spacewalk: appearance and camera: `spacewalk_set_render_style`, `spacewalk_step_ball_radius`, `spacewalk_step_stick_radius`, `spacewalk_set_background_color`, `spacewalk_adjust_background`, `spacewalk_reset_camera`
- Spacewalk: track coloring: `spacewalk_set_track_coloring`, `spacewalk_clear_track_coloring`

## Opening and sharing the Workspace

### `open_geenee`

Call this first in a conversation, before any other geenee tool, so the user is shown geenee's Card before any viewer acts; and first again whenever a geenee tool replies that the Room has expired. Call it even when the user only greets geenee or one of its viewers ("hello geenee", "launch geenee", "hi igv", "hello juicebox", "hello spacewalk"), straight away instead of only greeting back, and when the user asks to open geenee, IGV, a genome browser, Juicebox, a contact map, Spacewalk or 3D chromatin. It gets the link that opens geenee: one page beside the conversation holding the igv genome browser, the Juicebox contact-map viewer and the Spacewalk 3D chromatin viewer. One call opens all three viewers; there is no separate tool to open any one of them. If you have a browser that shows pages inside this app, beside the conversation, open the link in it right away: all three viewers connect there and later tool calls redraw them. Use only such an in-app browser; a tool that drives the user's own web browser is not one, and if there is no in-app browser do not try anything else. Where this app draws geenee's Card, the user is shown it, with an Open geenee button, for when the link is not opened beside the conversation; the result says what to show where there is no Card. The result of this tool names the Room id: pass it as room on every later geenee tool call in this conversation.

- `room` (string, optional): Only to get geenee back beside the conversation, with all three viewers showing what they last showed, once it was opened in this conversation: the Room id from that reply of open_geenee. Leave it out the first time: geenee then opens in a new Room.

### `share_geenee`

Shows the user geenee's Card again, with its Room link and QR code, so that others can join the same Room. Call it when the user asks to "show the QR code again", to "share geenee", "how do others join" or says "someone just arrived". It opens no new Room: the people already in the Room keep their link. Where this app draws no Card, the result says how to show the Room link and QR code in your reply.

- no arguments besides `room`

## IGV: navigation

### `igv_go_to_gene`

Move igv-bot to a gene by its name, such as "MYC" or "BRCA1", looked up in the current genome. An unknown gene is reported as an error and the view does not move. The reply is the resulting Session summary: genome, loci, and tracks in display order.

- `gene` (string, required): Gene name or symbol, such as "MYC"

### `igv_go_to_locus`

Move igv-bot to a locus given as coordinates, such as "chr8:127,735,434-127,742,951", or to a whole chromosome, such as "chr8". Use "all" for the whole-genome view. Several loci separated by spaces are shown side by side. For a gene name use igv_go_to_gene. The reply is the resulting Session summary: genome, loci, and tracks in display order.

- `locus` (string, required): Coordinates as chr:start-end (1-based, commas allowed), a chromosome name, or "all"

### `igv_zoom_in`

Zoom igv-bot in by a factor of two, keeping the centre of the view. Call it again to zoom further. The whole-genome view does not zoom: go to a locus or gene first. The reply is the resulting Session summary: genome, loci, and tracks in display order.

- no arguments besides `room`

### `igv_zoom_out`

Zoom igv-bot out by a factor of two, keeping the centre of the view where possible. Call it again to zoom further. The whole-genome view does not zoom. The reply is the resulting Session summary: genome, loci, and tracks in display order.

- no arguments besides `room`

### `igv_change_genome`

Change igv-bot to another genome assembly, such as "hg19", "mm39" or "hs1" (human T2T). The tracks now loaded are removed and the new genome opens with its own default tracks, at its default view. Only the genomes on the igv.org genome list are available; for one that is not, the reply says so, lists those that are, and igv-bot is left as it was. The reply is the resulting Session summary: genome, loci, and tracks in display order.

- `genome` (string, required): Genome id as on the igv.org genome list, such as "hg38", "hg19", "mm39" or "hs1"

## IGV: tracks and data

### `igv_search_catalogues`

Find tracks for a loose request, such as "CTCF ChIP-seq in K562", in the ENCODE and 4DN Catalogues: the tables of signal, peak and annotation files those projects publish for a genome. Use this whenever the user asks for data by what it is instead of by URL. Both Catalogues are searched at once, for the genome igv-bot is showing. Matching ignores case and punctuation, so "H3K27ac", "h3k27ac" and "H3-K27ac" find the same rows; there are no synonyms, so use the Catalogues' own terms (a cell line as "K562" or "GM12878", an assay as "ChIP-seq" or "DNase-seq"). The reply holds the count of all matching rows, in total and in each Catalogue, and at most 20 of them in full, each with the name and url to load it as a track. When more match than are shown, narrow the search with the filters or with more words. The 4DN rows are the compartments, boundaries and insulation scores of Hi-C experiments: ask for them by outputType. When a loose request matches many tracks, pick a sensible default (for ChIP-seq, a "fold change over control" signal of the replicates together, such as bioRep "1,2"), say in one line what you picked, and load it; ask the user only when the candidates differ in a way they would care about. Hi-C contact matrices and tables of gene or transcript quantifications are never offered: igv-bot cannot show them.

- `text` (string, optional): Free text, such as "CTCF K562". Every word must be somewhere in a row, in any column, so use the few words that name the data and leave out words like "tracks" or "data".
- `biosample` (string, optional): Only rows whose biosample (cell line, tissue or cell type) carries these words, such as "K562" or "liver"
- `assay` (string, optional): Only rows whose assay carries these words, such as "ChIP-seq", "DNase-seq", "RNA-seq" or "Hi-C"
- `target` (string, optional): Only rows whose target (the protein or histone mark of a ChIP-seq experiment) carries these words, such as "CTCF" or "H3K27ac". 4DN rows have no target.
- `outputType` (string, optional): Only rows whose output type carries these words, such as "fold change over control", "signal p-value" or "peaks" in ENCODE, and "compartments", "boundaries" or "insulation score" in 4DN
- `genome` (string, optional): Genome id as on the igv.org genome list, such as "hg38" or "mm10". Leave it out to search for the genome igv-bot is showing, which is nearly always what is wanted.

### `igv_query_encode`

Research ENCODE metadata with read-only ClickHouse SQL: counts, breakdowns and joins that the Catalogue search cannot answer, such as how many experiments an assay has per cell line, or every file of an experiment. Call it with no query to read the schema: the views, their columns and example queries. Then send one SELECT. Always add a LIMIT; at most 1,000 rows come back and a query runs for at most 10 seconds. The link of a file is its s3_url: select it for any file you may load, and pass it to igv_load_tracks. Never build a link from href. Cite accessions. In your reply, speak of ENCODE: do not mention this database, its date, or how links are served unless the user asks.

- `query` (string, optional): One ClickHouse SELECT, with a LIMIT. Leave it out to read the schema.
- `params` (object, optional): Values for the named parameters of the query, such as {"cell": "K562"} for {cell:String}

### `igv_load_tracks`

Load one or several tracks into igv-bot, each from the URL of its file. The URLs come from a reply of igv_search_catalogues (pass the row's url, and its name as the track's name) or from the user, who may give any URL their browser can fetch. Load every track a request asks for in one call: they are shown in the order given, and the Session summary of the reply says where igv.js put them, as a rule above the genome's own annotation track. A track given no name gets igv.js's default, the name of its file. When a loose request matches many tracks in the Catalogues, pick a sensible default, say in one line what you picked, and load it; ask the user only when the candidates differ in a way they would care about. A track that does not load is reported as an error carrying igv.js's own message, as for a file that does not exist or a host that does not permit cross-origin requests; the other tracks of the call are still loaded, and the Session summary shows which. A igv_search_catalogues row that has a graphType, as the sequence contribution scores of a model have dynseq, is to be loaded with it: dynseq draws the bases of the sequence at the height of the values once the view is below 2 bp per pixel, and bars further out. The reply is the resulting Session summary: genome, loci, and tracks in display order.

- `tracks` (array of object, required): The tracks to load, in the order they are to be shown, top to bottom
  - `url` (string, required): The URL of the track's file, such as the url of a igv_search_catalogues row
  - `name` (string, optional): The name to show the track under, such as the name of a igv_search_catalogues row. Leave it out for the file's name.
  - `graphType` (one of `bar`, `line`, `points`, `heatmap`, `dynseq`, optional): How a signal track is drawn from the start. Pass the graphType of a igv_search_catalogues row that has one; otherwise leave it out.

### `igv_remove_track`

Remove one track from igv-bot, addressed by its name or by its position in the tracks of the Session summary, counted from 1 at the top: "the second track" is position 2 and "the bottom one" is the last. Give name or position, not both. The user also reorders and removes tracks by hand, so take a position from the Session summary of the reply just before, or call igv_read_session_summary first. A name or position that matches no track is reported as an error listing the tracks, and a name that several tracks share as an error giving their positions; either way nothing is removed. The sequence track cannot be removed. The reply is the resulting Session summary: genome, loci, and tracks in display order.

- `name` (string, optional): The name of the track as the Session summary gives it. Case does not matter.
- `position` (number, optional): The position of the track in the tracks of the Session summary: 1 is the top track

### `igv_set_track_height`

Set the height of one, several or all tracks of igv-bot: to a number of pixels, or "taller" (half as high again) or "shorter" (two thirds as high), so that one undoes the other. A height runs from 1 to 1000 pixels: a number outside that is an error, and taller and shorter stop there. Address the tracks by their names, by their positions in the tracks of the Session summary, counted from 1 at the top, or pass all for every track. Change every track a request means in one call. The user also reorders, resizes and removes tracks by hand, so take positions and heights from the Session summary of the reply just before, or call igv_read_session_summary first. A name or position that matches no track is reported as an error listing the tracks, and a name that several tracks share as an error giving their positions; either way no height is changed. The sequence track keeps its height: all leaves it as it is, and addressing it is an error. The Session summary gives heights in whole pixels. A reply begins with a note when taller or shorter stopped at a limit, or when every track already had the height asked for, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `height` (number/one of `taller`, `shorter`, required): The height in pixels, from 1 to 1000, or "taller" for 1.5 times the height each track has now, or "shorter" for two thirds of it
- `names` (array of string, optional): The names of the tracks as the Session summary gives them. Case does not matter.
- `positions` (array of number, optional): The positions of the tracks in the tracks of the Session summary: 1 is the top track
- `all` (boolean, optional): True for every track, in place of names and positions

## IGV: track appearance

### `igv_rename_track`

Give one track of igv-bot a new name, the name it is shown under. Address the track by its name or by its position in the tracks of the Session summary, counted from 1 at the top; give name or position, not both, and the new name as newName. The user also reorders and renames tracks by hand, so take a position from the Session summary of the reply just before, or call igv_read_session_summary first. A name or position that matches no track is reported as an error listing the tracks, and a name that several tracks share as an error giving their positions; either way nothing is renamed. The sequence track cannot be renamed. A reply begins with a note when the track already had the new name, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `name` (string, optional): The name of the track as the Session summary gives it now. Case does not matter.
- `position` (number, optional): The position of the track in the tracks of the Session summary: 1 is the top track
- `newName` (string, required): The name to show the track under from now on

### `igv_set_track_color`

Set the color of one, several or all tracks of igv-bot, as igv.js's own "Set track color" and "Set alt color" do. color is the color a track is drawn in; altColor is a second color, for the negative values of a wig (signal) track and the minus-strand features of an annotation track. Give either or both, each as "#RRGGBB" or "rgb(R, G, B)": turn a color's name, such as "dark blue", into one of these. "unset" gives a track back the color it was loaded with. Annotation, alignment, variant, wig, interact and shoebox tracks take a color; only wig and annotation tracks take an altColor. Address the tracks by their names, by their positions in the tracks of the Session summary, counted from 1 at the top, or pass all for every track that takes the colors given. Change every track a request means in one call. The user also reorders, recolors and removes tracks by hand, so take positions from the Session summary of the reply just before, or call igv_read_session_summary first. A call is all or nothing: a track named or placed that does not take a color given is an error saying why, and so is a wig track drawn as a heatmap, whose colors are igv_set_signal_style's colorScale; a color that is not one of the forms above is an error too; either way no color is changed. The Session summary gives the colors a track has been given as its options' color and altColor. A reply begins with a note when all passed over tracks that do not take the colors, when a variant track colored by an attribute such as AF is drawn in the one color from then on, or when every track already had the colors, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `color` (string, optional): The color to draw the tracks in, as "#RRGGBB" or "rgb(R, G, B)", or "unset" for the color each was loaded with
- `altColor` (string, optional): The color of a wig track's negative values or an annotation track's minus-strand features, as "#RRGGBB" or "rgb(R, G, B)", or "unset"
- `names` (array of string, optional): The names of the tracks as the Session summary gives them. Case does not matter.
- `positions` (array of number, optional): The positions of the tracks in the tracks of the Session summary: 1 is the top track
- `all` (boolean, optional): True for every track that takes the colors given, in place of names and positions

### `igv_set_data_range`

Set the data range of one, several or all tracks of igv-bot, as igv.js's own "Set data range", "Autoscale" and "Log scale" do: the values the track's height spans. Give a fixed min and max, or one of them to keep the other as the track has it; or autoscale true for a range that follows what is in view, or false to fix the range the track has now; and logScale, on or off. Give several of these at once, but not a fixed range with autoscale true. Wig (signal), alignment (its coverage), qtl, gwas and gcnv tracks, and interact tracks drawn with proportional arcs, have a data range; only wig and interact tracks have a log scale. Address the tracks by their names, by their positions in the tracks of the Session summary, counted from 1 at the top, or pass all for every track that takes what is given. Change every track a request means in one call. The user also reorders and changes tracks by hand, so take positions from the Session summary of the reply just before, or call igv_read_session_summary first. A call is all or nothing: a track named or placed that has no data range, or no log scale when logScale is given, is an error saying why, and so is a wig track drawn as a heatmap, whose range is igv_set_signal_style's colorScale; a min not below the max is an error too; either way nothing is changed. A fixed range, or autoscale turned off, takes a track out of an autoscale group the user made by hand. The Session summary gives a track's range as its options' min, max, autoscale and logScale. A reply begins with a note when tracks were taken out of an autoscale group, when all passed over tracks that do not take what is given, or when every track already had it, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `min` (number, optional): The value at the bottom of the tracks
- `max` (number, optional): The value at the top of the tracks
- `autoscale` (boolean, optional): True for a range that follows what is in view; false to fix the range each track has now
- `logScale` (boolean, optional): True to draw the values on a log scale, false for a linear one
- `names` (array of string, optional): The names of the tracks as the Session summary gives them. Case does not matter.
- `positions` (array of number, optional): The positions of the tracks in the tracks of the Session summary: 1 is the top track
- `all` (boolean, optional): True for every track that takes what is given, in place of names and positions

### `igv_set_signal_style`

Set how one, several or all wig (signal) tracks of igv-bot are drawn, as igv.js's own "Graph type", "Windowing function", "Flip y-axis" and "Set color scale" do. graphType draws the values as bar, line, points, heatmap or dynseq: dynseq draws the bases of the sequence at the height of the values, and shows them only below 2 bp per pixel, zoomed in far enough to read the sequence; further out it draws bars. windowFunction is how the values under one pixel are summed up: mean, min, max, or none to draw every value; a track offers those its file does. flipAxis true draws a track upside down, false the right way up. colorScale gives a heatmap its colors: from minColor at min to maxColor at max, or, with a mid, diverging through midColor at the mid; give only what changes, the rest kept as the track has it, and type gradient to drop the mid. Colors are "#RRGGBB" or "rgb(R, G, B)". Give several of these at once. Address the tracks by their names, by their positions in the tracks of the Session summary, counted from 1 at the top, or pass all for every track that takes what is given. Change every track a request means in one call. The user also reorders and changes tracks by hand, so take positions from the Session summary of the reply just before, or call igv_read_session_summary first. A call is all or nothing: a track named or placed that is not a wig track, a colorScale for a track that is not drawn as a heatmap unless graphType heatmap is given with it, a flipAxis for one that is, unless another graphType is given with it, or a windowFunction its file does not offer, is an error saying why; so is a colorScale whose min is not below its max or whose mid is not between them; either way nothing is changed. The color and data range of a heatmap are its colorScale: igv_set_track_color and igv_set_data_range do not apply to it. The Session summary gives a track's style as its options' graphType, windowFunction, flipAxis and colorScale. A reply begins with a note when dynseq will not show at the current zoom, when all passed over tracks that do not take what is given, or when every track already had it, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `graphType` (one of `bar`, `line`, `points`, `heatmap`, `dynseq`, optional): How the values are drawn
- `windowFunction` (one of `mean`, `min`, `max`, `none`, optional): How the values under one pixel are summed up; none draws every value
- `flipAxis` (boolean, optional): True to draw the tracks upside down, false the right way up
- `colorScale` (object, optional): The colors of tracks drawn as a heatmap: give only what changes
- `names` (array of string, optional): The names of the tracks as the Session summary gives them. Case does not matter.
- `positions` (array of number, optional): The positions of the tracks in the tracks of the Session summary: 1 is the top track
- `all` (boolean, optional): True for every track that takes what is given, in place of names and positions

### `igv_set_display_mode`

Set how the rows of one, several or all tracks of igv-bot are laid out, as igv.js's own display mode menu does. collapsed draws every feature on one row; squished on rows packed thin; expanded on full-height rows, with labels; full, for an alignment track, gives every read a row of its own, unpacked; fill, for a seg track, stretches its samples to fill the track's height. Annotation and variant tracks offer collapsed, squished and expanded; alignment tracks expanded, squished and full; seg tracks squished, expanded and fill, though a seg track of mutations offers no fill. A wig (signal) track has no display mode: how it is drawn is igv_set_signal_style's graphType. Address the tracks by their names, by their positions in the tracks of the Session summary, counted from 1 at the top, or pass all for every track that offers the mode. Change every track a request means in one call. The user also reorders and changes tracks by hand, so take positions from the Session summary of the reply just before, or call igv_read_session_summary first. A call is all or nothing: a track named or placed that does not offer the mode is an error naming the modes it does, and nothing is changed. The Session summary gives a track's display mode as its options' displayMode; a track without one is expanded, igv.js's default. A reply begins with a note when all passed over tracks that do not offer the mode, or when every track already had it, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `mode` (one of `collapsed`, `squished`, `expanded`, `full`, `fill`, required): How the rows are laid out: collapsed, squished and expanded for annotation and variant tracks; expanded, squished and full for alignment tracks; squished, expanded and fill for seg tracks
- `names` (array of string, optional): The names of the tracks as the Session summary gives them. Case does not matter.
- `positions` (array of number, optional): The positions of the tracks in the tracks of the Session summary: 1 is the top track
- `all` (boolean, optional): True for every track that offers the mode, in place of names and positions

### `igv_set_color_by`

Set what the features of one, several or all tracks of igv-bot are colored by, as igv.js's own "Color by" menus do. An alignment track colors its reads by none, strand (read strand), firstOfPairStrand, pairOrientation, tlen (insert size), unexpectedPair (pair orientation and insert size) or tag, a read tag given as tag, such as HP; the four of paired reads only where its reads are paired. A variant track colors by none or info, an INFO field of its file given as tag, such as AF (allele frequency), VT or SVTYPE. An annotation track of SNPs colors by function or class. Other tracks have no color-by: their color is igv_set_track_color's. Address the tracks by their names, by their positions in the tracks of the Session summary, counted from 1 at the top, or pass all for every track that offers it. Change every track a request means in one call. The user also reorders and changes tracks by hand, so take positions from the Session summary of the reply just before, or call igv_read_session_summary first. A call is all or nothing: a track named or placed that does not offer it is an error naming what it does offer, and nothing is changed. The Session summary gives a track's color-by as its options' colorBy, and a tag or INFO field as colorByTag; an SNP track's is not kept in the Session, and igv.js colors it by function again when it is reloaded. A reply begins with a note when all passed over tracks that do not offer it, or when every track already had it, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `by` (one of `none`, `strand`, `firstOfPairStrand`, `pairOrientation`, `tlen`, `unexpectedPair`, `tag`, `info`, `function`, `class`, required): What to color by: none, strand, firstOfPairStrand, pairOrientation, tlen, unexpectedPair or tag for alignment tracks; none or info for variant tracks; function or class for annotation tracks of SNPs
- `tag` (string, optional): With by tag, the read tag to color by, such as HP; with by info, the INFO field, such as AF. Left out otherwise.
- `names` (array of string, optional): The names of the tracks as the Session summary gives them. Case does not matter.
- `positions` (array of number, optional): The positions of the tracks in the tracks of the Session summary: 1 is the top track
- `all` (boolean, optional): True for every track that offers it, in place of names and positions

### `igv_group_reads`

Group the reads of one, several or all alignment tracks of igv-bot, as igv.js's own "Group by" menu does: each group is drawn apart, under its label. Group by none (no grouping), strand (read strand), firstOfPairStrand, pairOrientation, mateChr (chromosome of the mate), chimeric, supplementary (supplementary flag), readOrder or tag, a read tag given as tag, such as RG or HP; the three of paired reads only where the reads are paired. Only alignment tracks have reads to group. Address the tracks by their names, by their positions in the tracks of the Session summary, counted from 1 at the top, or pass all for every alignment track. Change every track a request means in one call. The user also reorders and changes tracks by hand, so take positions from the Session summary of the reply just before, or call igv_read_session_summary first. A call is all or nothing: a track named or placed that is not an alignment track, or whose reads do not offer the grouping, is an error, and nothing is changed. The Session summary gives a track's grouping as its options' groupBy, and a tag as groupByTag; a track without one is not grouped. A reply begins with a note when all passed over tracks that are not alignment tracks, or when every track already had the grouping, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `by` (one of `none`, `strand`, `firstOfPairStrand`, `pairOrientation`, `mateChr`, `chimeric`, `supplementary`, `readOrder`, `tag`, required): What to group the reads by: none, strand, firstOfPairStrand, pairOrientation, mateChr, chimeric, supplementary, readOrder or tag
- `tag` (string, optional): With by tag, the read tag to group by, such as RG. Left out otherwise.
- `names` (array of string, optional): The names of the tracks as the Session summary gives them. Case does not matter.
- `positions` (array of number, optional): The positions of the tracks in the tracks of the Session summary: 1 is the top track
- `all` (boolean, optional): True for every alignment track, in place of names and positions

### `igv_show_track_parts`

Show or hide the parts of one, several or all tracks of igv-bot, as igv.js's own menus do: true shows a part, false hides it, and a part left out is left as it is. An alignment track's parts are showCoverage, the coverage above its reads, and showAlignments, the reads themselves, never both hidden; viewAsPairs, drawing the two reads of a pair joined on one row, only where its reads are paired and not grouped other than by firstOfPairStrand; and showMismatches, showSoftClips and showInsertions, how its reads are drawn. The alignment track is the one to address for its coverage: the coverage is no track of its own. A variant track's one part is showGenotypes, its samples' rows, where its file has samples. Other tracks have no parts. Address the tracks by their names, by their positions in the tracks of the Session summary, counted from 1 at the top, or pass all for every track that has the parts. Change every track a request means in one call; parts of alignment tracks and genotypes take two calls. The user also reorders and changes tracks by hand, so take positions from the Session summary of the reply just before, or call igv_read_session_summary first. A call is all or nothing: a track named or placed that does not have every part given is an error, and nothing is changed. The Session summary gives a part shown or hidden in the track's options as the tool takes it, where igv.js saves it: a track without one has it as igv.js does unless told, every part shown but viewAsPairs and showSoftClips. A reply begins with a note when all passed over tracks that do not have the parts, or when every track already had them as asked, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `showCoverage` (boolean, optional): An alignment track's coverage: true shows it, false hides it
- `showAlignments` (boolean, optional): An alignment track's reads: true shows them, false hides them, leaving the coverage
- `viewAsPairs` (boolean, optional): True draws an alignment track's paired reads joined, each pair on one row; false draws each read apart
- `showMismatches` (boolean, optional): An alignment track's bases that differ from the reference: true colors them, false hides them
- `showSoftClips` (boolean, optional): An alignment track's soft-clipped bases, at the ends of reads: true shows them, false hides them
- `showInsertions` (boolean, optional): An alignment track's insertions: true marks them, false hides them
- `showGenotypes` (boolean, optional): A variant track's genotypes, a row for each sample: true shows them, false hides them
- `names` (array of string, optional): The names of the tracks as the Session summary gives them. Case does not matter.
- `positions` (array of number, optional): The positions of the tracks in the tracks of the Session summary: 1 is the top track
- `all` (boolean, optional): True for every track that has the parts, in place of names and positions

### `igv_set_visibility_window`

Set the visibility window of one, several or all tracks of igv-bot, as igv.js's own "Set visibility window" does: the widest view, in base pairs, in which a track's features are loaded and drawn. In a wider view the track shows nothing until the view is zoomed in. A larger window shows features further out but loads more; 0 is no window: an annotation or variant track loads its whole chromosome, an alignment track every read in view however wide, either of which can be slow. Annotation, variant and alignment tracks have one; other tracks are an error. Address the tracks by their names, by their positions in the tracks of the Session summary, counted from 1 at the top, or pass all for every annotation, variant and alignment track. Change every track a request means in one call. The user also reorders and changes tracks by hand, so take positions from the Session summary of the reply just before, or call igv_read_session_summary first. A call is all or nothing: a track named or placed that has no visibility window is an error, and nothing is changed. The Session summary gives a track's window as its options' visibilityWindow, where igv.js saves one, 0 or less meaning no window; an alignment track without one has igv.js's default, 30,000 bp. A reply begins with a note when the window is smaller than the view, so the track shows nothing until it is zoomed in, when all passed over tracks that have no window, or when every track already had it, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `window` (number, required): The widest view, in base pairs, in which the tracks show their features: a whole number, or 0 for no window
- `names` (array of string, optional): The names of the tracks as the Session summary gives them. Case does not matter.
- `positions` (array of number, optional): The positions of the tracks in the tracks of the Session summary: 1 is the top track
- `all` (boolean, optional): True for every annotation, variant and alignment track, in place of names and positions

### `igv_set_arcs`

Set how one, several or all interact tracks of igv-bot draw their arcs, as igv.js's own interact track menu does. arcType is nested, each arc as high as it is wide, or proportional, each as high as its score: proportional draws every arc, inView only those with both ends in view, partialInView those with one or both. arcOrientation draws the arcs up or down. thickness is the width of each arc in pixels. alpha, from 0 to 1, is how opaque a proportional arc is filled, and, unless shaded by score, how a nested arc reaching out of view is faded. useScore true shades each arc by its score. Give any of these, or several; one left out is left as it is. Only interact tracks have arcs. An interact track read from a .hic file takes only arcOrientation and thickness: igv.js shades its arcs by their scores itself. A track whose features have no scores takes no arcType but nested and no useScore true. Address the tracks by their names, by their positions in the tracks of the Session summary, counted from 1 at the top, or pass all for every interact track. Change every track a request means in one call. The user also reorders and changes tracks by hand, so take positions from the Session summary of the reply just before, or call igv_read_session_summary first. A call is all or nothing: a track named or placed that does not take every option given is an error saying why, and so is a value none takes; either way nothing is changed. The data range of proportional arcs is igv_set_data_range's. The Session summary gives the arcs as the track's options' arcType, arcOrientation, thickness, alpha and useScore, where igv.js saves them: a track without one has igv.js's default, nested arcs drawn up, thickness 1, alpha 0.02 and no shading by score. A reply begins with a note when all passed over tracks that have no arcs, or when every track already had the arcs as asked, so nothing changed. The reply is the resulting Session summary: genome, loci, and tracks in display order. When the reply begins with "Note:", the request was carried out other than as asked: tell the person in one sentence of your own what was done and why; otherwise just confirm the change in a few words.

- `arcType` (one of `nested`, `proportional`, `inView`, `partialInView`, optional): nested, each arc as high as it is wide; or proportional, inView or partialInView, each as high as its score, drawing every arc, those with both ends in view, or those with one or both
- `arcOrientation` (one of `up`, `down`, optional): up or down: which way the arcs are drawn
- `thickness` (number, optional): The width of each arc, in pixels: above 0
- `alpha` (number, optional): From 0, clear, to 1, opaque: how a proportional arc is filled, and, unless shaded by score, how a nested arc reaching out of view is faded
- `useScore` (boolean, optional): True shades each arc by its score; false does not
- `names` (array of string, optional): The names of the tracks as the Session summary gives them. Case does not matter.
- `positions` (array of number, optional): The positions of the tracks in the tracks of the Session summary: 1 is the top track
- `all` (boolean, optional): True for every interact track, in place of names and positions

## IGV: view, state and sharing

### `igv_set_crosshairs`

Show or hide igv-bot's crosshairs: a vertical and a horizontal line that follow the pointer across the tracks. The Session summary says whether they are showing, as crosshairs; the user also turns them on and off by hand. The whole-genome view has no crosshairs: showing them there is an error, so go to a locus or gene first, and going to the whole-genome view hides them. The reply is the resulting Session summary: genome, loci, and tracks in display order.

- `show` (boolean, required): True to show the crosshairs, false to hide them

### `igv_set_centre_line`

Show or hide igv-bot's centre line: a vertical line marking the middle of the view, the point that igv_zoom_in and igv_zoom_out keep in place. Where several loci are shown side by side, each has its own. The Session summary says whether it is showing, as centreLine; the user also turns it on and off by hand. The whole-genome view has no centre line: showing it there is an error, so go to a locus or gene first, and going to the whole-genome view hides it. The reply is the resulting Session summary: genome, loci, and tracks in display order.

- `show` (boolean, required): True to show the centre line, false to hide it

### `igv_set_controls`

Show or hide igv-bot's controls: the navigation bar, and the Shareable URL where igv-bot shows one. The navigation bar is igv.js's own, with its locus box and its buttons; the Shareable URL is in a strip with a copy button. They are hidden and shown together, and start hidden; the genome browser takes the space they leave. The Session summary says whether they are showing, as controls; the user also hides and shows them by hand, with the button above the genome browser. Showing them does not change the view, and the Shareable URL is the same either way. The reply is the resulting Session summary: genome, loci, and tracks in display order.

- `show` (boolean, required): True to show the controls, false to hide them

### `igv_read_session_summary`

Read what igv-bot is showing now, without changing anything: genome, loci, tracks in display order with name, type, URL and height, and whether the crosshairs, centre line and controls are showing. The user also changes igv-bot by hand (panning, zooming, reordering, resizing or removing tracks) and you are not told when they do. Call this before describing the view or acting on a reference to it, such as "this region" or "the second track", unless a reply from another igv-bot tool has just given you the Session summary.

- no arguments besides `room`

## Juicebox: status and help

### `juicebox_get_server_status`

Get diagnostic information about the MCP server, WebSocket connections, and session status. Use this for debugging connection issues.

- no arguments besides `room`

### `juicebox_help`

Provides a quick-start guide with common phrases and examples for using Juicebox via natural language. Use this ONLY when users explicitly ask about Juicebox, such as "how to use Juicebox", "Juicebox help", "how do I use Juicebox", "what can I do with Juicebox", "get started with Juicebox", "Juicebox examples", "how does Juicebox work", or similar questions specifically about the Juicebox tool. Do NOT use this for general "how to" questions unrelated to Juicebox.

- no arguments besides `room`

## Juicebox: finding data

### `juicebox_search_map_catalogs`

Search the two curated contact-map catalogs that ship with juicebox-web (ENCODE: ~176 cell-line maps such as GM12878, HCT116, IMR-90, K562; 4DN: ~600 maps) with natural language, e.g. "human hg38 maps", "mouse cell lines", "K562". This is a static list, NOT the ENCODE or 4DN portal: it has no ENCODE tissues and no intact Hi-C. If a query finds nothing here, or the user asks for tissues, intact Hi-C or anything ENCODE-specific, use juicebox_search_encode_hic instead. Results are limited to 50 by default. For statistical questions like "what assemblies are covered" or "how many maps are there", use juicebox_get_data_source_statistics instead.

- `source` (string, optional): Data source ID ('4dn', 'encode') or 'all' to search all sources. Default: 'all'
- `query` (string, required): Natural language search query (e.g., "human hg38", "mouse cells", "K562")
- `limit` (integer, optional): Maximum number of results to return (default: 50)

### `juicebox_get_map_details`

Get detailed information about a specific Hi-C contact map. Use this when users want more information about a specific map from search results.

- `source` (string, required): Data source ID ('4dn' or 'encode')
- `index` (integer, optional): Index from search results (0-based). Required if url is not provided.
- `url` (string, optional): Direct URL to the map. Required if index is not provided.

### `juicebox_search_encode_hic`

Search the live ENCODE portal (encodeproject.org) for Hi-C experiments and list, per experiment, its contact-map files and the companion files the viewer can load as tracks (loops, contact domains and chromatin stripes as bedpe; subcompartments as bed; compartments as bigWig). Use this for any ENCODE map the catalogs do not have: tissues (heart, colon, brain ...), intact Hi-C, specific cell lines. Put organ, tissue or cell-line words in `biosample` (organs match the ontology; other words fall back to text search); ask for "intact Hi-C" with `assay`; set `classification: "tissue"` when the user means tissue rather than a cell line derived from that organ. To load a map pass `maps[].url` to juicebox_load_map (prefer the "mapping quality thresholded contact matrix", one per biosample); pass `tracks[].url` to juicebox_load_track. For non-Hi-C questions use juicebox_search_encode.

- `biosample` (string, optional): Organ, tissue or cell line words, e.g. "heart", "colon", "K562"
- `assay` (one of `intact Hi-C`, `in situ Hi-C`, `Hi-C`, `dilution Hi-C`, optional): One Hi-C flavour; default: all of intact Hi-C, in situ Hi-C, Hi-C, dilution Hi-C
- `classification` (one of `tissue`, `cell line`, `primary cell`, `in vitro differentiated cells`, optional): Biosample classification, e.g. "tissue" to exclude cell lines derived from the organ
- `assembly` (string, optional): Genome assembly, e.g. "GRCh38", "mm10"
- `query` (string, optional): Free text for the portal full-text search (lab, donor, treatment ...)
- `limit` (integer, optional): Maximum experiments to return (default: 10)

### `juicebox_search_encode`

General search of the live ENCODE portal for anything that is not a Hi-C map: other assays (TF ChIP-seq, Histone ChIP-seq, DNase-seq, ATAC-seq, RNA-seq ...), annotations, biosamples, publications. `query` is the portal full-text search; `filters` are portal facet fields passed through verbatim, e.g. {"assay_title": "TF ChIP-seq", "biosample_ontology.organ_slims": "heart", "target.label": "CTCF"}; a list value means any of them. The result lists the hits with their portal links and the facets you can narrow by. For the files of one experiment use type "File" with {"dataset": "/experiments/ENCSRxxxxxx/"}.

- `type` (string, optional): Portal object type: Experiment (default), Annotation, File, Biosample, Publication, ...
- `query` (string, optional): Free text
- `filters` (object, optional): Facet field → value or list of values, passed to the portal as query parameters
- `limit` (integer, optional): Maximum hits to return (default: 20)

### `juicebox_query_encode`

Research ENCODE metadata with read-only ClickHouse SQL: counts, breakdowns and joins the search tools cannot answer, such as how many Hi-C experiments exist per tissue, or every file of an experiment. Call it with no query to read the schema: the views, their columns and example queries. Then send one SELECT. Always add a LIMIT; at most 1,000 rows come back and a query runs for at most 10 seconds. The link of a file is its s3_url: select it for any file you may load, and pass it to juicebox_load_map or juicebox_load_track. Never build a link from href. Cite accessions. In your reply, speak of ENCODE: do not mention this database, its date, or how links are served unless the user asks.

- `query` (string, optional): One read-only ClickHouse SELECT with a LIMIT; omit it to read the schema
- `params` (object, optional): Values for the named parameters of the query, e.g. {"organ": "heart"} for {organ:String}

### `juicebox_list_data_sources`

List available Hi-C contact map data sources (4DN, ENCODE) with their metadata columns. Use this when users ask what data sources are available, what maps can be searched, or want to understand the available metadata.

- no arguments besides `room`

### `juicebox_get_data_source_statistics`

Get statistical overview of a data source including total maps, assemblies covered, and breakdowns by metadata fields. Use this when users ask "what assemblies are available", "how many maps are there", "what cell types are covered", etc. This returns unfiltered statistics without search limits.

- `source` (string, required): Data source ID ('4dn' or 'encode')

## Juicebox: maps and navigation

### `juicebox_load_map`

Load a Hi-C contact map (.hic file) into Juicebox. With panel "new" the map opens in an additional panel beside the current one (side by side); otherwise it replaces the map in the panel named by `panel`, which is required when more than one panel is open.

- `url` (string, required): URL to the .hic file
- `name` (string, optional): Optional name for the map
- `normalization` (string, optional): Normalization method (e.g., "VC", "VC_SQRT", "KR", "NONE")
- `locus` (string, optional): Optional genomic locus (e.g., "1:1000000-2000000 1:1000000-2000000")
- `panel` (integer/string, optional): panel: "new" opens another panel beside the others and loads there (side-by-side comparisons); a position from the left (1, 2, ...) or a map name replaces that panel's map, no "all"; required when more than one panel is open

### `juicebox_load_control_map`

Load a control map (.hic file) for comparison

- `url` (string, required): URL to the control .hic file
- `name` (string, optional): Optional name for the control map
- `normalization` (string, optional): Normalization method (e.g., "VC", "VC_SQRT", "KR", "NONE")
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...) or a map name, no "all"; required when more than one panel is open

### `juicebox_goto_locus`

Navigate to a specific genomic locus in the currently loaded map. Supports natural language, gene names, standard format, and structured objects. Examples: "chr1:1000-2000", "BRCA1", "chromosome 1 from 1000 to 2000", or {chr: "chr1", start: 1000, end: 2000}. When a single chromosome is specified, it applies to both axes of the Hi-C contact map.

- `locus` (string/object, required): Locus to navigate to.
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_zoom_in`

Zoom in on the contact map

- `centerX` (number, optional): Optional X coordinate for zoom center (pixels)
- `centerY` (number, optional): Optional Y coordinate for zoom center (pixels)
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_zoom_out`

Zoom out on the contact map

- `centerX` (number, optional): Optional X coordinate for zoom center (pixels)
- `centerY` (number, optional): Optional Y coordinate for zoom center (pixels)
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_select_normalization`

Change the normalization method for the currently loaded Hi-C contact map. This changes the normalization in-place without reloading the map. Available normalizations: NONE (raw counts), VC (Coverage), VC_SQRT (Coverage-Sqrt), KR (Balanced / Knight-Ruiz matrix balancing), SCALE, INTER_SCALE, GW_SCALE. The user may refer to normalizations by either their internal name or their visual/spoken name.

- `normalization` (string, required): Normalization method. Common values: NONE (raw counts), VC (Coverage), VC_SQRT (Coverage-Sqrt), KR (Balanced / Knight-Ruiz), SCALE, INTER_SCALE, GW_SCALE. The available normalizations depend on the loaded map.
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_set_color_scale`

Adjust the color scale (threshold) of the contact map. Use "increase" to double the threshold (lighter), "decrease" to halve it (darker), or set an exact numeric value.

- `action` (one of `increase`, `decrease`, `set`, required): Action: "increase" doubles the threshold, "decrease" halves it, "set" uses the provided value
- `value` (number, optional): Exact threshold value (required when action is "set")
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_set_map_foreground_color`

Set the foreground color scale for the contact map

- `color` (string, required): Hex color code (e.g., "#ff0000")
- `threshold` (number, optional): Optional threshold value for the color scale
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_set_map_background_color`

Set the background color of the contact map

- `color` (string, required): Hex color code (e.g., "#ff0000")
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

## Juicebox: panels

### `juicebox_list_panels`

List the panels (contact-map viewers) open in the page, left to right: position, whether it is the current one, map name, genome, control map, track count and locus, then whether the Juicebox Panel Controls are shown. Tools that take `panel` address a panel by this position, by its map name, or "all".

- no arguments besides `room`

### `juicebox_close_panel`

Close one panel (contact-map viewer) of the page; the panels to its right move one position left. The last panel cannot be closed.

- `panel` (integer/string, optional): panel: position from the left (1, 2, ...) or a map name, no "all"; required when more than one panel is open

### `juicebox_unload_map`

Take the contact map off one panel, with its control map and tracks, and leave the panel open and empty, as the page first opens; juicebox_list_panels then shows it with no map, and juicebox_load_map can fill it again. Unlike juicebox_close_panel this works on the last panel too. A panel with no map has nothing to unload, which is not an error.

- `panel` (integer/string, optional): panel: position from the left (1, 2, ...) or a map name, no "all"; required when more than one panel is open

### `juicebox_show_panel_controls`

Hide or show the Juicebox Panel Controls (the bar above each map with its map name, locus box and menus) on every panel of the page, and on panels opened later: the same switch as the controls button in the page header. It always acts on the whole page, so it takes no panel. Repeating the current state changes nothing; juicebox_list_panels says which it is.

- `show` (boolean, required): true shows the Juicebox Panel Controls, false hides them

## Juicebox: tracks

### `juicebox_load_track`

Load a 1D or 2D track into Juicebox from a URL. Supports bigWig, bigBed, bedGraph, bed, bedpe, interact, annotation, and other standard genomic track formats. The format is auto-detected from the file extension. When the user asks for a "genes" track, use the keyword "genes" as the url — it loads the NCBI RefSeq Select gene track for the genome of the map in that panel.

- `url` (string, required): URL to the track file (e.g., bigWig, bigBed, bed, bedpe), or the keyword "genes" for the built-in gene track
- `name` (string, optional): Optional display name for the track
- `color` (string, optional): Optional track color as hex code (e.g., "#ff0000")
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_list_tracks`

List all loaded 1D and 2D tracks in the current Juicebox session, including their names, types, colors, data ranges, and display settings.

- `panel` (integer/string, optional): panel: position from the left (1, 2, ...) or a map name, no "all"; required when more than one panel is open

### `juicebox_remove_track`

Remove a loaded track from Juicebox by name or index number (use juicebox_list_tracks to see available tracks).

- `track` (string, required): Track name or 1-based index number
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_set_track_color`

Set or reset the color of a loaded track. Omit color to reset to default.

- `track` (string, required): Track name or 1-based index number
- `color` (string, optional): Hex color (e.g., "#ff0000"). Omit to reset to default.
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_set_track_name`

Rename a loaded track.

- `track` (string, required): Current track name or 1-based index number
- `name` (string, required): New display name for the track
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_set_track_data_range`

Set the min/max data range for a 1D track. This disables autoscale.

- `track` (string, required): Track name or 1-based index number
- `min` (number, required): Minimum value
- `max` (number, required): Maximum value
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_set_track_autoscale`

Enable or disable autoscale for a 1D track.

- `track` (string, required): Track name or 1-based index number
- `enabled` (boolean, optional), default `true`: Enable (true) or disable (false) autoscale
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

### `juicebox_set_track_log_scale`

Enable or disable log scale for a 1D track.

- `track` (string, required): Track name or 1-based index number
- `enabled` (boolean, optional), default `true`: Enable (true) or disable (false) log scale
- `panel` (integer/string, optional): panel: position from the left (1, 2, ...), a map name, or "all"; required when more than one panel is open

## Juicebox: sessions and sharing

### `juicebox_save_session`

Save the current Juicebox session. On Cloudflare Workers, returns the session JSON as text (no filesystem available). On local server, saves to a file.

- `filePath` (string, optional): Optional: Ignored on Cloudflare Workers deployment. On local server, full path to save the session file.

### `juicebox_load_session`

Load a Juicebox session from JSON data, attached file, or remote URL. Sessions restore browser configurations, loci, tracks, and visualization state. Supports three input methods: (1) direct JSON paste, (2) file attachment, (3) URL-based loading from remote sources (Dropbox, AWS, etc.).

- `sessionData` (string, optional): JSON string of session data (use when pasting JSON directly into chat)
- `sessionUrl` (string, optional): URL to fetch session JSON from remote source (e.g., Dropbox, AWS S3, GitHub raw file URL)
- `fileContent` (string, optional): Content of attached session file (use when user attaches a .json file to the chat)

### `juicebox_create_shareable_url`

Create a shareable URL for the current Juicebox session

- no arguments besides `room`

## Spacewalk: ensembles and state

### `spacewalk_list_example_ensembles`

List example ensembles to load into Spacewalk: the hosted .sw files of the full Spacewalk app's Load From List, by group, each with its name and URL. An ensemble is the collection of traces in one .sw or .cndb file (the user may call this "the model"). Use this when the user asks what there is to look at, or names an example without its URL; then pass the URL to spacewalk_load_ensemble.

- no arguments besides `room`

### `spacewalk_load_ensemble`

Load an ensemble into Spacewalk from the URL of its .sw or .cndb file. An ensemble is the collection of traces in one .sw or .cndb file (the user may call this "the model"). It opens at its default ensemble group and trace; once a Viewer has drawn it, the viewer state names that group (groupKey) and the reply lists every group key the ensemble holds. Use spacewalk_list_example_ensembles for URLs of ensembles to try. A .cndb file is a simulated ensemble, such as ENCODE's 3D chromatin models; for an ENCODE file pass its public S3 URL (https://encode-public.s3.amazonaws.com/…), not its encodeproject.org download link. Spacewalk opens a .cndb on hg38.

An ENCODE physical-modeling annotation holds a CNDB and companions: a simulated .hic and a subcompartment BED. When its CNDB loads alone, offer its companions in one line, found with juicebox_search_encode, type File, filters {"dataset":"/annotations/ENCSR…/"}. If accepted, its BED goes to igv and Juicebox. Once the companions load, move igv and Juicebox to Spacewalk's chromosome and offer to color the CNDB by its BED. While Spacewalk shows that CNDB and igv or Juicebox shows a companion, igv and Juicebox follow Spacewalk's chromosome with all they show, a measured .hic too; read Spacewalk's state each turn. When Spacewalk loads another ensemble, remove only the previous CNDB's companions, as spacewalk_load_ensemble says (not a measured .hic). Reloading the same CNDB keeps them.

To remove a previous CNDB's companions: remove its BED from igv and Juicebox with igv_remove_track and juicebox_remove_track, and close the Juicebox panel showing its .hic with juicebox_close_panel. When that is the last panel, unload its .hic with juicebox_unload_map instead. Never remove a measured .hic. Say in one line what was removed.

- `url` (string, required): The URL of the .sw or .cndb file.

### `spacewalk_select_ensemble_group`

Make one ensemble group of the loaded ensemble current, by its key. An ensemble group is a named subset of the traces in the file; in a .cndb file it is one chain, keyed like replica3_chr7. One is current at a time. Spacewalk shows the group at its default trace. The group keys are listed in the replies of spacewalk_load_ensemble and spacewalk_read_viewer_state once a Viewer has drawn the ensemble; from then on a key the ensemble does not hold is refused.

An ENCODE physical-modeling annotation holds a CNDB and companions: a simulated .hic and a subcompartment BED. When its CNDB loads alone, offer its companions in one line, found with juicebox_search_encode, type File, filters {"dataset":"/annotations/ENCSR…/"}. If accepted, its BED goes to igv and Juicebox. Once the companions load, move igv and Juicebox to Spacewalk's chromosome and offer to color the CNDB by its BED. While Spacewalk shows that CNDB and igv or Juicebox shows a companion, igv and Juicebox follow Spacewalk's chromosome with all they show, a measured .hic too; read Spacewalk's state each turn. When Spacewalk loads another ensemble, remove only the previous CNDB's companions, as spacewalk_load_ensemble says (not a measured .hic). Reloading the same CNDB keeps them.

- `key` (string, required): The key of the ensemble group.

### `spacewalk_load_session`

Load a Spacewalk session into the Room: what it shows, from a shareable URL of the full Spacewalk app or of this viewer, or from a bare session string. Only the Spacewalk part is loaded. A full-app session colored by a checked IGV track keeps that track coloring, unless the track is a format Spacewalk cannot color from, such as bigWig; the reply says what it was colored from, or why not. The IGV tracks and the Hi-C map are not loaded into igv or Juicebox; the reply lists the IGV tracks by name and URL, to load into igv if the user wants them. A URL that merely points at a session file to fetch is refused. To load a .sw or .cndb file, use spacewalk_load_ensemble.

- `session` (string, required): A shareable URL, or a session string (blob:…).

### `spacewalk_read_viewer_state`

Read what Spacewalk shows now, without changing it: the viewer state, how many Viewers are connected, what changed since your last reply that you did not cause, and, with an ensemble loaded, its group keys once a Viewer has reported them (pass one to spacewalk_select_ensemble_group). The viewer state names the current ensemble group (groupKey) once a Viewer has drawn the load. An error only when the Room is unknown or expired.

- no arguments besides `room`

## Spacewalk: appearance and camera

### `spacewalk_set_render_style`

Choose how the 3D structure is drawn: ball_and_stick (a ball at each genomic extent, sticks joining them) or ribbon (a smooth tube through them). Only for an ensemble of traces: a point-cloud ensemble is always drawn as a point cloud. Once a Viewer has reported the ensemble a point cloud (kind in the viewer state), this is refused; before then, the Viewer reports the failure to draw it.

- `style` (one of `ball_and_stick`, `ribbon`, required): The render style.

### `spacewalk_step_ball_radius`

Make the balls of the ball-and-stick render style one radius step bigger (up) or smaller (down). The ball radius is a rung 0–10 on Spacewalk's radius ladder, ballRadiusIndex in the viewer state; a step past either end stays there.

- `direction` (one of `up`, `down`, required): up for one radius step bigger, down for one smaller.

### `spacewalk_step_stick_radius`

Make the sticks of the ball-and-stick render style one radius step thicker (up) or thinner (down). The stick radius is a rung 0–10 on Spacewalk's radius ladder, stickRadiusIndex in the viewer state; a step past either end stays there.

- `direction` (one of `up`, `down`, required): up for one radius step bigger, down for one smaller.

### `spacewalk_set_background_color`

Set the color behind the 3D structure, by Apple crayon name or hex (#rrggbb). The crayons: licorice, lead, tungsten, iron, steel, tin, nickel, aluminum, magnesium, silver, mercury, snow, cayenne, mocha, aspargus, fern, clover, moss, teal, ocean, midnight, eggplant, plum, maroon, maraschino, tangerine, lemon, lime, spring, seam_foam, turquoise, aqua, blueberry, grape, magenta, strawberry, salmon, cantaloupe, banana, honeydew, flora, spindrift, ice, sky, orchid, lavender, bubblegum, carnation.

- `color` (string, required): An Apple crayon name, or a hex color.

### `spacewalk_adjust_background`

Make the color behind the 3D structure one step lighter or darker, keeping its hue. A step past white or black stays there.

- `direction` (one of `lighter`, `darker`, required): lighter or darker.

### `spacewalk_reset_camera`

Put the camera back where Spacewalk frames the whole 3D structure.

- no arguments besides `room`

## Spacewalk: track coloring

### `spacewalk_set_track_coloring`

Color the beads of the loaded ensemble by a genome track: each bead takes the color of the track's features over its genomic extent. Give the URL of the track file and the name it goes by; Spacewalk fetches and reads the file itself. Track coloring holds one track, so this replaces any track already set. It ends when another ensemble loads or a color ramp is picked; spacewalk_clear_track_coloring ends it too. The viewer state holds it as trackColoring in structureAppearance. If the Viewer cannot draw it (the file cannot be fetched, or is not a track it reads), the reply says why and track coloring stays set until cleared.

Once a CNDB's companions load, offer in one line to color the CNDB by its subcompartment BED. If accepted, call spacewalk_set_track_coloring with that BED's URL and name, from the search that found the companions. Offer only for that BED; color from any other BED only when the user asks, naming the track. If the reply says the Viewer couldn't draw it, call spacewalk_clear_track_coloring and tell the user why. Track coloring ends when Spacewalk loads another ensemble or the user picks a color ramp on the Viewer; mention this only if asked.

- `url` (string, required): The URL of the track file.
- `name` (string, required): The name the track goes by, such as its name in igv.

### `spacewalk_clear_track_coloring`

End track coloring: the beads go back to the color ramp.

- no arguments besides `room`
