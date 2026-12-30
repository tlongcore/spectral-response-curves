# spectral-response-curves

A database of visual spectral response curves for wildlife species, derived from electroretinograms and other electrophysiological recordings, optical measurements, and behavioral studies.

**Version 2.0** (December 2026), https://doi.org/10.5281/zenodo.25805022. Version 1.0 (October 2023, tag `1.0`), https://doi.org/10.5281/zenodo.8432683, accompanied:

Longcore, Travis. 2023. A Compendium of Photopigment Peak Sensitivities and Visual Spectral Response Curves of Terrestrial Wildlife to Guide Design of Outdoor Nighttime Lighting. Basic and Applied Ecology 73:40–50. https://doi.org/10.1016/j.baae.2023.09.002

## What changed
Version 2.0 contains 352 curves, compared with 184 in version 1.0 (183 names; *Mus musculus* held two): 170 were added, most of them for marine and freshwater species, 3 sea turtle curves were digitized again, and 2 were removed. Many version 1.0 curves were also corrected or renamed. Rows now run from 300 to 750 nm (version 1.0 had rows to 780 nm, with values ending at 700 nm for nearly all curves). See `CHANGELOG.md`, and the columns `change_since_version_1` and `largest_difference_from_version_1` in `CurveMetadata.csv`.

## Files
| File | Contents |
|---|---|
| `SpectralResponseCurves.txt` | All curves, 1 nm, long format, same columns as version 1.0. Each curve has a peak of 1. |
| `CurveMetadata.csv` | One row per curve: taxonomy, species, habitat, whether the curve is used in analysis and why not, response basis, source axis, span, long-wave end, source, change since version 1.0. |
| `SummaryCurves.csv` | Summary curves for all wildlife and each phylum, class, order and family, by habitat and adaptation state, on an energy basis and as published. |
| `SummaryCurveMembers.csv` | Species and curves behind each summary curve. |
| `AppendixA.pdf` | Sources of the version 1.0 curves. Curves added in version 2.0 have a short citation in the `source` column of `CurveMetadata.csv`. |

## Before using the curves
- **Logarithmic axes.** As in version 1.0, a curve published on a logarithmic axis is stored as plotted (0 to 1 along the axis). For linear relative sensitivity, use `10 ** ((value - 1) * log_span_decades)` where `source_axis` is `log`, and set the result to 0 where the stored value is 0. The summary curves are already linear.
- **Photon or energy units.** `response_basis` gives the basis of each curve. It is assumed to be photon-based where `basis_evidence` is `assumed`. To combine a photon-based curve with a lamp spectrum in power units, multiply by wavelength and scale to a peak of 1.
- **Curves not used in my analysis.** 21 curves are kept but flagged `no` (single-cell or optical measures, chromatic adaptation, duplicates, human reference curves).
- **700 to 750 nm.** Where the data end sooner, `long_wave_end` says whether the end was set to zero or inferred from a visual pigment template (Govardovskii et al. 2000).

## Construction of summary curves
Curves of one species are averaged, then the species of each genus, then the genera of the group, and each average is scaled to a peak of 1. A genus with many measured species therefore counts once. Averages move one wavelength step at a time and use the members that have values at both wavelengths. Toward short wavelengths, a summary curve stops where fewer than five species have values (or fewer than all species, for groups smaller than five) and is tapered to zero over the next 20 nm. Zeros below that point mean no data, not zero sensitivity. Groups of one or two species are included and should not be generalized.

## File notes
Blank sensitivity cells mean not measured. `SpectralResponseCurves.txt` and `CurveMetadata.csv` are UTF-8 with a byte order mark. In `SummaryCurves.csv`, `basis` is `energy` (per unit radiant power) or `published` (units of the source, mostly per photon).

## License
CC BY-NC 4.0, as version 1.0. Please cite Longcore (2023) and this version:

Longcore, T. 2026. tlongcore/spectral-response-curves: Version 2.0 [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25805022
