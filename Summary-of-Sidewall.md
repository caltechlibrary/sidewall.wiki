The basic goal of Sidewall is to provide a Python API that would be as natural as possible to Python programmers.  The main ideas to accomplish this are the following:

* Simple high-level interface
* Objects to represent results
* On-demand fetching of details via custom iterators
* Caching to avoid repeated API calls for same data
* Automatically dealing with API limits

Here are more details about these aspects of Sidewall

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

The form of the search query string that Sidewall can use is limited in ways described shortly.  The `query()` method returns an object that acts as a Python [iterator](https://docs.python.org/3.5/tutorial/classes.html#iterators)&mdash;you can iterate over the results, use `len()`, and do other operations.


Objects to represent results
----------------------------