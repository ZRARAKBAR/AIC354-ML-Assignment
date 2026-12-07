# Methodology

## Common workflow
Each notebook imports libraries, inspects or generates data, selects features, preprocesses data, fits the algorithm, evaluates outputs, visualizes results and discusses limitations.

## K-Means
K-Means is unsupervised. Customer behaviour features are standardized before clustering. Candidate K values are compared using inertia (elbow method) and silhouette score. These are selection aids, not proof that one K is universally correct.

## DBSCAN
DBSCAN identifies dense groups and labels isolated points as noise. The demonstration coordinates use a local Cartesian coordinate system in kilometres, not literal GPS latitude/longitude. Thus `eps` is in kilometres. For real latitude/longitude, use a geodesic distance such as haversine with coordinates converted to radians.

## Hierarchical clustering
Agglomerative clustering begins with individual observations and repeatedly merges groups. A dendrogram displays merge distances. Single linkage uses the minimum pairwise distance between groups and may create chaining; complete linkage uses the maximum pairwise distance and tends to form more compact groups.

## ANN student classification
A feed-forward multilayer perceptron uses attendance, assignment marks, quiz marks and study hours. Forward propagation produces a probability. Binary cross-entropy measures prediction error. Backpropagation calculates gradients with respect to weights and biases; an optimizer updates them.

## ANN image classification
PneumoniaMNIST is a public educational chest X-ray benchmark with normal and pneumonia labels. Images are normalized and passed to a compact dense neural network. Results are evaluated on its provided test split. It is not a clinical diagnostic system.
