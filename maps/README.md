# Reading Atlas of When’s political maps

Each map shows how its source described land, political authority and cultural regions. Boundaries are approximate and may overlap. Several eras have large gaps. A blank area can mean the source lacks coverage or does not assign a territory. Some territories appear in one map under a new name or as part of another state. These maps do not settle competing territorial claims.

## 2000 BCE through 1885

The default atlas uses [Cliopatria from the Seshat Global History Databank](https://github.com/Seshat-Global-History-Databank/cliopatria), adapted under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the [data paper](https://doi.org/10.1038/s41597-025-04516-9). The annual layer groups source features, simplifies polygons, calculates area and label positions, and uses the same boundaries throughout a reported year. Only areas with a source polygon can receive a historical label. Source dates are estimates. A state can appear to grow because the reconstruction improves. These data are stored separately under `public/cliopatria`. To regenerate them, run `python3 scripts/cliopatria.py` with Shapely installed.

### Optional snapshot layer

The 38 dated reconstructions from André Ourednik and contributors’ [Historical Basemaps](https://github.com/aourednik/historical-basemaps/tree/2bc211ee968eef5706857a171e68c199ae47c80f) cover 2000 BCE through 1880 CE. The globe uses the last available snapshot on or before the selected date. For example, a date in 117 CE shows the 100 CE reconstruction. Some snapshots are centuries apart. They can retain a state after its dissolution or show a name too early. Cultural and linguistic regions appear alongside states. Their outlines and relationships are interpretive.

The numbered map files up to and including 1880 derive from this source under the [GNU General Public License, version 3](./COPYING). Changes include omitting unnamed features and tiny polygon remnants, repairing and simplifying geometry, consolidating items with matching names and affiliations, editing labels, adding selected historical capitals and estimating mapped areas. The original GeoJSON, the script in this project and the included readable GeoJSON provide the source for these layers.

## 1886 through 2023

The principal source is [CShapes 2.1, beta](https://icr.ethz.ch/data/cshapes/beta.html), from the International Conflict Research group at ETH Zürich. The CShapes-derived data in this directory are adapted and shared under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license](https://creativecommons.org/licenses/by-nc-sa/4.0/). A [local license copy](./CC-BY-NC-SA-4.0.txt) is included. This edition is intended for noncommercial use.

Please credit Guy Schvitz, Seraina Rüegger, Luc Girardin, Lars-Erik Cederman, Nils Weidmann and Kristian Skrede Gleditsch (2022), “[Mapping the International System, 1886–2019: The CShapes 2.0 Dataset](https://doi.org/10.1177/00220027211013563),” Journal of Conflict Resolution 66(1), 144–161.

The ten numbered files from 1886 through 2000 hold dated intervals through December 31, 2023. Each contains all features needed from January 1 of the file year until the next file begins. A feature can appear in several files. Start and end dates are inclusive.

- We use the [Correlates of War edition](https://icr.ethz.ch/data/cshapes/CShapes-COW-2.1.geojson) with country identifiers, dependency links, statuses, capitals and areas. The [Gleditsch–Ward edition](https://icr.ethz.ch/data/cshapes/CShapes-2.1.geojson) fills selected gaps before first COW recognition. It also supplies a consistent set of geometries for the breakup of Yugoslavia from November 20, 1991 through April 7, 1993. The COW file leaves a large geographic gap there in early 1992. Features drawn from the alternate edition carry `edition: "GW"`.
- The Gleditsch–Ward intervals for Croatia and Slovenia continue through December 31, 2023. The April 1993 cutoff for the Yugoslav transition applies only to the two features replaced at that change. The station audit in the repository documents the corrected weather series.
- The source describes state and dependency boundaries, with some occupations and mandates. It omits many short-lived changes and smaller territories. Its dates can represent treaties or recognition, and sometimes use the first of a month or year when an exact day is unavailable. An occupied territory can have more than one administering power even if the dataset assigns only one. See the [coding notes](https://icr.ethz.ch/data/cshapes/CShapes-2.0_Codebook.pdf) for examples. Use event records to follow wartime developments. State polygons cannot show the daily position of a front.
- Changes for this atlas include geometry simplification and repair, territory labels, period-specific names for selected capitals, display of several self-governing dominions and additional date intervals to track those changes. Some shorter English labels cover several governments, especially during transitions. A single capital represents one seat of government. Historic spellings and the locations of wartime or temporary seats vary by source.

## 2024 onward

Made with [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/), public domain. The 2024 file uses one modern reference layer throughout this period. The year marks the handover from CShapes. This layer is not updated daily. We use Natural Earth’s [1:50m country and populated place layers](https://github.com/nvkelso/natural-earth-vector/tree/ca96624a56bd078437bca8184e78163e5039ad19/geojson), including dependent territories. We simplify the country geometries, select capital points, adjust some labels and omit Antarctica from the political layer.

## Names and capitals

The build script contains the editorial changes to source names, capitals and coordinates. Cross-checks include the [1910s](https://en.wikipedia.org/wiki/List_of_sovereign_states_in_the_1910s), [1930s](https://en.wikipedia.org/wiki/List_of_sovereign_states_in_the_1930s) and [1990s](https://en.wikipedia.org/wiki/List_of_sovereign_states_in_the_1990s) lists of states and the [list of former national capitals](https://en.wikipedia.org/wiki/List_of_former_national_capitals) by Wikipedia contributors, as well as [OpenStax World History](https://openstax.org/books/world-history-volume-2/pages/11-1-alliances-expansion-and-conflict) and the British Council’s [1914 maps](https://www.britishcouncil.at/sites/default/files/remember-the-world-as-well-as-the-war-report.pdf). Where the year alone is known for a capital change, the map may use January 1.

## Annual political classifications

Government labels draw on Carsten Anckar and Cecilia Fredriksson, [Political Regimes of the World Dataset, v.3.0](https://doi.org/10.7910/DVN/AK8NVX) (2025), Harvard Dataverse, [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The authors explain their approach in “[Classifying political regimes 1800–2016: a typology and a new dataset](https://doi.org/10.1057/s41304-018-0149-8),” European Political Science 18 (2019), 84–96.

The classifications describe who exercised power. They can differ from formal constitutional titles and from other scholars’ assessments. A single yearly observation can miss a change within that year. CShapes country identifiers link the globe to this series from 1886 through 2023. Some states, dependencies, occupations and transition years have no classification.

We use the [codebook’s](https://dataverse.harvard.edu/api/access/datafile/11496290) narrower regime categories and distinguish parliamentary monarchies and republics using the monarchy variable. “Semi-constitutional monarchy” corresponds to the source’s “semi-monarchy.” We omit the unclear or unavailable category (99). The build script aligns identifiers across series, including Yugoslavia, Serbia, Kosovo, Montenegro, Norway, the Soviet Union, Ethiopia, Pakistan and Vietnam. The authors code Austria and Hungary separately. The combined state of Austria-Hungary has a separate entry based on [The Dual Monarchy](https://ww1.habsburger.net/en/chapters/dual-monarchy-two-states-single-empire), a project of the Schönbrunn Palace cultural organization.

## How mapped area works

The chart follows a display name through successive maps. Areas use the source’s estimates for CShapes and WGS84 geodesic calculations for the other layers. Values in square kilometres are approximate. Separate dependencies are counted under their own names. Different source conventions, coastlines and treatment of overseas territory can create changes in area, especially in 1886 and 2024.

The first chart point is the first appearance of a label in these files. A zero records the first map where the label disappears. A later map can restore the same name. These are changes in the available record and may reflect a gap, a change of name or a change in map coverage.

## File guide

- `index.json` gives each map’s starting year, filename and source.
- `polities.json` gives the name, first map date, longitude and latitude for each searchable label.
- `governments.json` maps numeric country identifiers to intervals of start year, end year and regime label. Both years are inclusive. Run `python scripts/maps-governments.py` to rebuild it from the [original table](https://dataverse.harvard.edu/api/access/datafile/11496288).
- `areas.json` groups changes by label as pairs of date and mapped area. Each value holds until the next recorded change. Entries reflect their source layers and retain the corresponding attribution and license.
- Dates use `year × 10000 + month × 100 + day`. BCE years are negative. There is no year zero.
- Polygons use longitude then latitude in degrees. Outer rings run clockwise for D3’s spherical projection. Label anchors are interior points in the largest contiguous polygon.

To reproduce the atlas from the project root, install Python 3.11 or newer with Shapely 2.1 or newer, pyproj and the curl command-line tool. Run `python scripts/maps.py` and then `node scripts/maps-check.mjs` after installing the app’s npm dependencies. The optional `--cache` argument sets the source download directory. The check tests spherical polygon winding, label points, area series, search records and political boundaries on key dates.
