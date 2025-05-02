AI models are designed with the input and output in mind. A few models are: **Artificial Neural Network** (ANN), **Convolutional Neural Networks** (CNN), **Recurrent Neural Networks** (RNN), **Natural Language Processing** (NLP). Neural networks got their start in the 1960s starting with the Perceptron and were inspired by biological neural networks / the brain. 

ANNs consist of three distinct layers: the input layer, the "hidden" layer, and the output layer. Each layer can consist of a variable number of nodes that accept the data inputted, bias the data (adding or subtracting a constant from it), pass the biased data through an "activation function" (something like `f(x) = max(0, x)` or the identity function `f(x) = x`), and give an output. Connections between these nodes dictate where the output goes, but it is usually passed on onto the next layer of nodes in the hidden layer until it reaches the output layer.

CNNs are an extension of ANNs where instead of the activation function, each node has a kernel ("filters") which transforms the inputted 2D data into an output. 

RNNs are also an extension of ANNs as a means to solve problems where sequential data needs to be considered. For example, this approach to creating a network can distinguish between genuine transactions and fraudulent transactions (to an extent) or activity recognition in video analysis.

NLPs are models specifically designed to process natural language. This classification is too broad to make a statement about the general structure as many are hybrids of differing models and incorporate design paradigms from others. But, the famous ones (as of 04/30/2025) are using **Transformers**, specifically Generative Pre-trained Transformers (GPT). The general idea behind them stems from the vectorization of words, doing matrix operations, and outputting a stream of tokens themselves.

[[Home]]

\- William Phomphakdee