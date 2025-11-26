# Link Prediction in Complex Networks - Mini Project

## Project Overview

This project implements a system for **predicting missing links in complex networks** using similarity-based metrics. The implementation evaluates three different similarity measures across four network datasets.

## Objective

Develop and evaluate a system that estimates the probability of missing or future connections between nodes in a network based on topological properties of the existing graph structure.

## Datasets

The project uses four network datasets:
- **BUP** - Small network (105 nodes)
- **CEG** - Medium network
- **CGS** - Large network
- **HMT** - Large network

Each dataset is split into:
- **Training set (80%)**: Used to build the graph and calculate similarities
- **Test set (20%)**: Used to evaluate prediction accuracy

##  Similarity Metrics Implemented

### 1. Common Neighbors (CN)
```
S^CN_xy = |Γ(x) ∩ Γ(y)|
```
Counts the number of shared neighbors between two nodes.

### 2. Jaccard Index (JI)
```
S^JI_xy = |Γ(x) ∩ Γ(y)| / |Γ(x) ∪ Γ(y)|
```
Normalizes common neighbors by the total number of unique neighbors.

### 3. Local Affinity Structure Index (LAS)
```
S^LAS_xy = |Γ(x) ∩ Γ(y)| / |Γ(x)| + |Γ(x) ∩ Γ(y)| / |Γ(y)|
```
Considers bidirectional affinity between nodes.

##  Evaluation Metrics

- **Precision**: TP / (TP + FP)
  - Percentage of correct predictions among all predicted links
  
- **Accuracy**: (TP + TN) / (TP + TN + FP + FN)
  - Overall correctness of predictions

##  How to Run

### Prerequisites
```bash
pip install networkx numpy pandas matplotlib
```

### Execution
1. Open `mini_project.ipynb` in Jupyter Notebook or JupyterLab
2. Run all cells sequentially (Cell → Run All)
3. Results will be displayed in the notebook with visualizations

### Alternative: Run in VS Code
- Open the notebook in VS Code with Jupyter extension
- Click "Run All" button

##  Project Structure

```
Network/
├── mini_project.ipynb          # Main implementation notebook
├── README.md                   # This file
├── BUP_train.net              # BUP training data
├── BUP_test.net               # BUP test data
├── CEG_train.net              # CEG training data
├── CEG_test.net               # CEG test data
├── CGS_train.net              # CGS training data
├── CGS_test.net               # CGS test data
├── HMT_train.net              # HMT training data
├── HMT_test.net               # HMT test data
├── comparison_charts.png       # Generated visualization
└── implementation_process.png  # Generated flowchart
```

##  Implementation Steps

The notebook follows these steps:

1. **Import Libraries** - NetworkX, NumPy, Pandas, Matplotlib
2. **Load Data** - Parse .net files (Pajek format)
3. **Construct Graphs** - Build undirected graphs from training edges
4. **Generate Candidates** - Identify unconnected node pairs
5. **Calculate Similarities** - Apply CN, JI, and LAS metrics
6. **Normalize Scores** - Min-max normalization to [0, 1]
7. **Apply Thresholds** - Test with thresholds: 0.1, 0.2, ..., 1.0
8. **Evaluate Predictions** - Confusion matrix, Precision, Accuracy
9. **Compare Results** - Analyze performance across datasets
10. **Visualize** - Generate comparison charts and diagrams

##  Expected Output

The notebook generates:

### Tables
- **Precision Average Table**: Average precision for each metric and dataset
- **Accuracy Average Table**: Average accuracy for each metric and dataset
- **Detailed Results**: Threshold-by-threshold breakdown

### Visualizations
- **Comparison Charts**: Bar charts comparing metrics across datasets
- **Implementation Process**: Flowchart showing the complete pipeline

### Analysis
- Best similarity measure for each dataset
- Performance observations and recommendations

##  Key Features

 **Comprehensive Comments**: Every function and step is thoroughly documented  
 **Modular Design**: Reusable functions for each component  
 **Multiple Metrics**: Three different similarity approaches  
 **Threshold Analysis**: Tests 10 different threshold values  
 **Visual Results**: Charts and diagrams for easy interpretation  
 **Complete Pipeline**: End-to-end implementation from data to conclusions  

## Code Highlights

### Data Loading
```python
def load_network_data(filename):
    """Load network data from Pajek .net file"""
    # Parses vertices and edges sections
    # Returns nodes list and edges list
```

### Similarity Calculation
```python
def common_neighbors(G, node_x, node_y):
    """Calculate Common Neighbors similarity"""
    neighbors_x = set(G.neighbors(node_x))
    neighbors_y = set(G.neighbors(node_y))
    return len(neighbors_x.intersection(neighbors_y))
```

### Evaluation
```python
def evaluate_predictions(predicted_edges, test_edges, all_pairs):
    """Calculate confusion matrix and metrics"""
    # Returns TP, FP, TN, FN, Precision, Accuracy
```

## Educational Value

This project demonstrates:
- Graph theory and network analysis
- Link prediction algorithms
- Similarity metrics in networks
- Machine learning evaluation (confusion matrix)
- Data visualization techniques
- Scientific computing with Python

##  References

- **Common Neighbors**: Liben-Nowell and Kleinberg, 2007
- **Jaccard Index**: Liben-Nowell and Kleinberg, 2007
- **Local Affinity Structure**: Sun et al., 2017
- **Evaluation Metrics**: Martinez et al., 2016

##  Author

Created for the Programming Fundamentals and Techniques course  
Ministry of Higher Education and Scientific Research, Algeria

##  License

This project is for educational purposes.

---

**Note**: Make sure all dataset files (.net files) are in the same directory as the notebook before running.
