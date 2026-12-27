.. _performance:

Performance
------------------------------------------------------------------------------

See the `benchmarks.py`_ file for a comparison of various query methods
and how much acceleration can be obtained from using Rtree.

.. _benchmarks.py: https://github.com/Toblerity/rtree/blob/main/benchmarks/benchmarks.py

There are a few simple things that will improve performance.

Use stream loading
..............................................................................

This will substantially (orders of magnitude in many cases) improve
performance over :py:meth:`~rtree.index.Index.insert` by allowing the data to
be pre-sorted

.. code-block:: pycon

   >>> from rtree import index
   >>> def generator_function(somedata):
   ...     for i, obj in enumerate(somedata):
   ...         yield (i, (obj.xmin, obj.ymin, obj.xmax, obj.ymax), obj)
   ...
   >>> r = index.Index(generator_function(somedata))  # doctest: +SKIP

After bulk loading the index, you can then insert additional records into
the index using :py:meth:`~rtree.index.Index.insert`

Store ids instead of objects
...............................................................................

Objects stored in the index are converted to JSON on insert and parsed again
when a query returns them. To avoid that work, store only integer ids in the
index and keep the objects in your own dictionary or database:

.. code-block:: pycon

    >>> from rtree import index
    >>> objects = {1: {"name": "first"}, 2: {"name": "second"}}
    >>> r = index.Index()
    >>> r.insert(1, (0, 0, 1, 1))
    >>> r.insert(2, (5, 5, 6, 6))
    >>> [objects[i] for i in r.intersection((0, 0, 2, 2))]
    [{'name': 'first'}]

This also lets you use objects that JSON cannot represent, or that are larger
than the 1024 bytes allowed for each stored object.

.. versionchanged:: 1.5.0

   Objects are stored as JSON. Earlier versions stored them with pickle, which
   is no longer supported. Indexes that contain pickled objects cannot be read
   by default.

Use objects="raw"
...............................................................................

In any :py:meth:`~rtree.index.Index.intersection` or
:py:meth:`~rtree.index.Index.nearest` or query, use ``objects="raw"`` keyword
argument:

.. code-block:: pycon

    >>> xmin, ymin, xmax, ymax = 0.0, 0.0, 1.0, 1.0
    >>> objs = r.intersection((xmin, ymin, xmax, ymax), objects="raw")


Adjust index properties
...............................................................................

Adjust :py:class:`rtree.index.Property` appropriate to your index.

   * Set your :py:data:`~rtree.index.Property.leaf_capacity` to a higher value
     than the default 100. 1000+ is fine for the default pagesize of 4096 in
     many cases.

   * Increase the :py:data:`~rtree.index.Property.fill_factor` to something
     near 0.9. Smaller fill factors mean more splitting, which means more
     nodes. This may be bad or good depending on your usage.

Limit dimensionality to the amount you need
...............................................................................

Don't use more dimensions than you actually need. If you only need 2, only use
two. Otherwise, you will waste lots of storage and add that many more floating
point comparisons for each query, search, and insert operation of the index.

Use the correct query method
...............................................................................

Use :py:meth:`~rtree.index.Index.count` if you only need a count and
:py:meth:`~rtree.index.Index.intersection` if you only need the ids.
Otherwise, lots of data may potentially be copied.  If possible also
make use of the bulk query methods suffixed with `_v`.
