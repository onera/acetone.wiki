The Transpose layer performs the concatenation of the input tensors alongside a given axis.

# How the layer works

**Inputs:**

- `T` list of tensor. The tensor $T_i=T[i]$ is of size $(N,C_{T,i},H_{T,i},W_{T,i})$


**Attributs:**

- `axis` (int): indicates the axis along which the concatenation should be performed.

**Outputs:**

- `Y` tensor of size $(N,C_Y,H_Y,W_Y)$

The size of the dimension corresponding to axis is the sum a of the size of the inputs, while the other are all equals.

*Example*:

If $axis=1$, $C_Y = \sum_{i} C_{T,i}$ and $\forall i,\ H_Y = H_{T,i}\ \ W_Y=W_{T,i}$

If $axis=2$, $H_Y = \sum_{i} H_{T,i}$ and $\forall i,\ C_Y = C_{T,i}\ \ W_Y=W_{T,i}$

If $axis=3$, $W_Y = \sum_{i} W_{T,i}$ and $\forall i,\ H_Y = H_{T,i}\ \ C_Y=C_{T,i}$


**Output's values computing:**

- indice $indice_Y=(z_Y,x_Y, y_Y)$ of the output tensor
- Find the coordinate in the input tensor : $(z_T,x_T,y_T) = (indice_Y[perm[1]],indice_Y[perm[2]],indice_Y[perm[3]])$
- Take the corresponding value: $Y(z_Y,x_Y, y_Y) = T(z_T,x_T,y_T)$
