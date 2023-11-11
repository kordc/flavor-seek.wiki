1. How many recipes:
* 1,520,327 recipes
* 1,242,206 recipes belong to 30,060 dishes. A dish has 41.3 recipes on average.
2. In what form they are present (list of steps, just ingredients etc.). If it's a plain text can it be easily changed into list of steps?
* a title
* the dish mapped to the dish list provided by XiaChuFang (if none is mapped, the value is 'Unknown')
* description - the recipe description provided by the author
* a list of ingredients,
* a sequence of instructions for preparing a dish
* keywords for searching
3. Can we parse them easily with the flow graph?
* Yes -> Flowgraph needs name, steps, and ingredients.
* note - I didn't test it! We'd need to parse the data, but we have everything we need to do it
4. Usefuleness
It's all written in Chinese. We'd need to translate it first. Or, if we use LLM for labeling that understands Chinese, we wouldn't have to
The description sounds great!! But when I translated an example it was not so great, Chinese people probably have different ways of describing the dish. It would require more work than the English one, but maybe those descriptions will be more useful than I think.
5. Other metadata
* keywords sound nice 