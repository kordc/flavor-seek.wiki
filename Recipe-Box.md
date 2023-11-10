[Link](https://eightportions.com/datasets/Recipes/)

1. 125k Recipies
2. instructions are written in natural language. Fortunatelly, if we just split them by `\n` characters we obtain quite nice list of steps.
3. A lot of data, requiring simple parsing to make it useful.
4. It contains:
    * `title` so we can it to test our search engine.
    * `pictures` - potentially one could check if model conditioned on this graph embeddings creates better images than conditioned on text.