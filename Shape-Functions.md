There are currently two options for the shape function. The choice of shape function will return a variable ``shape_result'', which contains the weighting based on the distance between two particles.

*   ``_none_'' : shape\_result = 1
*   ``_flat\_top_'' : shape\_result $= \frac{1}{\Delta p} \Theta(0.5-|\xi|)$
*   ``_triangular_'' : shape\_result $= \frac{1}{\Delta p} (1-|\xi|)\Theta(1-|\xi|)$
