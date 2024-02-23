# Transforms

**_Transformers Library helps us to create or use those shared models._**

Most basic functionality from the Transformers is the _pipeline_ . 
The pipeline has 3 parts into it, 
* Pre-processing : Pre-process the given input into understandable way of the targeted model.
* Model : That processes the pre-processed input and provides the result. This is most likely a pre-trained model. That model is already trained on a dataset.
* Post-processing: Converts the model result to into the understandable sentences.

## Transformers Architecture

The model is primarily composed of two blocks:

* Encoder (left): The encoder receives an input and builds a representation of it (its features). This means that the model is optimized to acquire understanding from the input.
* Decoder (right): The decoder uses the encoder’s representation (features) along with other inputs to generate a target sequence. This means that the model is optimized for generating outputs.

Each of these parts can be used independently, depending on the task:

* Encoder-only models: Good for tasks that require understanding of the input, such as sentence classification and named entity recognition.
* Decoder-only models: Good for generative tasks such as text generation.
* Encoder-decoder models or sequence-to-sequence models: Good for generative tasks that require an input, such as translation or summarization.

The below image represents the Encode-decoder models or sequence-to-sequence models:
![image](https://github.com/hareesh996/hugging_face_samples/assets/10321830/d459f3ec-e286-42e5-b229-5a67e2377751)

## Encoders
Encoder model only uses the encode of the Transformer model. At each stage, the attention layers can access all the words in the initial sentence. 

``
The pretraining of these models usually revolves around somehow corrupting a given sentence (for instance, by masking random words in it) and tasking the model with finding or reconstructing the initial sentence.
``

Encoder models are best suited for tasks requiring an understanding of the full sentence, such as sentence classification, named entity recognition (and more generally word classification), and extractive question answering.

## Decoder

Decoder models use only the decoder of a Transformer model. At each stage, for a given word the attention layers can only access the words positioned before it in the sentence. 

``
The pretraining of decoder models usually revolves around predicting the next word in the sentence.
``

These models are best suited for tasks involving text generation.

## Sequence to Sequence Models

Encoder-decoder models (also called sequence-to-sequence models) use both parts of the Transformer architecture. At each stage, the attention layers of the encoder can access all the words in the initial sentence, whereas the attention layers of the decoder can only access the words positioned before a given word in the input.

``
The pretraining of these models can be done using the objectives of encoder or decoder models, but usually involves something a bit more complex. For instance, [T5](https://huggingface.co/t5-base) is pretrained by replacing random spans of text (that can contain several words) with a single mask special word, and the objective is then to predict the text that this mask word replaces.
``

Sequence-to-sequence models are best suited for tasks revolving around generating new sentences depending on a given input, such as summarization, translation, or generative question answering.

