The resize layers change the size of the input tensor be performing an interpolation of input's elements to find the output's elements.

# How the layer works 

**Inputs:**
- T tensor of size $(N,C_T,H_T,W_T)$
- List indicating the output size. Either:
    - $scales$ list of real factors by which to multiply T's dimensions
    - $sizes$ list of the output tensor's dimensions
- (optional) $roi$ 1D tensor given as [start1, ..., startN, end1, ..., endN] (used in one case specified later). Those values are normalized in tensor T's coordinates. 

**Outputs:**
- Y tensor of size $(N,C_Y,H_Y,W_Y)$

If $scales$ is an input, $(N,C_Y,H_Y,W_Y) = (N . scales[0],C_T . scales[1],H_T . scales[2],W_T.scales[3])$

Otherwise, $sizes$ must be in the inputs, then $(N,C_Y,H_Y,W_Y) = (sizes[0],sizes[1],sizes[2],sizes[3])$