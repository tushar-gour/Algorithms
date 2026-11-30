```cpp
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
    int getParent(int i) {
        if (i == parent[i])
            return i;

        return parent[i] = getParent(parent[i]);
    }

    // Union by Rank
    void makeUnion(int i, int j) {
        i = getParent(i);
        j = getParent(j);

        if (i == j)
            return;

        if (rank[i] < rank[j])
            std::swap(i, j);

        parent[j] = i;

        if (rank[i] == rank[j])
            rank[i]++;
    }

    // Check if two nodes belong to the same set
    bool isConnected(int i, int j) {
        return getParent(i) == getParent(j);
    }
};
```
