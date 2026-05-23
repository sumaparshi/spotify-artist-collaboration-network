# Spotify Artist Collaboration Network 🎵

Graph-based analysis of Spotify artist collaborations using 
PySpark, NetworkX, and Machine Learning.

## What it does
- Constructs a collaboration network of 5,000+ top Spotify artists
- Computes 5 graph centrality metrics to identify influential artists
- Predicts artist popularity using Linear Regression
- Clusters artists into groups using K-Means

## Tech Stack
Python, PySpark, NetworkX, Pandas, Matplotlib,
Scikit-learn, Spark MLlib

## Key Features
- Graph centrality: Degree, Betweenness, Closeness, 
  Eigenvector, PageRank
- ML: Linear Regression (popularity prediction)
- Clustering: K-Means with Silhouette scoring (k=2 to 7)

## Dataset
Spotify graph dataset with nodes (artists) and 
edges (collaborations)
- Nodes: artist id, name, followers, popularity
- Edges: artist collaboration pairs

## How to run
pip install pyspark networkx pandas matplotlib
jupyter notebook Spotify_Graph_Analysis_Final.ipynb
