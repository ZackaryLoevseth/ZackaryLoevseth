<img src="banner-emerald.webp" width="100%" alt="Line drawing of mountains and a river in emerald and gold">

# Hi, I'm Zack

I studied geography at Cal State Northridge, and weather, climate and maps are what I care about most. What drives me is understanding how things work, from the atmosphere to the code that models it.

So I find what's broken in software and science, prove it, and help fix it.

## Some things I helped fix

| Project | What was wrong | My part |
| :-- | :-- | :-- |
| **xarray**<br><sub>climate and weather data</sub> | Comparing data with a masked array gave numbers instead of true or false. The issue had been open since 2017. | [My fix](https://github.com/pydata/xarray/pull/11911), released in v2026.12.0 |
| **GDAL**<br><sub>used by QGIS and ArcGIS</sub> | Reading filtered map features in batches returned the wrong ones: of 50 roads, 30 never appeared. | [Reported it](https://github.com/OSGeo/gdal/issues/15806), and the project fixed it |
| **earthkit-data**<br><sub>ECMWF forecast data</sub> | Missing forecast values could be stored as real ones, without an error. | [My fix](https://github.com/ecmwf/earthkit-data/pull/1276), merged |
| **PyTables**<br><sub>large data tables</sub> | A search returned 25,569 rows where 64,027 matched. | [My fix](https://github.com/PyTables/PyTables/pull/1468), released in 3.12.0 |
| **Samba**<br><sub>file sharing</sub> | Two security flaws, CVE-2026-125627 and CVE-2026-125635. | [Both](https://gitlab.com/samba-team/samba/-/commit/55192b0426b0f637e0875e57554db74364491957) [fixes](https://gitlab.com/samba-team/samba/-/commit/8def60abd4e56b00dbbab4b414727c853ebb2164) are mine, shipped in 4.25.3 |
| **Valkey**<br><sub>database</sub> | One command could crash the server. | [Found and reported it](https://github.com/valkey-io/valkey/security/advisories/GHSA-7vjv-4h8c-pg64), fixed in 9.2.2 |

Everything else, with sources, is on [my portfolio](https://zackaryloevseth.github.io/zackary-loevseth-portfolio/).

## Maps

<table>
<tr>
<td width="33%" valign="top"><a href="https://zackaryloevseth.github.io/zackary-loevseth-portfolio/maps.html#gis-wildfire"><img src="map-eaton-thesis.webp" alt="Eaton Fire perimeter over shrub and scrub land cover"></a><br><b>The Eaton Fire over shrub land</b><br><sub>My senior thesis, 2025. Made in ArcGIS Pro.</sub></td>
<td width="33%" valign="top"><a href="https://zackaryloevseth.github.io/zackary-loevseth-portfolio/maps.html#gis-wildfire"><img src="map-eaton-structures.webp" alt="Structures destroyed by the Eaton Fire, on the hazard zones in force that day"></a><br><b>82.7% of the structures it destroyed stood outside every hazard zone in force that day</b><br><sub>The thesis question, recounted building by building in 2026.</sub></td>
<td width="33%" valign="top"><a href="https://zackaryloevseth.github.io/zackary-loevseth-portfolio/maps.html#gis-maori"><img src="map-maori-land.webp" alt="Māori land in Aotearoa New Zealand and its share of each region"></a><br><b>Māori land and its share of each region</b><br><sub>A 2023 StoryMap, redrawn in 2026.</sub></td>
</tr>
</table>

<sub>Data: CAL FIRE, NLCD 2023, NIFC, US Census TIGERweb, Māori Land Dataset 2017, Stats NZ, Natural Earth, Terrain Tiles on AWS. Basemap of the first map: Esri and its data providers. <a href="https://zackaryloevseth.github.io/zackary-loevseth-portfolio/maps.html">Full size, with sources</a></sub>

## How I work

The work here is mine. I choose what to look into, set the rules and the checks, review each report before it goes out, and decide which reports and fixes get submitted. Each one goes out under my name, and I answer for it.

I work with AI, in a workflow I designed. Within it, the AI does most of the searching and testing, writes the code for the fixes and drafts the reports.

For open-source projects, I aim to start with a short report you can reproduce, ask whether a patch would be useful, and follow the project's own rules. If I got something wrong, or it isn't useful to you, tell me. I'd rather hear it.

## Say hi

Earlier on I ran canvassing teams in Los Angeles and a kitchen in Bergen, Norway. If you work on weather, climate, maps or any of the projects above, I'm always happy to connect.

[Portfolio](https://zackaryloevseth.github.io/zackary-loevseth-portfolio/) · [LinkedIn](https://www.linkedin.com/in/zackaryloevseth/) · [Email](mailto:zloevseth@gmail.com)
