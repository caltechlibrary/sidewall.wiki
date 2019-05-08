The results from a `dimensions.query()` call is in the form of Sidewall objects returned by a custom Sidewall iterator.  The iterator itself only takes care of issuing more queries to the Dimensions server when a given chunk of results has been consumed during iteration, and it implements a simple results cache.

The objects returned by the iterator are of classes such as `Author` and `Publication`.
