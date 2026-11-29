```cpp
private:
  vector<int> parent;
  vector<int> rank;

private:
  int find(int i) {
    if (i == parent[i])
      return i;

    return parent[i] = find(parent[i]);
  }

  void Union(int i, int j) {
    i = find(i);
    j = find(j);

    if (i == j) return;

    if (rank[i] < rank[j])
        swap(i, j);

    parent[j] = i;

    if (rank[i] == rank[j])
        rank[i]++;
}
```
