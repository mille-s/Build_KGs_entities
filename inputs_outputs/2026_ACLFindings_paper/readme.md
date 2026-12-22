
# D2T-1-FA_same3to6_min8_max199.xml

This is the input file for the experiments.

Parameters triple collection
--------------------------------
input_json_path = '/content/random_output.json'#@param{type:"string"}
triple_source = 'Ontology' #@param['Infobox', 'Ontology', 'Wikidata']
consider_properties = 'DBpedia_all' #@param['DBpedia_WebNLG20', 'DBpedia_all']
ignore_properties = ','.join(json.loads(open('/content/WikipediaPage_Generator/resources/list_props_to_filter.json', 'r').read()))
get_triples_where_entity_is_subj = True #@param {type:"boolean"}
get_triples_where_entity_is_obj = True #@param {type:"boolean"}
triple_validation = False #@param {type:"boolean"}


Parameters XML construction
--------------------------------
random.seed(42)

#Used for long-input D2T experiments: C:\Users\sfmil\Desktop\ADAPT-2025-2026\MyPapers\2025-06_INLG-longText-D2T\files\triple_sets_full\dico_input_contents_DBp.pickle

dico_input_contents = 'Made_with_this_notebook'#@param['GitHub_GREC_NEs', 'Made_with_this_notebook']
dico_mapping_categories = {'People':'Person', 'Cities':'City'}

max_num_of_instances_of_prop_desired_lowerBound = "3" #@param[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
max_num_of_instances_of_prop_desired_upperBound = "6" #@param[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
min_input_size = "8" #@param[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 25, 30, 35, 40, 45, 50, 60, 70, 80, 90, 100]
max_input_size = "199" #@param[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 25, 30, 35, 40, 45, 50, 60, 70, 80, 90, 100, 150, 199, 200, 250, 300, 500, 1000]
properties_that_can_happen_once_only = json.loads(open('/content/WikipediaPage_Generator/resources/list_props_that_can_happen_once_only.json', 'r').read())
triple_validation = False #@param{type:"boolean"}
filter_out_unvalidated_triples = False #@param{type:"boolean"}
entities_for_dev = ['Amsterdam', 'Berlin', 'Bucharest', 'Kuala_Lumpur', 'Madrid', 'Moscow', 'Mumbai', 'Singapore', 'Washington,_D.C.', 'Zagreb']

Log XML building (full entity list at the end of the document)
---------------------
669 new datapoints were created in total (between 8 and 199 triples in input; up to 3to6 instances of the same property in input).
Average number of triples per input: 37.44394618834081

# \*\_D2T-1-FA\_\*.txt

These are the output files of the three systems in each of the two languages:
- e2e: end-to-end;
- default: single worker multi-task;
- unified: multi-agent multi-task.
