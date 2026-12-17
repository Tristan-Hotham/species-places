# Named for a Place, Living Somewhere Else? · GBIF sources

GBIF.org (2026). Occurrence counts by country, map bounds and taxonomic information accessed through the GBIF Occurrence, Maps and Species APIs. The source datasets have individual licences. The archived summaries contain no individual occurrence records.

CC BY 4.0 covers Tristan Hotham’s original contributions where he holds the rights. Source material keeps its own terms. Original code is under MIT. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Suggested source citation

GBIF.org (accessed 2026). Occurrence counts, country facets, map bounds and taxonomic data. [Occurrence API](https://techdocs.gbif.org/en/openapi/v1/occurrence), [Maps API](https://techdocs.gbif.org/en/openapi/v2/maps) and [Species API](https://techdocs.gbif.org/en/openapi/v1/species). Cite the study DOI below for the archived processing. The exact access day is unrecorded.

## Query register

The following are the templates in code/00_fetch_gbif.py. Substitute a numeric key from GBIF-KEYS.csv or a URL-encoded name. These templates describe the method. They are not an HTTP request log.

- https://api.gbif.org/v1/occurrence/search?taxonKey={key}&hasCoordinate=true&hasGeospatialIssue=false&occurrenceStatus=PRESENT&limit=0&facet=country&facetLimit=300
- https://api.gbif.org/v2/map/occurrence/density/capabilities.json?taxonKey={key}
- https://api.gbif.org/v1/species/{key}
- https://api.gbif.org/v1/species/match?name={name}&strict=true

The coordinate, issue and presence filters belong to the occurrence count. The map bounds request uses the taxon key alone. The study stores summaries, bounding boxes, name matches and taxonomic fields. Wikidata is CC0. Natural Earth is public domain.

## Archived inputs

gbif_ranges_full.json holds 2,509 key summaries under R and 675 name match results under M. The epithet sample uses 7,796 separate country summaries. The inputs overlap by 23 keys. GBIF-KEYS.csv identifies both series, including unused keys, and 10,282 distinct keys overall. The tables retain 2,505 keyed rows in taxa_named.csv and 7,756 in epithet_taxa_sample.csv. Each retained count matches its archived summary. This does not independently validate the taxonomic matches.

The archived response format differs from the helper script’s output. The saved inputs preserve the study data. Re-running current endpoints may return different counts and names.

## Attribution limits

GBIF.org provides access to datasets published by many institutions under CC0, CC BY or CC BY-NC. This study distributes summaries. No individual occurrence records are included. The author grants no separate licence over publishers’ records.

The files contain no GBIF occurrence download DOI or complete list of contributing publishers. Taxon keys identify taxa, not datasets. [GBIF citation guidance](https://www.gbif.org/citation-guidelines) recommends a derived dataset citation for search API data. Registration requires the underlying dataset identifiers. On a refresh, retain dataset citations and create a citable source snapshot where applicable. A later download cannot certify the historical inputs.

## Study

Tristan Hotham (2026). Named for a Place, Living Somewhere Else?. [Study record](https://doi.org/10.5281/zenodo.24058122). [Interactive version](https://maps.tristanhotham.com/species-places/). Source review dated 16 December 2026.

## Verifying the archived summaries

The country counts and range summaries retain no complete list of contributing datasets. The 10,282 GBIF keys identify taxa. The study licence covers my original contributions only.

[File checksums](GBIF-SNAPSHOT.sha256) cover 3 input and summary files. They match the bytes in both Zenodo releases [24058123](https://zenodo.org/records/24058123) and [24136396](https://zenodo.org/records/24136396) checked on 17 December 2026. Run **sha256sum -c GBIF-SNAPSHOT.sha256** in the folder containing the extracted data directory. Automatic line-ending conversion can change text checksums.

The checksums identify the exact summaries used here. They cannot establish publisher permissions. For a fresh analysis, save the query filters, UTC retrieval time, dataset keys or DOIs, citations, licence and record count per dataset alongside the results. Use the [GBIF citation guidelines](https://www.gbif.org/citation-guidelines) to cite the new download or derived dataset. Keep that citation separate from this historical snapshot.

## File-level attribution

The [input register](GBIF-INPUTS.csv) links the 3 checked files to their checksums, source service and study archive. Where an input can be tied directly to entries in the taxon index, the register gives the number of linked rows. A blank means there is no direct file-level mapping. Hashes refer to the Zenodo files. Git checkouts can use different line endings. The API links describe the service. See the query notes above for coverage and limitations.

The 10,282 distinct taxon keys identify organisms. The saved inputs and repository history provided no complete publisher identifiers or matching occurrence download DOI. Credit GBIF.org as above, cite the study separately, and keep this limitation with the summaries. A new query would describe a different snapshot.

For a new edition, capture a citable GBIF download at collection time where possible. Retain the download citation, query and date, the contributing dataset keys, source citations, licences and counts. For API results with a recoverable dataset list, follow [GBIF’s derived dataset guidance](https://www.gbif.org/citation-guidelines). Cite each new snapshot separately.

## Checking the next edition

Keep GBIF-SNAPSHOT.sha256 as the baseline. The original checksums match the files in the published ZIP. A Windows checkout can change line endings.

Before refreshing the data, save the query, date, download DOI, GBIF dataset list and publisher citations, licences and counts. For API data retain the contributing dataset keys and follow [GBIF’s derived dataset guidance](https://www.gbif.org/citation-guidelines). A new download cannot supply historical credits.

Run python code/check_gbif.py before packaging. The release script also calls it. For changed GBIF inputs, put GBIF-PUBLISHERS.csv in the project root with this header.

    study_file,sha256,doi,access_date,dataset_key,publisher,citation,licence,records,query

Provide one row per revised file, DOI and contributing dataset. Give the relative path, new SHA-256, bare GBIF download or derived dataset DOI, ISO date and dataset UUID. Include the number of contributing records from that dataset and the exact public filters. Exclude private download links, account details and occurrence-level data.

The check covers the files in the baseline and new GBIF inputs in the existing folders. Extend it for new input paths. It checks format and file coverage. Independently verify every publisher, count, licence and DOI against the download. Update GBIF-INPUTS.csv and the taxon index. This check cannot detect a missing publisher within a file or establish permission.
