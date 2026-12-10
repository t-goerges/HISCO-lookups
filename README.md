# HISCO lookups

This repository holds lookup files based on the Historical International Standard
Classification of Occupations (HISCO). The first three files list the labels of the HISCO
major, minor and unit groups. The fourth file gives the HISCLASS class of each five-digit
HISCO code, together with the properties of that class.

## HISCO major, minor and unit group labels

`HISCO_major_group_labels_lookup.csv` lists the 10 one-digit (major group) codes with their labels.

| Column | Content |
|---|---|
| `hisco_one_digit` | First digit of the five-digit HISCO code |
| `hisco_major_label` | Code and label of the major group |

`HISCO_minor_group_labels_lookup.csv` lists the 77 two-digit (minor group) codes with their labels.

| Column | Content |
|---|---|
| `hisco_two_digits` | First two digits of the five-digit HISCO code, stored as a number (1 stands for 01) |
| `hisco_minor_label` | Code and label of the minor group |

`HISCO_unit_group_labels_lookup.csv` lists the 299 three-digit (unit group) codes with their labels.

| Column | Content |
|---|---|
| `hisco_three_digits` | First three digits of the five-digit HISCO code, stored as a number (11 stands for 011) |
| `hisco_unit_label` | Code and label of the unit group |

### Source

All three lists are extracts of the file `hisco_45_full_03.csv` from:

Van Leeuwen, Marco H.D.; Maas, Ineke; Miles, Andrew, 2026, "HISCO",
https://doi.org/10.34894/VCZCPZ, DataverseNL, V1

### Changes

Major groups:

- Reduced to the distinct combinations of the columns `hisco_1_id` and `label1`.
- The one-digit code was placed in front of each label. Codes that share one label
  (0 and 1; 7, 8 and 9) carry all their codes in front of it.

Minor groups:

- Reduced to the distinct combinations of the columns `hisco_1_id`, `hisco_2_id` and `label2`.
- The two-digit code was placed in front of each label. Codes that share one label
  (02 and 03, 06 and 07) carry both codes in front of it.
- A stray backslash was removed from the label of group 04 (`Ships\' Officers`).

Unit groups:

- Reduced to the distinct combinations of the columns `hisco_1_id`, `hisco_2_id`, `hisco_3_id` and `label3`.
- The three-digit code was placed in front of each label. No two codes share a label.

The wording of the labels is otherwise unchanged.

### Licence

The original dataset is licensed under CC BY-SA 4.0
(https://creativecommons.org/licenses/by-sa/4.0/).

## HISCO to HISCLASS lookup

`HISCO_to_HISCLASS_lookup.csv` lists 1,876 five-digit HISCO codes with their HISCLASS class
and the properties of that class.

| Column | Content |
|---|---|
| `hisco_five_digits` | Five-digit HISCO code, stored as a number (1100 stands for 01100) |
| `hisclass` | HISCLASS class, 1 to 12 |
| `hisclass_label` | Label of the class |
| `manual_non_manual` | `manual` or `non-manual` |
| `skill_level` | `high`, `medium`, `low` or `unskilled` |
| `supervision` | `yes` or `no` |
| `sector` | `primary`, `other` or `mainly other` |

### Source

The lookup is built from two files of version 1.5 of:

Maas; Van Leeuwen, 2025, "HISCLASS", https://doi.org/10.34894/EO1MXH, DataverseNL, V1

- `SPSS recode job HISCO into HISCLASS.inc` (Ineke Maas and Marco van Leeuwen, 28-4-2010,
  general categories added on 26-08-2013). Part 1 of this file gives the class of each HISCO code.
- `A short note on HISCLASS.doc` (Marco H.D. van Leeuwen and Ineke Maas, November 2005).
  Table 1 of this note gives the label, manual or non-manual, skill level, supervision and
  sector of each class.

The recode file asks its users to refer to:

Marco H.D. van Leeuwen and Ineke Maas, HISCLASS. A historical international social class
scheme. Leuven University Press, 2011.

### Changes

- Part 1 of the recode file was turned into one row per HISCO code.
- The codes that Part 1 sets to missing are not listed. They are 99900 and 99920
  (unspecified workers) and the codes -1, -2 and 99999.
- Part 2 and Part 3 of the recode file are not applied. Part 2 changes the class with the
  HISCO variables STATUS and RELATION. Part 3 allocates the unspecified workers (99900 and
  99920) to 62105 or 99910 by place of residence.
- The class labels are the full labels of Table 1 of the note. The abbreviated labels of the
  recode file, for example `Skilled workers` for class 7 and `Farmers` for class 8, are not used.
- The columns `manual_non_manual`, `skill_level`, `supervision` and `sector` follow the row
  of Table 1 of the note in which the class stands, with two changes:
  - The skill levels are written `high`, `medium`, `low` and `unskilled`. Table 1 has
    `higher skilled`, `medium skilled`, `lower skilled` and `unskilled`.
  - The sector of classes 1 and 3 is `mainly other`, as in the HISCLASS book cited above.
    Table 1 has `other`.
- These four columns describe the class, not the single code. Two codes of HISCO major
  group 6 are in a class with the sector `other` (62960 and 62970 in class 11).

### Licence

The original dataset is licensed under CC BY-SA 4.0
(https://creativecommons.org/licenses/by-sa/4.0/).
