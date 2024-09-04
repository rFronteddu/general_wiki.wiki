# Generative Pre-Trained Transformer
[GPT](https://www.3blue1brown.com/lessons/gpt), [Attention is All You Need](https://arxiv.org/abs/1706.03762)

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
The model has a predefined vocabulary, some list of all possible tokens and the embedding matrix has a column for each of these, these columns determine what each token turns into. We label it $W_E$ and it is the first weight matrix encountered, its values begin random but are then changed/learned based on data. The model learns relationship between tokens during training that can then be used to encode/embed inputs.

Understand that the embeddings do not represent singular tokens, the try to embed the general context of a token. The model can change this embedding to encodes into each other meanings based on the training data. This is also geometrically "balanced" during training by the model. That is why dimensions shouldn't be taken singularly to figure out what they express. The relationship is the important thing.

The meaning of a token is often determined by other tokens that may be far away (think about describing something and then giving it a name). The model needs then a component to figure out what are the parts of the input that are relevant to obtain a better prediction.

Initially $W_E$ only encodes the tokens. Though subsequent layers the model will attempt change this so that tokens influence each other.

An embedding initially encodes all possible meaning of a word that the model as learnt.

The aim of a transformer is to progressively adjust these embeddings so they don't merely encode an individual word but instead they bake in some much richer contextual meaning.

## Attention Block
The network can only process a subset of the tokens at a time, known as **context size** (GP3 for example had ~2K tokens). The context size limits the size of the input the model can use to make a prediction.

The attention block enable to move information encoded in one embedding to that of another (potentially far away, and potentially with information that is much richer than a single word).

### Single-headed attention
* Initially, each embedding only encodes the meaning of each specific token regardless of context and the position of each word.
* Imagine wanting to create another embedding that bakes nouns and adjectives present in the input together.
* Imagine each noun asking whether there is any adjective in front of it. Two other tokes may be able to say yes to this. 
* This question is encoded in a weight vector that the model learnt. By multiplying the embeddings and these weights we obtain a representation of the question called **Query Vector**.
* In reality, in deep-learning style, the question doesn't have a single objectives but it is trying to optimize a number of aspects/question of the problem that will help the model make better predictions.

* There is also a second matrix called Key Matrix that we multiply with the embeddings to obtain the **Key Vector.** This Vector tries to potentially answer the previous question.
* The more the Key of an embedding matches the Question of an embedding the more the first embedding answer to the question of the second. If we do the dot product between the two, the higher the product the more they match, or in lingo **the first embedding attends (if they are related) to the second**.

We get a vector that tells us how relevant is each token in updating the meaning of another token.

Finally we have another Vector called the **Value Matrix** that is used to modify an embedding that attends to a question.

### Multi-headed attention
The single-head attention process is done in parallel multiple times. By running many attention blocks in parallel, the model can learn many ways in which the context changes the meaning of tokens.

## Multi-Layer Perception
Although a full mechanism on how fact as stored remains unsolved, there are some interesting partial results. Including the high level conclusion that the facts seem to live inside a very specific part of these networks known fancifully as the Multi-Layer Perceptron (MLP).

The previous block allowed input tokens to pass information between one-another. Next is the MLP.

By passing through several of Attention and MLP blocks the hope is that the input will have soaked enough context from other tokens in the context and from the "general knowledge" baked into the model through training that it can be used to make a prediction of on what token comes next.

A majority of the model parameters live inside the MLP blocks.

To get an intuitive understanding, consider the embedding space where
* There is the idea of the first name Michael (if we are on that vector we encode the idea of Michael more or less based on the vector magnitude).
* There is an idea on a perpendicular direction of the last name Jordan.
* There is another direction that represents the idea of Basketball.

If we have an input vector with full name Michael Jordan, the dot product of the idea of Michael and Jordan should be close to 1 after the attention block.

By going through the MLP block, we can add to that resulting vector knowledge that the model was trained on, such as that Michael Jordan is associated with the idea of Basketball.

This is done in parallel for all the outputs of the Multi-attention block adding a variety of information.

## Unembedding
The unembedding matrix $W_U$ has a row for each token in the vocabulary and each row has the same number of elements as the embedding dimension. 

## SoftMax
* SoftMax is a standard way to take an arbitrary list of numbers in a probability distribution in such a way that the largest values end up closer to 1.`
* Takes the unembedding map and creates the probability distribution.

