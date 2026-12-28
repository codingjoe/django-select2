##############
 Contributing
##############

Before you start editing the python code, you will need to make sure you
have binary dependencies installed:

.. code::

   # Debian
   sudo apt install -y gettext graphviz google-chrome-stable
   # macOS
   brew install -y gettext graphviz google-chrome-stable

You may run the tests via:

.. code::

   uv run pytest

Documentation pull requests welcome. The Sphinx documentation can be
compiled via:

.. code::

   uv run sphinx-build -W -b doctest -b html docs docs/_build/html

Bug reports welcome, even more so if they include a patch that fixes
the bug. Much more so if you start your patch by adding a failing unit
test, and fix the code until all unit tests pass.

The list of supported Django and Python version can be found in the CI
suite setup. Please make sure to verify that none of the linters or
tests failed, before you submit a patch for review.
