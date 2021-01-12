# NMF (Non-negative matrix factorization)

## Theory
NMF (Non-negative matrix factorization) is a dimensionality reduction algorithm where a matrix **V** is factorized into two matrices **W** and **H** [1,2]. As the name indicates, NMF has the constraint that all elements in the three matrices are non-negative. Such non-negativity property could make it easier to inspect the resulting matrices. In general, the factorization of matrices is non-unique. And with the constraint of non-negativity, this problem does not have an exact solution generally. Thus, it is commonly used for numerical approximation. (https://en.wikipedia.org/wiki/Non-negative_matrix_factorization)


| ![space-1.jpg](https://upload.wikimedia.org/wikipedia/commons/f/f9/NMF.png) | 
|:--:| 
|Fig.1 The matrix V is represented by the two smaller matrices **W** and **H**, which, when multiplied, approximately reconstruct **V**. (Taken from [Wikipedia](https://en.wikipedia.org/wiki/Non-negative_matrix_factorization)) |

NMF contains a clustering property inherently. It automatically attempts to cluster the columns of the input data 

More specifically, the goal of NMF is to approximate <img src="https://latex.codecogs.com/png.latex?\mathbf&space;{V}&space;\simeq&space;\mathbf&space;{W}&space;\mathbf&space;{H}" title="\mathbf {V} \simeq \mathbf {W} \mathbf {H}" /> is to minimize the error function,

<img src="https://latex.codecogs.com/png.latex?\min&space;_{W,H}||V-WH||_{F}" title="\min _{W,H}||V-WH||_{F}" />, 

subject to 

<img src="https://latex.codecogs.com/png.latex?W\geq&space;0,H\geq&space;0" title="W\geq 0,H\geq 0" />


Since the clustering property of the NMF, it would be a great choice for image processing, recognition, and segmentation. It could be taken as a feature extractor, and it attempts to extract the "critical" features (with respect to the objective function). 

NMF is very useful as it is an unsupervised learning algorithm, i.e. it does not need the labeled data to learn! Many real-world problems are lack of labeled data, so NMF is a helpful tool! As for our prolblems, to find the neurons, NMF can locate the neuron areas based on the blinking pixels over time.

## Implementation with Python package
There is a user-friendly Python package to implement the NMF
- https://github.com/thunder-project/thunder
- https://github.com/thunder-project/thunder-extraction

We install the package into the machine by running the following commands:

```
$ pip install thunder-python
$ pip install thunder-extraction
```

#### Algorithm usage
```
NMF(k=5, max_iter=20, max_size='full', min_size=20, percentile=95, overlap=0.1)
```
where the above algorithm takes the following parameter,
- k = number of components to estimate per block
- max_iter = maximum number of algorithm iterations
- max_size = maximum size of each region
- min_size = minimum size for each region
- percentile = value for thresholding (higher means more thresholding)
- overlap = value for determining whether to merge (higher means fewer merges)

#### Algorithm API
```
algorithm.fit(data, opts)
```
Fits the algorithm to the data, which should be a collection of time-varying images. The optional arguments contains chunk_size and padding
- chunk_size = the size of each chunk in pixels, where a chunk is defined a subset of the image in space, including all time points
- padding: the amount by which to pad the chunks in each dimension

#### Model API
```
model.merge(overlap=0.5, max_iter=2, k_nearest=10)
```
- overlap = the value to merge overlapping regions in the model, by greedily comparing nearby regions and merging those that are similar to one another more than the specified value
- max_iter = maximum number of iterations to repeat the greedy merging process
- k_nearest = the number of k_nearest neighbors to speed up computation.

In this neuron finding problems, we varied different parameters and we found that tuning the chunk size seems to affect the combined score (precision, recall, inclusion, exclusion) effectively. Following are the tuning results,

![](https://github.com/dsp-uga/team-shirley-p3/blob/jiahao_develop/visualization/tuning.png)

## Reference
[1] Inderjit S. Dhillon; Suvrit Sra (2005). Generalized Nonnegative Matrix Approximations with Bregman Divergences. NIPS.

[2] Tandon, Rashish; Suvrit Sra (2010). "Sparse nonnegative matrix approximation: new formulations and algorithms". TR.
