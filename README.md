# Social Network Analysis: Linux Kernel Contributor Collaboration Network

**Course:** Social Networks Analysis  
**Assignment:** Project 3

This project analyzes a social network derived from the git commit history of the Linux kernel (`torvalds/linux`). The analysis spans from data representation to link prediction, focusing on structural analysis and the underlying collaboration logic.

---

## Network Overview

*   **The Network:** A contributor collaboration network centered on the ten Linux kernel subsystems with the highest number of commits: `drm`, `net`, `arm`, `staging`, `asoc`, `arm64`, `usb`, `kvm`, `x86`, and `mm`.
*   **Edge Definition:** Edges represent actual collaboration, where both contributors are active participants in the same subsystem.

---

## Data Collection & Methodology

The network data was collected through direct history mining using `git` commands.

### Mapping Process

1.  **Repository Cloning:** A partial clone of the repository was performed, recovering 1,431,155 commits spanning from May 2005 to July 2026.
2.  **Commit Parsing:** The commit log was parsed to extract the author's email, display name, and commit message for 1,321,176 non-merge commits.
3.  **Subsystem Assignment:** Commits were mapped to specific subsystems by analyzing the `subsystem: description` prefix in the commit messages.
4.  **Contributor Filtering:** The top 25 contributors (identified by email) from each of the ten target subsystems were isolated to ensure equally-sized samples.
5.  **Graph Generation:** A bipartite graph mapping contributors to subsystems was created. It was then projected into a one-mode graph of contributors. Connections indicate the number of shared subsystems in which the contributors rank in the top 25.

---

## Network Characteristics & Insights

The resulting contributor collaboration network consists of **225 nodes** and **2976 edges**.

### Descriptive Statistics

| Metric | Value |
| :--- | :--- |
| Nodes (Contributors) | 225 |
| Edges (Collaboration Ties) | 2976 |
| Density | 0.1181 |
| Average Degree | 26.45 |
| Giant Component Size | 225 / 225 |
| Diameter | 6 |
| Average Shortest Path Length | 2.886 |
| Transitivity (Global Clustering) | 0.8178 |
| Degree Assortativity Coefficient | -0.0083 |

### Key Findings

*   **Bridge Contributors:** Only 19 contributors (8.4%) act as "bridges" by contributing to multiple subsystems. This shows that most contributors are specialized while a few influential seniors cross boundaries.
*   **Density & Clustering:** The network exhibits surprisingly high density (12%) and transitivity (~0.82) due to the projection method. This method naturally forms cliques among top contributors within the same subsystem.
*   **Small World Property:** The network features a single connected component with a diameter of 6 and an average path length of ~2.89. This highlights how bridge nodes act as shortcuts between disconnected subsystem cliques.
*   **Assortativity:** A near-zero assortativity coefficient (-0.008) suggests that high-degree bridge contributors connect evenly across the network. They do not form an isolated elite group.
*   **Community Structure:** Using the Louvain algorithm, 9 distinct communities were detected with a modularity of 0.7269. This closely matches the 10 target subsystems. The exception is `arm` and `asoc`, which merged due to shared bridge contributors like maintainer Mark Brown.

---

## Requirements

To run the analysis, the following libraries are utilized:

*   `subprocess`, `json`, `re`, `os`, `pathlib`, `collections`, `itertools` (Standard Python Library)
*   `networkx`
*   `numpy`
*   `python-louvain` (`community` module)
