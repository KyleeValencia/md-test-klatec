 

The Matrix-Tree Theorem and Algebraic Graph Theory
==================================================

Exported on: 4/16/2026, 11:03:10 AM

Module 2.3: The Matrix-Tree TheoremThis module details the mathematical framework for counting the number of spanning trees in a graph using algebraic representations, specifically the Laplacian matrix. It also explores extensions to directed graphs and the relationship between matrix traces and cycles.

\--------------------------------------------------------------------------------

1\. Kirchhoff’s Matrix-Tree Theorem for Spanning Trees✅ DefinitionA **spanning tree** of a connected graph G is a subgraph that is a tree and includes all the vertices of G. The **Matrix-Tree Theorem** provides a way to calculate the total number of distinct spanning trees, denoted as t(G), using the graph’s Laplacian matrix.

🛠 The FormulaThe number of spanning trees t(G) can be calculated in two primary ways:

*   **Cofactor Method:** Let L be the Laplacian matrix of a connected simple graph G where L\=D−A. The number of spanning trees is equal to any cofactor of L.
    *   Specifically: t(G)\=det(Li​), where Li​ is the (n−1)×(n−1) matrix obtained by deleting the i\-th row and i\-th column of L.*   **Eigenvalue Method:** If 0\=λ1​≤λ2​≤⋯≤λn​ are the eigenvalues of the Laplacian matrix L, then: $t(G) = \\frac{1}{n} (\\lambda\_2 \\times \\lambda\_3 \\times \\dots \\times \\lambda\_n) \\text{$$}$

\-------------------------------------------------------------------------------- 2\. Math Tutorial: Solving Spanning Trees Step-by-StepProblem: Given a triangle graph K3​ (3 nodes, each connected to the other two), calculate the number of spanning trees t(G).Step 1: Construct the Adjacency Matrix (A**)** For K3​, every node is connected to every other node. $A = \\begin{bmatrix} 0 & 1 & 1 \\\\ 1 & 0 & 1 \\\\ 1 & 1 & 0 \\end{bmatrix} \\text{$$}$Step 2: Construct the Degree Matrix (D**)** Each vertex has a degree of 2. $D = \\begin{bmatrix} 2 & 0 & 0 \\\\ 0 & 2 & 0 \\\\ 0 & 0 & 2 \\end{bmatrix} \\text{$$}$Step 3: Compute the Laplacian Matrix (L\=D−A**)** L\=![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M403 1759 V84 H666 V0 H319 V1759 v0 v1759 h347 v-84
H403z M403 1759 V0 H319 V1759 v0 v1759 h84z"></path></svg>)​200​020​002​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M347 1759 V0 H0 V84 H263 V1759 v0 v1759 H0 v84 H347z
M347 1759 V0 H263 V1759 v0 v1759 h84z"></path></svg>)​−![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M403 1759 V84 H666 V0 H319 V1759 v0 v1759 h347 v-84
H403z M403 1759 V0 H319 V1759 v0 v1759 h84z"></path></svg>)​011​101​110​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M347 1759 V0 H0 V84 H263 V1759 v0 v1759 H0 v84 H347z
M347 1759 V0 H263 V1759 v0 v1759 h84z"></path></svg>)​ $L = \\begin{bmatrix} 2 & -1 & -1 \\\\ -1 & 2 & -1 \\\\ -1 & -1 & 2 \\end{bmatrix} \\text{$$}$Step 4: Apply the Cofactor Method Delete the 1st row and 1st column to create the reduced Laplacian L1​: L1​\=\[2−1​−12​\]Step 5: Calculate the Determinant det(L1​)\=(2×2)−(−1×−1) det(L1​)\=4−1 det(L1​)\=3Answer: The number of spanning trees in K3​ is 3. -------------------------------------------------------------------------------- 3\. Extensions to Directed GraphsIn directed graphs (digraphs), the Matrix-Tree Theorem is adapted to count **rooted out-trees** (arborescences).*   **Directed Laplacian:** For digraphs, the Laplacian is typically defined using the **in-degree** of nodes to count trees rooted at a specific sink, or **out-degree** for trees rooted at a source.
*   **Theorem Application:** To find the number of spanning trees rooted at vertex vi​ (where all paths lead to vi​), we use the Laplacian L\=Din​−A and calculate the determinant of the matrix with the i\-th row and column removed.
*   **Eulerian Digraphs:** A connected digraph is Eulerian if and only if indeg(v)\=outdeg(v) for every vertex. In such graphs, all cofactors of the Laplacian are equal, similar to undirected graphs. -------------------------------------------------------------------------------- 4\. Cycle Theorems and Adjacency Matrix PowersThe powers of the adjacency matrix A are directly related to the existence of walks and cycles in a graph.
*   **Walks of Length** k**:** The entry \[Ak\]ij​ counts the number of walks of length k from node i to node j.
*   **Counting Triangles:** A triangle is a cycle of length 3. The total number of triangles in a graph is given by the trace of A3: #triangles\=61​trace(A3)🧮 Math Example: Solving for TrianglesProblem: Prove the triangle count for K3​ using matrix powers.
    
    *   **Matrix** A**:** ![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M403 1759 V84 H666 V0 H319 V1759 v0 v1759 h347 v-84
        H403z M403 1759 V0 H319 V1759 v0 v1759 h84z"></path></svg>)​011​101​110​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M347 1759 V0 H0 V84 H263 V1759 v0 v1759 H0 v84 H347z
        M347 1759 V0 H263 V1759 v0 v1759 h84z"></path></svg>)​
    *   **Calculate** A2**:** A2\=![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M403 1759 V84 H666 V0 H319 V1759 v0 v1759 h347 v-84
        H403z M403 1759 V0 H319 V1759 v0 v1759 h84z"></path></svg>)​011​101​110​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M347 1759 V0 H0 V84 H263 V1759 v0 v1759 H0 v84 H347z
        M347 1759 V0 H263 V1759 v0 v1759 h84z"></path></svg>)​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M403 1759 V84 H666 V0 H319 V1759 v0 v1759 h347 v-84
        H403z M403 1759 V0 H319 V1759 v0 v1759 h84z"></path></svg>)​011​101​110​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M347 1759 V0 H0 V84 H263 V1759 v0 v1759 H0 v84 H347z
        M347 1759 V0 H263 V1759 v0 v1759 h84z"></path></svg>)​\=![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M403 1759 V84 H666 V0 H319 V1759 v0 v1759 h347 v-84
        H403z M403 1759 V0 H319 V1759 v0 v1759 h84z"></path></svg>)​211​121​112​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M347 1759 V0 H0 V84 H263 V1759 v0 v1759 H0 v84 H347z
        M347 1759 V0 H263 V1759 v0 v1759 h84z"></path></svg>)​
    *   **Calculate** A3**:** A3\=![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M403 1759 V84 H666 V0 H319 V1759 v0 v1759 h347 v-84
        H403z M403 1759 V0 H319 V1759 v0 v1759 h84z"></path></svg>)​211​121​112​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M347 1759 V0 H0 V84 H263 V1759 v0 v1759 H0 v84 H347z
        M347 1759 V0 H263 V1759 v0 v1759 h84z"></path></svg>)​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M403 1759 V84 H666 V0 H319 V1759 v0 v1759 h347 v-84
        H403z M403 1759 V0 H319 V1759 v0 v1759 h84z"></path></svg>)​011​101​110​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M347 1759 V0 H0 V84 H263 V1759 v0 v1759 H0 v84 H347z
        M347 1759 V0 H263 V1759 v0 v1759 h84z"></path></svg>)​\=![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M403 1759 V84 H666 V0 H319 V1759 v0 v1759 h347 v-84
        H403z M403 1759 V0 H319 V1759 v0 v1759 h84z"></path></svg>)​233​323​332​![](data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="0.667em" height="3.600em" viewBox="0 0 667 3600"><path d="M347 1759 V0 H0 V84 H263 V1759 v0 v1759 H0 v84 H347z
        M347 1759 V0 H263 V1759 v0 v1759 h84z"></path></svg>)​
    *   **Find Trace (**A3**):** trace(A3)\=2+2+2\=6
    *   **Apply Formula:** #triangles\=66​\=1
    
    \-------------------------------------------------------------------------------- 🔍 Summary TableFeatureUndirected GraphDirected GraphL\=D−ALin​\=Din​−AAny cofactorCofactor of the root nodet(G)\=n1​∏λi​Related to stationary distribution2k1​tr(Ak) (for simple cycles)tr(Ak) counts closed walks
    
    Matrix Used
    
    Spanning Trees
    
    Eigenvalue Link
    
    Cycle Counting
