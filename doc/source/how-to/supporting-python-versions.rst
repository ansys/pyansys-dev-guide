Python versions
===============

Like other programming languages, Python evolves with time. New
features get added to the language, and other features get deprecated. For
more information, see `Status of Python versions
<https://devguide.python.org/versions/#versions>`_ in the *Python
Developer's Guide*.

The table of python supported versions is available in the `supported Python versions
<https://docs.pyansys.com/version/dev/getting-started/prerequisites.html#supported-python-versions>`_ section of the PyAnsys documentation.

.. admonition:: Consider supporting stable Python versions.

   Python versions labeled as ``stable`` receive only security
   fixes. Versions labeled as ``dev`` are still receiving bug fixes.

Expect stable versions to be the most commonly used Python versions. Some
packages like `NumPy`_ drop support for older versions of
Python earlier than their end of life (EOL) as outlined in `NEP 29
<https://numpy.org/neps/nep-0029-deprecation_policy.html#support-table>`_.

You can still install an older version from PyPI using `pip`_ as
your package manager. When ``pip`` is used, it installs the most recent
version of the library that supports your version of Python. You
can enforce a minimum-required Python version within the ``pyproject.toml`` file with
this code:

.. code:: python

    [project]
    name = "my_package_name"
    requires - python = ">=3.12,<4"
    [...]


This helps ``pip`` to know which versions of your library
support which versions of Python.

Verify Python support
---------------------

The best way to validate whether a Python library supports a version of Python
is by :ref:`continuous_integration`. An example GitHub workflow testing Python
3.11 through Python 3.15 on Windows and Linux would start like this:

.. code-block:: yaml
   :linenos:
   :emphasize-lines: 8, 13

   jobs:
     tests:
       name: "Tests"
       runs-on: ${{ matrix.os }}
       strategy:
         matrix:
           os: [windows-latest, ubuntu-latest]
           python-version: ['3.11', '3.12', '3.13', '3.14', '3.15']
       steps:
         - name: "Run tests using pytest"
           run: ansys/actions/test-pytest@v8
           with:
             python-version: ${{ matrix.python-version }}

The workflow would then list the tests to run.
