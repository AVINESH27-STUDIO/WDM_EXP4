### EX4 Implementation of Cluster and Visitor Segmentation for Navigation patterns
### AIM: To implement Cluster and Visitor Segmentation for Navigation patterns in Python.
### Description:
<div align= "justify">Cluster visitor segmentation refers to the process of grouping or categorizing visitors to a website, 
  application, or physical location into distinct clusters or segments based on various characteristics or behaviors they exhibit. 
  This segmentation allows businesses or organizations to better understand their audience and tailor their strategies, marketing efforts, 
  or services to meet the specific needs and preferences of each cluster.</div>
  
### Procedure:
1) Read the CSV file: Use pd.read_csv to load the CSV file into a pandas DataFrame.
2) Define Age Groups by creating a dictionary containing age group conditions using Boolean conditions.
3) Segment Visitors by iterating through the dictionary and filter the visitors into respective age groups.
4) Visualize the result using matplotlib.

### Program:
```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("clustervisitor.csv")

X = df["Age"].values
k = 3

centroids = list(X[:k])

while True:
    clusters = [[] for _ in range(k)]
    labels = []

    for value in X:
        distances = [abs(value - c) for c in centroids]
        cluster = distances.index(min(distances))
        clusters[cluster].append(value)
        labels.append(cluster)

    new_centroids = []

    for cluster in clusters:
        if len(cluster) > 0:
            new_centroids.append(sum(cluster) / len(cluster))
        else:
            new_centroids.append(0)

    if new_centroids == centroids:
        break

    centroids = new_centroids

df["Cluster"] = labels

print("\nComplete Dataset\n")
print(df)

for i in range(k):
    print(f"\nCluster {i}\n")
    print(df[df["Cluster"] == i])



```
### Output:
<img width="791" height="752" alt="image" src="https://github.com/user-attachments/assets/fabcc0f0-2cfc-40ba-a76e-3f8da1f7ea1e" />
