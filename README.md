# ruby

A small collection of machine learning examples written in Ruby.

## Scripts

### `single neuron`

The simplest possible network: one neuron (weighted sum + bias through a
sigmoid) trained with gradient descent, in pure Ruby. It learns the AND
and OR gates — and the script explains why a single neuron can never
learn XOR.

```sh
ruby "single neuron"
```

### `neural network`

A feedforward neural network (2 inputs → 3 hidden neurons → 1 output) with
sigmoid activations and backpropagation, implemented in pure Ruby with no
dependencies. It trains on the classic XOR problem for 10,000 epochs and
prints the training error and final predictions.

```sh
ruby "neural network"
```

### `decision tree`

Trains an ID3 decision tree on SAT scores and predicts a text rating
("terrible" through "great") for a list of test scores.

Requires the [`decisiontree`](https://github.com/igrigorik/decisiontree) gem:

```sh
gem install decisiontree
ruby "decision tree"
```

### `sampling data for svm`

Builds the training and test data used by the SVM example: a handful of
short documents labeled spam / not-spam, a global word dictionary, and
binary feature vectors (1 if a document contains a word, 0 otherwise).

### `train svm`

Spam filtering with LIBSVM. Defines the SVM parameters, trains a model on
the feature vectors from `sampling data for svm`, and compares the
performance of four kernels (linear, polynomial, RBF, sigmoid) on the
training and test sets.

Requires the Ruby LIBSVM bindings (`SVM`), and expects the code from
`sampling data for svm` to be inserted where the comment indicates, so
that `labels`, `feature_vectors`, `test_labels`, and `test_vectors` are
defined before training.

## License

[MIT](LICENSE)
