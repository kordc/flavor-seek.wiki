1. How many recipes:
* Training 720,639
* Validation 155,036
* Test 154,045
* Total 1,029,720
2. In what form they are present (list of steps, just ingredients etc.). If it's a plain text can it be easily changed into list of steps?
* a title
* a list of ingredients,
* a sequence of instructions for preparing a dish
* unit
* quantity
3. Can we parse them easily with the flow graph?
* Yes, we can do directly mapping. But it may require some specific parsing, I didn't test it
4. Usefuleness
* I think it is very useful. Large dataset with title, list and a sequence of ingredients. Great for prompting LLM for a description
5. Other metadata
* Photos - theoretically we could use img2vec for extra embedding
