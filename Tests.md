The tests in **ACETONE** are here to ensure that all the functionalities implemented are functioning correctly.

Three main categories of tests are currently available on the repository:

- [Installation tests](https://github.com/onera/acetone/tree/main/tests/check_installation)
- [Importer tests](https://github.com/onera/acetone/tree/main/tests/tests_importer)
- [Inference tests](https://github.com/onera/acetone/tree/main/tests/tests_inference)

 # Installation tests

These tests are designed to check that the package has been installed correctly.

One just has to download the folder and run the python file. The script will import the package, create a few layers, and generate come code in a temporary file.

# Importer tests

These tests are designed to check that the models are correctly imported inside **ACETONE**.

The tests are all following the following steps:
- Creating or importing a model
- Loading the model in **ACETONE** using direct importation
- Loading the model in **ACETONE** using a saved file
- Comparing the layers in both representations
Both representations are supposed to be strictly identicals.


The test are implemented using a custome `unittest` TestCase defining the comaprison functions.

Cf [unittest documentation](https://docs.python.org/3/library/unittest.html) to run the test in a terminal.

# Inference tests

These tests are designed to check the implementation of **ACETONE**

The tests are all following the following steps:
- Creating or importing a model
- Computing the inference value of the reference (mainly **Keras** or **ONNX**)
- Computing **ACETONE**'s inference value
- Comparing both values

To take into account the digital uncertainty, a margin is use for the comaprison:
  - $\approx 1e-06$ for `float32`
  - $\approx 1e-10$ for `float64`



The test are implemented using a custome `unittest` TestCase defining the comaprison functions.

Cf [unittest documentation](https://docs.python.org/3/library/unittest.html) to run the test in a terminal.
