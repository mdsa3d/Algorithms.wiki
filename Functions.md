# Pdist() from SciPy

Python reference: https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.pdist.html

Python Sample:

```python
from scipy.spatial.distance import pdist
array = [[1,2], [3,4], [5,6], [7,8]]
pdist_array = pdist(array)
print(pdist_array)
```
```
output --> array([2.82842712, 5.65685425, 8.48528137, 2.82842712, 5.65685425, 2.82842712])
```

Julia translation:

```julia
using Distances
function pdist(x)
    dist = pairwise(Euclidean(), x, dims = 1)
    result = [dist[i,j] for i=1:size(dist)[1]-1 for j = i+1:size(dist)[2]]
    return result
end
array = [1 2; 3 4; 5 6; 7 8]
pairwise_distance = pdist(array)
print(pairwise_distance)
```
```
output --> [2.8284271247461903, 5.656854249492381, 8.48528137423857, 2.8284271247461903, 5.656854249492381, 2.8284271247461903]
```