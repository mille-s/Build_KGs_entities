
## Sampling:

Sampling for the evaluation was carried out with Section 1 of https://github.com/mille-s/GEM24_D2T_StratifiedSampling/blob/main/GEM24_D2T_utils.ipynb and the XML file described in the current readme.

## For LLM-as-judge eval:
- https://github.com/mille-s/GEM24_D2T_StratifiedSampling/blob/main/GEM24_D2T_utils.ipynb
- html tables were created with Section 2 of the same notebook, and d2t_outputs-sampled with section 3.
- en_longInputD2T_LLMtexts_[...].json and ga_longInputD2T_LLMtexts_[...].json were created with the last cell of section 3.
  - I ran it adding three truncated versions (0.95. 0.9, 0.85) of the base E2E system (system 0) to the 3 original systme outputs, to test for No-Omissions during LLM-as-judge evaluation. These files have 6 systems, thus 6*30 outputs.
  - You can check that the files using Test compare files at the end of the DBpedia_dataset Notebook.
  - I then separately generated files with d2t_outputs-sampled_only0.zip and the 3 truncated versions of the tables (all found in the html_tables_truncated folder), to test for No-Additions during LLM-as-judge evaluation.

## For human eval:
- https://github.com/mille-s/Build_KGs_entities/blob/main/DBpedia_dataset.ipynb
- Evaluator assignments and evaluation sheets were made using the “Create sheets for human evaluation” section of this notebook, using the sampling data CSV built as described in the present file: 

ok- 0-Ornait (instead of Abigail)
ok- 1-Bláithín
ok- 2-Elaine
ok- 3-Firinne (fixed EN missing rows 26-27 ID 19-20)
ok- 4-Jane
ok- 5-Mark (4h-GA, 2h-EN)

## Parameters XML sampling
--------------------------------
I first selected 60 texts for sampling, then reduced to 30 because of the time it would take to evaluate. I kept both files.

project_dir_path = '/content'

rdf_path = os.path.join(project_dir_path, 'testdata')

csv_path = os.path.join(project_dir_path, 'csv_sampling')

subtask = 'D2T-1'#@param['D2T-1', 'D2T-2']

dataset = 'FA'#@param['CFA', 'FA', 'FI']

seed = 49#@param

stratify_categories = 'ignoreCategories'#@param['allCategories', 'seenUnseen', 'ignoreCategories']

number_samples = "30"#@param[14, 15, 20, 21, 30, 40, 50, 60, 70, 80, 90, 100, 120, 150, 175, 180, 200, 300, 400, 500]

num_samples = int(number_samples)

exclude_size = 'none'#@param['none', '1 only', '1 and 2']

project = 'LongInput_group20'#@param['WebNLG', 'GEM', 'LongInput_group10', 'LongInput_group20']


## Log sampling - 30
--------------------------------
98.37 triples per input on average
- Size   |  Number of inputs sampled
- 11  |  1
- 13  |  1
- 18  |  1
- 20  |  1
- 21  |  1
- 28  |  1
- 45  |  1
- 48  |  1
- 52  |  1
- 63  |  1
- 69  |  1
- 72  |  1
- 83  |  1
- 89  |  1
- 91  |  1
- 100  |  1
- 109  |  1
- 119  |  1
- 121  |  1
- 126  |  1
- 138  |  1
- 141  |  1
- 148  |  1
- 159  |  1
- 160  |  1
- 163  |  1
- 165  |  1
- 188  |  1
- 192  |  1
- 199  |  1

- Category   |  Number of inputs sampled
- geography  |  21
- history  |  2
- people  |  7

## Parameters Latin square assignment - 30

num_outputs_per_size = 3  #@param{type:'slider', min:1, max:10}

num_annotators = 6        #@param{type:'slider', min:1, max:10}


## Log Latin square assignment - 30

dico_sampled_ids_per_size: normalised size ranges (starting from 0) and the corresponding sampled text IDs (starting from 0):

 {0: [570, 88, 246], 1: [213, 456, 348], 2: [652, 64, 332], 3: [479, 0, 303], 4: [25, 137, 141], 5: [147, 52, 91], 6: [126, 165, 74], 7: [117, 124, 13], 8: [76, 68, 34], 9: [144, 53, 140]}

Chose offset = 2 for 6 annotators.
- Annotator 0: 30 items.
- Annotator 1: 28 items.
- Annotator 2: 28 items.
- Annotator 3: 30 items.
- Annotator 4: 32 items.
- Annotator 5: 32 items.

3/size: Size 0: 0-2; Size 1: 3-5; Size 2: 6-8; Size 3: 9-11; Size 4: 12-14; Size 5: 15-17; Size 6: 18-20; Size 7: 21-23; Size 8: 24-26; Size 9: 27-29
