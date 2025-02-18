
# Introduction

I tested locally the performance of different models using ollama.

## Prompts

I tried on different prompts to get a sense of what the models were able to do:

* Describe Piet Mondrian's work, in the manner of a grumpy dwarf
* Describe Picasso’s work, in the manner of a rapper
* How many s in strawberrys ?

# Tests

The constraint was to be able to run the models locally with ollama. Thus, the size of the model needed to remain small but also the toll on the computational power / RAM needed to be limited too.


## Tested models

* Mistral-nemo
* deepseek-r1:1.7b, deepseek-r1:7b, deepseek-r1:14b
* phi4:14b
* llama3.2:3b

Comparison with chatGPT 4o, 4o mini, 3o mini which I know better for using them regularly in my work.

## Results

Models with 14B of parameters saturated the GPU of my mac for a couple of minutes. 
Thus the model that would make sense to use locally need to be smaller than that.

Regarding the different prompts, the results were quite mitigated:

* deepseek was not doing very great on the text generation for the very small models.
* mistral-nemo was not too bad. The logic question was a fail though.
* llama3.2 was also not too bad regarding the text generation, though slightly less than mistral-nemo.

 
When testing in French the results were much poorer with obvious mistakes (words that do not exist).
Rq: it could be possible to ask the system to fix it with a another round.

Compared to the results by chatGPT 4o, even 4o mini, it was more aligned with what I would expect.


# Conclusion

No obvious choice concerning using a local model instead of openAI API. Model 4o mini is the less expensive and it still gave interesting results.
