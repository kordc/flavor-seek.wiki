## First step 

produces two artifacts:
- selected_recipes.csv - just copied version of input csv files
- parsed_recipes.pkl with 4 keys
  - recipe_name. `Just copied from original csv`
  - tags - They don't use them in anyway later. `Just copied from original csv`
  - parsed_steps - Dictionary with step index as keys. Inside we have tuples of `noun` + `verb` or list of `verbs` or a list of triples. It is very complicated.
  - `ingredients` - `Almost copied from original csv` - Very little cleaning performed. Just stopwords removed, lemmatization etc. **List of ingredeints must be in a PURE form** if it is in a form "1/2 of something" -> 1/2 **won't** be removed. However, they take care of it in second step!


The process is quite slow processing of one recipe takes approximately 0.4 s

Biggest insights:
* Proper form of ingredients must be fulfilled to use a dataset
* just this step for all data from `foodon.com` will take 300000 * 0.4 / 60 / 60 = 33 hours.


## Second step

Linking plain text with ontology items

Is again very expensive computationally. As we compare objects to their ontologies matches 

It introduces a lot of artifacts
1. ingredient_list.json - which stores all saved ingredients. Captured ingredients may be not pure ingredients e.g `frozen lemonade concentrate` or `fresh basil leaf`. That is why they perform this ontology linking. To match `basil`, `fresh basil leaf` etc. to the same entity
2. world_cleanup_linking.json - All ingredients/objects/items are now connected to some item in foodon or wikidata ontology.


## Third step 

finally we create graphs

1. They skip unsuccesfull graphs creations - with 10 graphs on input script just created 6

`entity_relations.json` -> In edges we use natural language However, every node, leaf or edge is linked to something from ontology. So they in reality operate on this ontology stuff.
1. Some weird entities are created - ["frozen peas carrot", "http://purl.obolibrary.org/obo/FOODON_03304759"]
 
 
`recipe_tree.json` Ill try to explain one of these

```
[
                "egg",
                "pred_combine_330446_1"
]
```
This means that `egg` is one node (actually a leaf) and `pred_combine_330446_1` is some internal node that is created from egg
```
            [
                "canned pumpkin",
                "pred_combine_330446_1"
            ],
```
This actually mean that we have to connect `egg` with `canned pumpkin`


```
  [
                "pred_combine_330446_0",
                "pred_stir_330446_2"
  ]
```

This denotes operations on some internal nodes.

`edge_labels` -  activity to be perform when transforming parent node into a child node.


Fourth step

## embedding generation

As a result we obtain 2 numpy arrays

- embeddings of entities - entities are represented in `entities.dict`
- embeddings of relations - relations are represented in `relations.dict`

So this approach is a closed word assumption. As we encounter new entity (food) or relation (activity) we can't do much about it. Moreover is our entity is known but one makes a typo or is specified weirdly e.g 1/2 of a a big cup of flour. We may encounter an error.