The Transpose layer performs the transposition of the input tensor according to the attributs.

# How the layer works

**Inputs:**

- `T` tensor of size $(N,C_T,H_T,W_T)$


**Attributs:**

- `perm` (list[int]): indicate how to permute the dimension. Its length must be equal to the rank of `T` (4).

**Outputs:**

- `Y` tensor of size $(N,C_Y,H_Y,W_Y)$

**Output's values computing:**

Three loops go through all the elements of the input and place them into a temporary tensor, whose values are then stored in the output.

The permutation is done in the first loop, by the choice of the indices at which the elements are taken to be placed in the temporary tensor.
