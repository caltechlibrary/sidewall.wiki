The basic goal of Sidewall is to provide a Python API that would be as natural as possible to Python programmers.  The main ideas to accomplish this are the following:

* Simple high-level interface
* Objects to represent results
* On-demand fetching of details via custom iterators

In addition to these main features, Sidewall also caches results to reduce the number of API calls made to Dimensions, and takes care of dealing with the API rate limits as needed.  

Simple high-level interface to Dimensions
-----------------------------------------

The main interface in Sidewall is provided by a module called `dimensions`.  You get it by simply doing the following after installing Sidewall:

```python
import sidewall
from sidewall import dimensions
```

Doing a query requires only 2 things: logging in, and calling the `query()` function in Sidewall.  There are multiple ways of supplying user credentials to Sidewall to log in to Dimensions. The most secure and more convenient way is to invoke the `login()` method without any arguments:

```python
dimensions.login()
```

When done this way, Sidewall will use the operating system's keyring/keychain functionality (via [keyring](https://github.com/jaraco/keyring)) to get the user name and password.  If the information does not exist from a previous call to `dimensions.login()`, Sidewall will ask you for the user name and password interactively, and then store it in the keyring/keychain for next time.  Alternatively, you can supply values for the keyword arguments `username` and `password` in the call to `dimensions.login()`.

To query Dimensions for data after having logged in, Sidewall defines a method, `query()`, which you can use to run a search in Dimensions and get back results.  The method takes a single argument, a string.  Here is an example:

```python
results = dimensions.query('search publications for "SBML" return publications')
```

The `query()` method returns an object that acts as a Python [iterator](https://docs.python.org/3.5/tutorial/classes.html#iterators)&mdash;you can iterate over the results, use `len()`, and do other operations.  This iterator will (if iterated) obtain all the results for a given Dimensions query, up to the limit of 50,000 imposed by the Dimensions API.  If you want to limit the number of results, set a value for the keyword argument `limit_results` to `query(...)`.

Objects to represent results
----------------------------

The items returned by the iterator will be Sidewall objects corresponding to record types in Dimensions.  The specific classes of objects returned will correspond to the type of record expressed in the tail end of the query handed to `query()`.  For example, a query that ends in `return publications` will produce Sidewall `Publications` objects; a query that ends in `return researchers` will produce Sidewall `Researcher` objects; and so on.

The following is a complete example of using Sidewall to search for publications containing thes string "SBML", and then printing the year and DOI for each such publication found:

```python
import sidewall
from sidewall import dimensions

dimensions.login()
results = dimensions.query('search publications for "SBML" return publications')

print('Total found: {}'.format(len(results)))
for pub in results:
    print('{}: {}'.format(pub.year, pub.doi))
```


On-demand fetching of details via custom iterators
--------------------------------------------------

The object returned by `dimensions.query()` is a custom Python iterator.  The iterator itself is an object class called `queryresults`, defined near the bottom of the file [`dimensions.py`](https://github.com/caltechlibrary/sidewall/blob/master/sidewall/dimensions.py).  Under the hood, it takes care of fetching data from Dimensions as needed.  It does this in chunks of (by default) 100 records at a time; this can be adjusted by a keyword argument to `query()`.

The iterator object itself is relatively simple: it implements the caching of results, and automatically calls the user's query with a `skip X` to get the next chunk of results after a given chunk has been iterated.

Caching is implemented via a simple scheme, whereby Sidewall stores the results of queries (both user-generated and the internal queries it performs to flesh out data objects).  This storage only happens in a given session; the data is not persisted to disk.

