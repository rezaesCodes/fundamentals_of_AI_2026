# Fundamentals of AI — Mini Projects (2026)

Course project hub: https://rezaesCodes.github.io/fundamentals_of_AI_2026/

## Project releases

1. **MLP Networks** — complete public release.
   - [Guide notebook](Project_1_MLP/proj1-g/proj1-g.ipynb)
   - [Student question PDF](Project_1_MLP/proj1-q/proj1-q.pdf)
   - [Student question notebook](Project_1_MLP/proj1-q/proj1-q.ipynb)
   - [Master dataset](Project_1_MLP/proj1-q/master_nonlinear_mlp_dataset_1000.csv)
   - [Instructor answer notebook](Project_1_MLP/proj1-s/proj1-s.ipynb)
   - [Answer dataset](Project_1_MLP/proj1-s/nonlinear_mlp_data_seed_12345678.csv)

2. **Time Series, K-Means, SOM & Hopfield** — complete public release.
   - [Teaching guide](Project_2_Integrated_TimeSeries_KMeans_SOM_Hopfield/proj2-g/proj2-g.ipynb)
   - [Student question notebook](Project_2_Integrated_TimeSeries_KMeans_SOM_Hopfield/proj2-q/proj2-q.ipynb)
   - [Project brief PDF](Project_2_Integrated_TimeSeries_KMeans_SOM_Hopfield/proj2-q/proj2-q.pdf)
   - [Dataset generator](Project_2_Integrated_TimeSeries_KMeans_SOM_Hopfield/proj2-q/generate_project_data.py)
   - [Instructor answer notebook](Project_2_Integrated_TimeSeries_KMeans_SOM_Hopfield/proj2-s/proj2-s.ipynb)

3. **Mamdani & TSK Fuzzy Systems** — complete public release.
   - [Fuzzy systems guide](Project_3_Mamdani_TSK_Fuzzy_Systems/proj3-g/proj3-g.ipynb)
   - [Student question PDF](Project_3_Mamdani_TSK_Fuzzy_Systems/proj3-q/proj3-q.pdf)
   - [Student question notebook](Project_3_Mamdani_TSK_Fuzzy_Systems/proj3-q/proj3-q.ipynb)
   - [Instructor answer notebook](Project_3_Mamdani_TSK_Fuzzy_Systems/answers/proj3-s.ipynb)

4. **Fuzzy Systems with Reference Tables** — complete public release.
   - [Reference-table guide](Project_4_Fuzzy_Reference_Tables/g/proj4-g.ipynb)
   - [Student question notebook](Project_4_Fuzzy_Reference_Tables/q/proj4-q.ipynb)
   - [Printable question PDF](Project_4_Fuzzy_Reference_Tables/q/proj4-q.pdf)
   - [Instructor answer notebook](Project_4_Fuzzy_Reference_Tables/s/proj4-s.ipynb)

5. **Optimization Algorithms** — **skipped due to limited time**. No student materials were released; see [Project 5 status](Project_5_Optimization_Algorithms/README.md).

## Fuzzy project scope

Mini Project 3 combines Mamdani and TSK within the first four permitted syllabus topics. Mini Project 4 is separate and focuses on fuzzy systems designed using reference tables. Its guide uses a water-tank lookup-table example; the student assignment applies the reference-table method to the CCPP dataset and bridges back to the synchronous-generator case from Project 3.

The public repository includes the completed answer notebooks for Projects 1–4.

## MLP dataset note

The MLP question folder contains the shared master dataset with 1,000 observations. The student notebook uses the student ID (or the sorted suffixes for a pair) to create a reproducible seed and select a group-specific subset of 100 rows. Keep the question notebook and master CSV together when running locally.

The answer folder contains the completed reference notebook and its generated 100-row dataset for seed 12345678.
