# OpenReplicase Data

Activity and copyability data for Eterna and AI designs of the 71-89 RNA polymerase ribozyme.

- `Data/OpenReplicase_pilot_data.v1.0.0.csv` — pilot round, 960 designs, activity and copyability.
- `Data/OpenReplicase_round1_data.v1.0.0.csv` — Round 1, 10,000 designs, activity only.

Both files carry `eterna_id`. Join on it, not on sequence. Round-1 copyability was measured in a
separate library and is not in this release.

## `OpenReplicase_pilot_data.v1.0.0.csv`

960 rows, one per design, listed in column order.

| column | type | meaning |
|---|---|---|
| `eterna_id` | string | Eterna design id; the join key to the Round-1 file |
| `author` | string | the designer |
| `sequence_name` | string | the designer's name for the design |
| `description` | string | the designer's rationale, where given (684 of 960) |
| `sequence` | string | the 213-nt sequence that was measured |
| `cohort` | string | `eterna` (920) or `struct2seq` (40) |
| `mutations_vs_wt_core152` | integer | mutations from the parent over design positions 9-160. Comparable across both files |
| `c37_mutated` | 0/1 | the C37 position is mutated (231 designs) |
| `ribozyme_activity_score` | float 0-100 | activity: primer extension by the design acting as the polymerase. `clip(100 * mean(frac_ext_1hr, frac_ext_5hr) / 0.25, 0, 100)` |
| `active` | 0/1 | `ribozyme_activity_score >= 6.0949` (135 designs) |
| `copyability_score` | float 0-100 | copyability: how well the parent ribozyme copies the design, with the design acting as the template. Measured on separately synthesised 30-nt windows, not on the intact 213-nt molecule. `100 * mean over the 31 windows of min(max(window_f, 0) / 0.25, 1)` |
| `copyability_sn` | float | signal-to-noise of the copyability measurement |
| `eterna_score` | float 0-100 | `(activity + copyability) / 2`, the score players competed on |
| `train_test_split` | string | `train` (716) or `test` (244) |
| `cluster_id` | integer | Eterna design family, 223 in total. The two splits share no family |
| `frac_ext_0hr`, `frac_ext_1hr`, `frac_ext_5hr`, `frac_ext_48hr` | float 0-1 | fraction of reads extended at each timepoint, unclipped. The 0 h timepoint is not an activity-free control at this sequencing depth |
| `reads_0hr`, `reads_1hr`, `reads_5hr`, `reads_48hr` | integer | reads behind each timepoint |
| `window_f_0001` … `window_f_0031` | float | copied fraction for each of 31 tiled 30-nt windows at stride 5. Window *i* spans positions `1+5(i-1)` to `30+5(i-1)`; positions 181-213 fall outside every window |
| `window_sn_0001` … `window_sn_0031` | float | signal-to-noise per window. Blank means undefined, not zero |

The fraction and window columns are rounded to four decimals. Recomputing
`ribozyme_activity_score` from them lands within 0.02, and `copyability_score` within 0.006. One
design lands on the wrong side of the activity gate that way, so use the published score and
`active` columns.

## `OpenReplicase_round1_data.v1.0.0.csv`

10,000 rows, one per library member, listed in column order. A row is a library member, not a
sequence: the 10,000 rows cover 9,638 distinct sequences.

| column | type | meaning |
|---|---|---|
| `design_id` | string | Round-1 design id, `m00000`-`m09999` |
| `cohort` | string | `players` (4,749); the eight method sublibraries `Agentic` / `gRNAde` / `PKProbDesign` / `RAG-IF` / `Ribovolve` / `SamplingDesign` / `Struct2SeQ` / `rational` (494 each); `pilot` carried forward (1,000); `M2` single mutants (160); `MMR_mut1` / `MMR_mut2` / `MMR_rescue` (41 each); `WT` controls (16) |
| `author` | string | the designer for `players`, the method author for the sublibraries, and a provenance label for the rest (`Eterna pilot round`, `71-89 wild type`, `71-89 mutant series`). For a carried-forward design, join on `eterna_id` to get the designer |
| `sequence_name` | string | the designer's name for the design. The 40 `rhodesign` names end in `mutations=N`, which disagrees with the measured distance for 36 of them; use the distance columns |
| `sequence` | string | the 160-nt design. The library varied positions 9-160, and 14 designs also carry a mutation in positions 1-8 |
| `eterna_id` | string | the pilot design this row carries forward. Filled for 960 of the 1,000 `pilot` rows, empty otherwise |
| `mutations_vs_wt_core152` | integer | mutations from the parent over design positions 9-160. Agrees with the pilot file on all 960 designs measured in both rounds |
| `hamming_to_wt` | integer | mutations from the parent over all 160 published positions |
| `eligible` | 0/1 | 8,717 designs, excluding the carried-forward pilot round and the mutant series. To rank designs, take `eligible == 1` with a non-empty score: 8,682 rows, 2,259 active |
| `ribozyme_activity_score` | float 0-100 | activity: each barcode x timepoint cell is `clip(100 * n_ext20 / n_assigned / 0.05, 0, 100)`. The score is the mean of those cells over 1 h and 5 h. Each cell is clipped first, then averaged |
| `active` | 0/1 | `ribozyme_activity_score >= 20` (2,471 designs, 2,259 of them `eligible`) |
| `frac_ext_0hr`, `frac_ext_1hr`, `frac_ext_5hr`, `frac_ext_48hr` | float 0-1 | fraction of reads extended at each timepoint, pooled over barcodes. The 0 h timepoint is not an activity-free control at this sequencing depth |
| `reads_0hr`, `reads_1hr`, `reads_5hr`, `reads_48hr` | integer | reads behind each timepoint |
| `n_cells` | integer | barcode x timepoint cells with `n_assigned >= 10`, between 2 and 8 |
| `n_assigned_bc0_0hr` … `n_assigned_bc3_48hr` | integer | junction-spanning reads in each of the 4 barcodes x 4 timepoints |
| `n_ext20_bc0_0hr` … `n_ext20_bc3_48hr` | integer | of those reads, the ones reaching 20 nt into the template |

35 designs have no qualifying barcode at both 1 h and 5 h; their `ribozyme_activity_score`, `active`
and `n_cells` are empty. For the rest, the score and `n_cells` recompute from the `n_assigned` and
`n_ext20` columns to within 1e-12.

## Release notes

### v1.0.0

Initial release.

## Credits

Rhiju Das and Vivian Wu.

## License

Apache-2.0. See `LICENSE`.
