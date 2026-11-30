# Disjoint Set Union (DSU) — Union Find

## C++ Implementation

```cpp
#include <vector>
#include <utility>

class DSU {
private:
    std::vector<int> parent;
    std::vector<int> rank;

public:
    DSU(int n) {
        parent.resize(n);
        rank.resize(n, 0);

        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }

    // Find with Path Compression
    int find(int i) {
        if (i == parent[i])
            return i;

        return parent[i] = find(parent[i]);
    }

    // Union by Rank
    void Union(int i, int j) {
        i = find(i);
        j = find(j);

        if (i == j)
            return;

        if (rank[i] < rank[j])
            std::swap(i, j);

        parent[j] = i;

        if (rank[i] == rank[j])
            rank[i]++;
    }

    // Check if two nodes belong to the same set
    bool connected(int i, int j) {
        return find(i) == find(j);
    }
};
```

## Usage

```cpp
DSU dsu(5);

dsu.Union(0, 1);
dsu.Union(1, 2);

dsu.connected(0, 2); // true
dsu.connected(0, 3); // false

dsu.find(2);        // 0
```

The class uses 0-based indexing. For a DSU of size `n`, valid node indices are `0` through `n - 1`.

## Complexity Analysis

| Operation | Time Complexity |
|-----------|-----------------|
| Initialization | O(n) |
| Find | O(α(n)) amortized |
| Union | O(α(n)) amortized |
| Connected | O(α(n)) amortized |

**Space Complexity:** O(n)

> α(n) represents the inverse Ackermann function, which grows
> extremely slowly and is practically constant.

## Optimizations

- **Path Compression:** Flattens the tree during find operations.
- **Union by Rank:** Attaches the lower-rank tree to the higher-rank tree.
