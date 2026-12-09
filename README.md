# Fundamentals of AI — Mini Projects (2026)

Course project hub: https://rezaesCodes.github.io/fundamentals_of_AI_2026/

## Project releases

1. **MLP Networks** — available Oct 18 to Nov 1.
   - [MLP guide notebook](Project_1_MLP/proj1-g/proj1-g.ipynb)
   - [Student question PDF](Project_1_MLP/proj1-q/proj1-q.pdf)
   - [Student question notebook](Project_1_MLP/proj1-q/proj1-q.ipynb)
   - [Question master dataset — 1,000 rows](Project_1_MLP/proj1-q/master_nonlinear_mlp_dataset_1000.csv)
   - [Full answer notebook — seed 12345678](Project_1_MLP/proj1-s/proj1-s.ipynb)
   - [Answer dataset — seed 12345678](Project_1_MLP/proj1-s/nonlinear_mlp_data_seed_12345678.csv)

2. **Integrated Engineering Project** — Time Series, K-Means, SOM & Hopfield. The [teaching guide](Project_2_Integrated_TimeSeries_KMeans_SOM_Hopfield/01_Guide_Solved_Examples.ipynb) is available; student questions, data generator, datasets, and instructor solution are not part of this public release.

3. **Mamdani & TSK Fuzzy Systems** — available Nov 12 to Dec 1.
   - [Fuzzy systems guide notebook](Project_3_Mamdani_TSK_Fuzzy_Systems/proj3-g/proj3-g.ipynb)
   - [Student question PDF](Project_3_Mamdani_TSK_Fuzzy_Systems/proj3-q/proj3-q.pdf)
   - [Student question notebook](Project_3_Mamdani_TSK_Fuzzy_Systems/proj3-q/proj3-q.ipynb)

4. **Fuzzy Systems with Reference Tables** — available Dec 2 to Dec 11.
   - [Reference-table guide notebook](Project_4_Fuzzy_Reference_Tables/g/proj4-g.ipynb)
   - [Student question notebook](Project_4_Fuzzy_Reference_Tables/q/proj4-q.ipynb)
   - [Printable Persian question sheet](Project_4_Fuzzy_Reference_Tables/q/Mini_Project_4_Reference_Table_Questions.docx)
   - [Python requirements](Project_4_Fuzzy_Reference_Tables/q/requirements_mini_project_4.txt)

5. **Optimization Algorithms** — upcoming.

## Fuzzy project scope

Mini Project 3 combines Mamdani and TSK within the first four permitted syllabus topics. Mini Project 4 is separate and focuses on fuzzy systems designed using reference tables. Its guide uses a water-tank lookup-table example; the student assignment applies the reference-table method to the CCPP dataset and bridges back to the synchronous-generator case from Project 3.

The public repository contains student-facing materials only. Instructor answers remain in the private working repository.

## MLP dataset note

The MLP question folder contains the shared master dataset with 1,000 observations. The student notebook uses the student ID (or the sorted suffixes for a pair) to create a reproducible seed and select a group-specific subset of 100 rows. Keep the question notebook and master CSV together when running locally or in Colab.

The answer folder contains the completed reference notebook and its generated 100-row dataset for seed 12345678.


## Separate reference-table fuzzy project

Mini Project 4 is reserved for the fifth fuzzy-systems syllabus subsection: designing fuzzy systems with reference tables. It is intentionally separate from Mini Project 3 (Mamdani and TSK). Its student guide, question materials, and answer materials have not yet been published in this public repository.
