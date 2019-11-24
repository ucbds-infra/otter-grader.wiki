### Instantiating the Autograder

Otter has functionality to allow it to be used in Jupyter Notebooks to allow students to check their progress against tests distributed with the notebook. This functionality is encapsulated in the `otter.Notebook` class which allows you to run tests as you go through the notebook. When this class is initialized, it automatically assumes that the tests are located in the `tests` subdirectory of the directory that contains the notebook, e.g.

```
lab01
| - lab01.ipynb
| tests
  | - q1.py
  | - q2.py
  ...
```

To initialize the class, simply import it and create an instance:

```python
import otter
grader = otter.Notebook()
```

To use a custom directory of tests, pass it as the argument to the `Notebook` constructor:

```python
import otter
grader = otter.Notebook("/path/to/your/tests")
```

### Checking Questions and Exporting

To run a test case, use the `Notebook.check` function, which takes the test name as its argument. For example, if I wanted to run the test located in `tests/q1_1.py`, I would call

```python
grader.check("q1_1")
```

Note the lack of the `.py` extension; `Notebook.check` automatically adds this when finding the test case. For student convenience, it is possible to run all questions at once using `Notebook.check_all`:

```python
grader.check_all()
```

Although it is possible to export manual submission PDFs from the command line usage of otter, the `Notebook` API includes a method that exports the notebook for each student so that they can submit these themselves. This functionality is included because generating all PDFs at once requires a significant amount of time. To have students export their own notebooks, add the cell below to the notebook.

```python
grader.export("/path/to/notebook")
```

For example, if I was working in a notebook called `lab01.ipynb`, my call to `Notebook.export` would be

```python
grader.export("lab01.ipynb")
```

This will create a file called `lab01.pdf` in the notebook's directory which students can submit. For more information on how nb2pdf filters cells, see the [Notebook Design](#notebook-design-pdf-generation) section.
