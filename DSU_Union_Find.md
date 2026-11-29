# Disjoint Set Union (DSU) — Union Find

## C++ Implementation

```cpp
private:
    vector<int> parent;
    vector<int> rank;

private:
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
            swap(i, j);

        parent[j] = i;

        if (rank[i] == rank[j])
            rank[i]++;
    }

    void init(int n) {
        parent.resize(n);
        rank.resize(n, 0);

        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }
```

## Complexity Analysis

| Operation | Time Complexity (Amortized) |
|-----------|-----------------------------|
| Find      | O(α(n))                     |
| Union     | O(α(n))                     |

**Space Complexity:** O(n)

> α(n) represents the inverse Ackermann function, which grows
> extremely slowly and is practically constant.

## Optimizations

- **Path Compression:** Flattens the tree during find operations.
- **Union by Rank:** Attaches the lower-rank tree to the higher-rank tree.
