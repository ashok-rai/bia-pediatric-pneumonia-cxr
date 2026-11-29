# before_split — the "before" run

This is the "before" run: the course template notebook `BIA_W6_Project_Latest.ipynb`
with the **split by image**, which leaks 161 children train∩test, 297 train∩val and
32 val∩test (see `01_patient_split_audit.ipynb`).

Headline numbers of this run: frozen balanced 85.6 % acc, 381/390, 153/234; RF 76.9 %.

It is kept only for the before/after comparison in report §5 and is not used by
notebooks 01–04. The notebook writes to `results/` relative to this folder.
