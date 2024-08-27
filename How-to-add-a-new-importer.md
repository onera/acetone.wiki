All the importer implemented in **AECTONE** can be found in the folder [format_importer](https://github.com/onera/acetone/tree/main/src/acetone_nnet/format_importer). 

# Add a new importer
Here are exposed the few steps to add a new importer:
- Create a new folder in [format_importer](https://github.com/onera/acetone/tree/main/src/acetone_nnet/format_importer) named `FormatName_importer`
- Create a file `parser_formatName.py` in this folder
- Add to this file a function `load_formatName` 
- Add your function to the global `parser` function


# The `load_formatName` function
The `load_formatName` function must follow the same pattern as the other loading function:

- Go through all the layers
    - Create the corresponding `Layer` object in **AECTONE**
    - Associate the object with it's parents/children
- Find the data type
- Find the data format
- Call the function [tri_topo](https://github.com/onera/acetone/blob/main/src/acetone_nnet/graph/graph_interpretor.py)
- Call the `find_output_str` of each layer
- Return at least 6 variables with types:
    - `list[Layer]` the list of **ACETONE** `Layer` object corresponding to the neural network
    - `str` a string describing the data type (float, double or int)
    - `type` the Python type corresponding to the previous string (float32, float64 or int32)
    - `str` a string describing the data format of the input (channels last or channels first)
    - `int` the nombre of path to open in the neural network
    - `dict[int,int]` a dictionary linking a layer to the variable in which it's output is going to be sorted


