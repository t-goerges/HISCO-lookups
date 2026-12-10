# HISCO major, minor and unit group labels

Three lookup lists for the Historical International Standard Classification of Occupations (HISCO).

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

## Source

All three lists are extracts of the file `hisco_45_full_03.csv` from:

Van Leeuwen, Marco H.D.; Maas, Ineke; Miles, Andrew, 2026, "HISCO",
https://doi.org/10.34894/VCZCPZ, DataverseNL, V1

## Changes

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

## Licence

The original dataset is licensed under CC BY-SA 4.0
(https://creativecommons.org/licenses/by-sa/4.0/), which means that these lists are
licensed under CC BY-SA 4.0 as well.
