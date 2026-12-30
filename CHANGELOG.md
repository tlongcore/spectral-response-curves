# Changes

## 2.0 (December 2026)
- 170 curves added: 108 marine, 14 freshwater, 48 terrestrial. 167 of them are used in analysis.
- 3 sea turtle curves digitized again from their sources; 2 curves removed (*Dermochelys coriacea*, labeled adult in version 1.0 but measured on hatchlings in the study already represented; and the first of two curves under *Mus musculus*, which matched a pigment template, not a measured response).
- Version 1.0 treated values read from logarithmic charts as linear. Version 2.0 still stores them as plotted, but `source_axis` and `log_span_decades` now allow conversion to linear, and the summary curves are linear.
- Curves from linear charts are rescaled as a ratio to the maximum where version 1.0 had set their lowest point to 0.
- Peaks set to exactly 1, curves digitized again where the version 1.0 values strayed from the source figure, and the 700 to 750 nm end set by a documented rule.
- 9 curves renamed, and taxonomy and test-condition labels re-checked and corrected (for example, *Panorpa cognata* moved from Diptera to Mecoptera, Panorpidae).
- Rows run from 300 to 750 nm; version 1.0 had rows to 780 nm, with values ending at 700 nm for nearly all curves.
- New files: `CurveMetadata.csv`, `SummaryCurves.csv`, `SummaryCurveMembers.csv`.

## 1.0 (October 2023)
- 184 curves under 183 names (*Mus musculus* held two), published with Longcore (2023).
