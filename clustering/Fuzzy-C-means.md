## Input of the Algo
* Data X of shape n,d
* Number of clusters k 
* p the fuzzyness

## Init 
* Weights matrix w of size n,k initialized randomly with condition that ![f1]

## Computation of the centroids

Iterate while the centroids are changing :
* update the centroids : ![f2]
* update the weights : ![f3]

## Prediction
A data point is assigned a cluster given the probability given by the weight matrix



[f1]: https://render.githubusercontent.com/render/math?math=\sum_{j=0}^k%20w_{i,j}=1
[//]: <> ($ \sum_{j}^k w_{i,j} = 1 $)
[f2]:  https://render.githubusercontent.com/render/math?math=C_j=\dfrac{\sum_{i}^n%20w_{i,j}^p%20X_i}{\sum_{i}^n%20w_{i,j}^p}
[//]: <> ($ C_j = \dfrac{\sum_{i}^n w_{i,j}^p X_i}{\sum_{i}^n {i,j}^p} $)
[f3]: https://render.githubusercontent.com/render/math?math=w_ij=\dfrac{\dfrac{1}{dist\(X_i,C_j\)}^{\dfrac{1}{p-1}}}{\sum_l^k%20\dfrac{1}{dist\(X_i,C_l\)}^{\dfrac{1}{p-1}}} 
[//]: <> ($ w_ij = \dfrac{ \dfrac{1}{dist\(X_i,C_j\)}^{\dfrac{1}{p-1}}}{ \sum_l^k \dfrac{1}{dist\(X_i,C_l\)}^{\dfrac{1}{p-1}}} $)