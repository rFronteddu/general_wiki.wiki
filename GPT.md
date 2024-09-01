# Generative Pre-Trained Transformer
* **Generative:** Models that generate new text.
* **Pre-Trained:** Models went through the process of learning from a massive amount of data. The prefix insinuates there is more room for fine tuning on specific tasks with additional training.
* **Transformer:**: A transformer is a specific kind of architectural model.

The original transformer that was introduced by the paper [Attention is All You Need](https://arxiv.org/abs/1706.03762) was intended to be used just for text translation. Current models like GPT are transformed-based model trained to take text as an input and produce a prediction for what comes next in a passage. That prediction takes the form of a probability distribution over many chunks of text that may follow.

Predicting the next word is not that different in this context from generating sentences if you think that a sentence is a sequence of words and we have a lot of examples of text that makes sense. So we can keep predicting the next word and adding it to the input to generate the next and so on. 

You may still wonder how do we get to word prediction to reasonable logic and more. First observe that GPT 2 did not work very well while there was a big step with GP3 (trained on a much much bigger corpus).

## High Level Preview on How data flows through a transformer
In broad strokes, when a transformer model generates the next words this is what happens:
* First, the input is broken up in little pieces called tokens (single or pieces of words, patches of images, etc)
* Each token is associated with a vector that encodes the meaning of that piece
* These vectors are passed through an **attention block** that modifies each vector based on the information of the other vectors to encode information about the sentence itself. 
* The **attention block** is responsible for finding which token in the context are relevant to update the vector (meaning) of the other tokens and how exactly they should be updated. 
* After that the vector pass through a **Multilayer Perceptron/Feed Forward Network**. I will come back about this later. But think about this block as asking questions about the vector and updating the value based on the answer. For example, one question could be "are we talking about a blue car?" or "does it feel rushed?". Note that in "Deep Learning style" these questions are not really asked by a developer but are learned during training. So the model learn what to ask based on what it has observed.
* Again in "Deep Learning Style" this process is repeated many times hoping that what makes the sentence the sentence has been baked into the last vector. We then use that vector to predict the next word (or better to produce a probability distribution from which we pick the next chunk of text that comes next, this is where temperature comes into play, a temperature of 0 always pick the most probable).
* **To make a tool like this into a chatbot**, you can add some text that establishes the setting such as "What follows is a conversation between a user and a helpful, knowledgeable AI assistant." (often called **system prompt**, add to it the user input and let the model predict a response.
* Note that there is an added step of training to make this work well (fine-tuning)

## Embedding
The model has a predefined vocabulary, some list of all possible tokens and the embedding matrix has a column for each of these, these columns determine what each token turns into.

$W_E$

## Attention Block


## Multi-Layer 