# t-SNE — Iris Dataset

t-SNE applied to the Iris dataset, reducing 4 features to 3D, 2D, and 1D embeddings with quantitative quality evaluation.

## t-SNE vs PCA

PCA finds directions of maximum variance, which preserves global structure well but can collapse nearby points that differ along low-variance dimensions. t-SNE takes a different approach: it models the probability that two points are neighbors in the original space and tries to reproduce those probabilities in the lower-dimensional embedding. The focus is on local structure — nearby points stay nearby — at the cost of global distances becoming less meaningful.

In practice, t-SNE tends to produce cleaner visual cluster separation than PCA, especially when the clusters are non-linear. The downside is that it's slower, non-deterministic, and the positions of clusters relative to each other in the plot don't carry reliable meaning.

## Quality Metrics

Trustworthiness and Continuity (k = 5 neighbors) measure how well local structure is preserved. Trustworthiness penalizes cases where distant points in the original space become neighbors in the embedding; Continuity penalizes the reverse.

| Embedding | Trustworthiness | Continuity |
|-----------|-----------------|------------|
| 3D | 0.9962 | 0.9969 |
| 2D | 0.9881 | 0.9893 |
| 1D | 0.9602 | 0.9629 |

All three score above 0.96, which indicates the local neighborhood structure of the Iris data is well-preserved even at 1D.

![2D t-SNE](output/tsne_iris_2d_comparison.png)

The 2D embedding shows clean separation for Setosa and good but imperfect separation between Versicolor and Virginica — which reflects their actual overlap in the original 4D space. PCA on the same data shows a similar boundary, but the t-SNE clusters are tighter.

![3D t-SNE](output/tsne_iris_3d_comparison.png)

![1D t-SNE](output/tsne_iris_1d_comparison.png)
