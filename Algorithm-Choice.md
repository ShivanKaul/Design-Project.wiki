## Algorithm Choice

Currently we're using SVM with RBF kernel. We're doing this because:

- Given that we have timestamped data, our number of samples is *way* more than the number of features. Gaussian kernels seem to perform well in such cases.
- Speed is not a problem for now - while it is a fair amount of data, by machine-learning standards it is tiny. Our Macbook Pros can handle it.  

> Intuitively, the gamma parameter defines how far the influence of a single training example reaches, with low values meaning ‘far’ and high values meaning ‘close’. The gamma parameters can be seen as the inverse of the radius of influence of samples selected by the model as support vectors.
> The C parameter trades off misclassification of training examples against simplicity of the decision surface. A low C makes the decision surface smooth, while a high C aims at classifying all training examples correctly by giving the model freedom to select more samples as support vectors.  ([Sci-Kit documentation](http://scikit-learn.org/stable/auto_examples/svm/plot_rbf_parameters.html))

We ran a GridSearch, and we've chosen C = 10, and gamma = 0.1







https://stackoverflow.com/questions/34475245/sklearn-svm-svr-and-svc-getting-the-same-prediction-for-every-input