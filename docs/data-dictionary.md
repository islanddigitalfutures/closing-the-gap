# Data dictionary: SAARC country dataset, version 1.0

File: `data/IDFI_Closing-the-gap_SAARC-dataset_v1.0.csv`. One row per member State, 8 rows. Index values run from 0 to 1. Year suffixes refer to the edition of the UN E-Government Survey.

| Column | Meaning |
| --- | --- |
| `member` | SAARC member State |
| `size_group` | `most populous`, `small State` (World Bank definition) or `other member` |
| `income_2026` | Income classification as given in the 2026 Survey |
| `rating_class_2022`, `rating_class_2024`, `rating_class_2026` | EGDI rating class as published by UN DESA |
| `egdi_rank_2022`, `egdi_rank_2024`, `egdi_rank_2026` | E-Government Development Index rank |
| `egdi_2022`, `egdi_2024`, `egdi_2026` | E-Government Development Index (EGDI) value |
| `osi_2022`, `osi_2024`, `osi_2026` | Online Services Index (OSI) |
| `tii_2022`, `tii_2024`, `tii_2026` | Telecommunication Infrastructure Index (TII). The 2026 TII added an e-government infrastructure component |
| `hci_2022`, `hci_2024`, `hci_2026` | Human Capital Index (HCI) |
| `losi_city` | City assessed for the Local Online Service Index |
| `losi_2024`, `losi_2026` | Local Online Service Index (LOSI) of that city |
| `pe_2026` | Participation and engagement subindex of the OSI, 2026 |
| `osi_change_2024_2026` | OSI 2026 minus OSI 2024 (IDFI calculation) |
| `osi_pct_change_2024_2026` | Change in OSI from 2024 to 2026, in per cent (IDFI calculation) |
| `egdi_2026_above_world`, `osi_2026_above_world`, `tii_2026_above_world`, `hci_2026_above_world`, `pe_2026_above_world` | `yes` where the member's 2026 value is above the world average published by UN DESA (IDFI calculation) |

Ranks, index values, rating classes, income classifications and world averages come from the published Surveys and their annex tables. Group averages in the brief are unweighted means of country values. See the Data and method section of the brief.
