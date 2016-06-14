The main piece of code for the site is in burlesque-name.js, which contains the code for a BurlesqueName object. There are a large number of arrays attached to this object, and here's a description of each one, should you wish to add additional names to any of these variables.

* alphaNoun -- a 26-item Array containing a comma-separated list of nouns that can describe a dancer, from "Arse-Shaker" to "Zipper-Puller".
* alphaAdj -- a 26-item Array containing a comma-separated list of adjectives that can describe a dancer, from "Ample" to "Zaftig".
* frenchFname -- an Array of first names that sound French.
* frenchLname -- an Array of last names that sound French.
* objectFname -- an Array of first names that are objects. (Also includes a couple of proper names, like "Jezebel" and "Messalina", because they didn't fit anywhere else.)
* objectLname -- an Array of last names that are objects or abstract concepts like "Delight" or "Mature". 
* wildLname -- seems to be an Array similar to objectLname. May be folded into that array in the future.
* punFname -- the first name Array used for punny burlesque names.
* punLname -- the last name Array used for punny names.
* alphaFname -- a 26-item Array containing a comma-separated list of first names, sorted by letter.
* placename -- a 26-item Array containing a comma-separated list of (mostly) North American cities and states, sorted by letter.
* honorific -- an Array of random titles that may be bestowed upon a burlesque dancer, from "Madame" to "Li'l".

If you are adapting the code by adding new items into these lists, simply follow the descriptions above to determine where your additions should go. Any Arrays that contain comma-separated lists should obviously be updated with your additions in a similar format in whatever letter they fall under.

Note that some items in the lists are listed under the letter which the starting consonant sounds like (i.e., "Knoxville" is placed in the "N" list of place names). This is done because it makes the resulting name sound better. 

## namelist Array

The namelist Array is a collection of anonymous functions that each generate a single burlesque name, using any of the above-listed arrays. The result is passed back in a two-element Array; the second item in the array is the size of the namespace that the function is using (that is, a number representing the total number of possible names that that function could generate). This is used in reporting statistics on the front page, to alert users how big the namespace is.

## Cached Names

When a BurlesqueName object is instantiated it kicks off a window.SetTimeout thread that fills up an array with random names. This is to provide a minimum of response time when your program calls the object. Use the *cachedname* function instead of *name* to grab a cached name.