<a className="gh-badge" href="https://datahub.io/core/harmonized-system"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Human hair has its own customs code, and so does monkey meat. The Harmonized System has 5,612 six-digit product codes in 1,228 headings, 96 chapters and 21 sections; chemicals (923 codes), machinery and electrical equipment (834) and textiles (797) take almost half of them, arms and ammunition only 18. Every HS 2022 code with its parent, level and description, in UN Comtrade's plain wording.

## Data

Official data is "HS Nomenclature", enclosed in PDF files on the [WCO website](http://www.wcoomd.org/en/topics/nomenclature/instrument-and-tools.aspx). The codes here come from UN Comtrade's [list of HS 2022 codes](https://comtradeapi.un.org/files/v1/app/reference/H6.json) and matched it on 26 December 2026. HS 2022 has been in force since January 2022.

The descriptions are UN Comtrade's wording. Heading 0101, for example, is "Horses, asses, mules and hinnies; live" here and "Live horses, asses, mules and hinnies" in the WCO's nomenclature. For customs work, use the WCO text.

Chapter 77 is reserved and has no codes. Four rows are not part of the Harmonized System: UN Comtrade adds `99`, `9999` and `999999` for goods "not specified according to kind", and `TOTAL` for all goods together. They have `TOTAL` in the `section` column and are left out of the counts above.

Read the codes as text, or the leading zeros are lost (`0101` becomes `101`).

## License

All data is licensed under the [ODC Public Domain Dedication and Licence (PDDL)](http://opendatacommons.org/licenses/pddl/1-0/).
