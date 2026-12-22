## Human eval

https://github.com/mille-s/Build_KGs_entities/blob/main/DBpedia_dataset.ipynb

- 1- Uploaded the downloaded sheets to two folder "human-evals-en" and  "human-evals-ga" in the Notebook above.
- 2- Ran the first cell in Process human evaluation sheets", Extract ratings from spreadsheets (upload CSVs in human-evals folder)". This creates en_annotations.json and ga_annotations.json.
- 3- Ran the second cell in Process human evaluation sheets", Calculate Fleiss's Kappa. This gives the Numbers at the bottom of this readme.

https://github.com/mille-s/Build_KGs_entities/blob/main/LongInput_D2T_25_EvalLLM_analysis.ipynb

- 4- Uploaded the jsons created above to a folder "human-eval_final_jsons" in the Notebook above.
- 5- Ran the two cells in Calculate system-level scores humans". This creates sysLevel_scores_Humans_perSize.csv and sysLevel_scores_Humans_avgSize.csv.
- 6- Ran first cell in Create CSVs for calculating statistical significance", Create one file with all scores for each language+task+system+evaluator combination". This creates 6 files like /content/csv_for_correls/en_D2T-1-FA_0_Human.csv (2 languages*3systems).
- 7- Uploaded EN_Claude2_scores.json and GA_Claude2_scores.json to /content/LLM-eval_final_jsons, and ran the code for LLM scores, which creates all other needed CSVs for correls in the folder.
- 8- Zip and download the folder.
