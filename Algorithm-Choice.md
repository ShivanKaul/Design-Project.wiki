## Algorithm Choice

Currently we're using SVM with RBF kernel. We're doing this because:

- Given that we have timestamped data, our number of samples is *way* more than the number of features. Gaussian kernels seem to perform well in such cases.
- Speed is not a problem for now - while it is a fair amount of data, by machine-learning standards it is tiny. Our Macbook Pros can handle it.  


https://stackoverflow.com/questions/34475245/sklearn-svm-svr-and-svc-getting-the-same-prediction-for-every-input