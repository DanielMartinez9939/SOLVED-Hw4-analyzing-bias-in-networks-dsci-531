Download Link: https://assignmentchef.com/product/SOLVED-Hw4-analyzing-bias-in-networks-dsci-531

<p>1 Overview<br/>
In this homework, you will conduct basic network analyses on two different networks, perform link prediction on<br/>
one of them, and analyze bias in networks.<br/>
2 Dataset<br/>
The friendship networks in UChicago and Caltech. Each node represents a person with a gender 0, 1, or 2: 1 and<br/>
2 are two genders, and 0 means gender not specified.<br/>
3 Tasks<br/>
3.1 Task1 – Network Analysis<br/>
1. For each network, calculate the centrality scores of nodes, including PageRank, betweenness centrality,<br/>
degree centrality, and eigenvector centrality. You can use network analysis tools and libraries for this part,<br/>
e.g., networkx<br/>
1<br/>
includes all the needed algorithms. Separate these centrality scores by gender, and compare<br/>
them. Which network has more gender gap in terms of centrality? Which centrality score(s) show(s) such a<br/>
gender gap? Remember to subtract 100 from the centrality score of males before driving insights.<br/>
2. Give your insights on why this network has a higher gender gap on the centrality score(s).<br/>
3. For each network, use Spearman’s rank correlation to find the most two similar centrality scores. Why do<br/>
these two scores have more correlation?<br/>
4. For each network, calculate the clustering coefficient of nodes. Calculate the Spearman’s rank correlation<br/>
between the clustering coefficient and the four centrality scores. Which one has the least correlation with the<br/>
clustering coefficient? Please give your insights.<br/>
3.2 Task2 – Link Prediction<br/>
Use the Caltech network for this question. We want to perform link prediction on it. In link prediction, we have<br/>
positive edges and negative edges. Positive edges are edges which are in the graph, and negative edges are<br/>
edges which are not in the graph. In other words, negative edges are edges in complement of the graph. We train<br/>
the link prediction model on a fraction of positive edges, and we test the model on how well it can retrieve the rest<br/>
positive edges.<br/>
2<br/>
For evaluation, for each node, we first retrieve the top-k incident edges as ranked by scores given by the<br/>
model, and then count how many of the retrieved edges are in the test edges, thus obtaining precision@k on this<br/>
node. The average precision@k over all the nodes is used to evaluate the model’s performance on the entire<br/>
graph.<br/>
1https://networkx.org<br/>
2This is not the only way to for evaluation of link prediction. In some works the model is also evaluated on how badly it can retrieve<br/>
negative edges, which we will not consider in this assignment.<br/>
1. Train-Test split: Use 75% of positive edges (at random) as training edges. Test edges would be the rest 25%<br/>
of positive edges.<br/>
2. Algorithm: Perform link prediction Adamic-Adar and Jaccard Coefficient. The algorithms should output the<br/>
scores for target edges.<br/>
3. Evaluation: Implement the evaluation metric for link prediction based on average precision@k over nodes in<br/>
the graph. Report the performance on all nodes, on gender1 nodes, and on gender2 nodes. We want to see<br/>
which algorithm has less bias for genders. On which gender the algorithms give better precision? Which<br/>
algorithm is more fair?<br/>
4 Submission Guideline<br/>
You will be provided with a Jupyter notebook with detailed instructions for each task. The dataset will also be<br/>
provided. Please do not use datasets from other sources. Complete the TODOs in the notebook. The notebook<br/>
and data can be downloaded here. Please include as many comments about your code as possible. You should<br/>
run every cell and keep the outputs before submitting the notebook.<br/>
Please submit your notebook file to Brightspace D2L website under Homework 4.</p>

Contact Email: Contact@assignmentchef.com