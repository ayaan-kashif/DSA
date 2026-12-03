# AVL

```cpp
// AVL 1
class Node
{
public:
    int key;
    int height;
    Node *left;
    Node *right;
    Node(int k)
    {
        key = k;
        height = 1;
        left = nullptr;
        right = nullptr;
    }
};
class AVLTree
{
private:
    Node *root;
```

```cpp
// AVL 2
    int getMax(int a, int b)
    {
        return (a > b) ? a : b;
    }
    int height(Node *node)
    {
        if (node == nullptr)
            return 0;
        return node->height;
    }
    int balanceFactor(Node *node)
    {
        if (node == nullptr)
            return 0;
        return height(node->left) - height(node->right);
    }
    void updateHeight(Node *node)
    {
        node->height = 1 + getMax(height(node->left), height(node->right));
```

```cpp
// AVL 3
    }
    Node *rotateRight(Node *z)
    {
        Node *y = z->left;
        Node *T3 = y->right;
        y->right = z;
        z->left = T3;
        updateHeight(z);
        updateHeight(y);
        return y;
    }
    Node *rotateLeft(Node *z)
    {
        Node *y = z->right;
        Node *T2 = y->left;
        y->left = z;
        z->right = T2;
        updateHeight(z);
        updateHeight(y);
```

```cpp
// AVL 4
        return y;
    }
    Node *balance(Node *node)
    {
        updateHeight(node);
        int bf = balanceFactor(node);
        // Left heavy
        if (bf > 1)
        {
            if (balanceFactor(node->left) < 0) // LR case
                node->left = rotateLeft(node->left);
            return rotateRight(node); // LL case
        }
        // Right heavy
        if (bf < -1)
        {
            if (balanceFactor(node->right) > 0) // RL case
                node->right = rotateRight(node->right);
            return rotateLeft(node); // RR case
```

```cpp
// AVL 5
        }
        return node;
    }
    Node *insert(Node *node, int key)
    {
        if (node == nullptr)
            return new Node(key);
        if (key < node->key)
            node->left = insert(node->left, key);
        else if (key > node->key)
            node->right = insert(node->right, key);
        else
            return node; // duplicates not allowed
        return balance(node);
    }
    Node *findMin(Node *node)
    {
        while (node->left != nullptr)
            node = node->left;
```

```cpp
// AVL 6
        return node;
    }
    Node *remove(Node *node, int key)
    {
        if (node == nullptr)
            return nullptr;
        if (key < node->key)
            node->left = remove(node->left, key);
        else if (key > node->key)
            node->right = remove(node->right, key);
        else
        {
            // 0 or 1 child
            if (node->left == nullptr || node->right == nullptr)
            {
                Node *child = (node->left != nullptr) ? node->left : node->right;
                delete node;
                return child;
            }
```

```cpp
// AVL 7
            // 2 children: replace with inorder successor
            Node *successor = findMin(node->right);
            node->key = successor->key;
            node->right = remove(node->right, successor->key);
        }
        return balance(node);
    }
    bool search(Node *node, int key)
    {
        while (node != nullptr)
        {
            if (key == node->key)
                return true;
            else if (key < node->key)
                node = node->left;
            else
                node = node->right;
        }
        return false;
```

```cpp
// AVL 8
    }
    void inorder(Node *node)
    {
        if (node == nullptr)
            return;
        inorder(node->left);
        cout << node->key << " ";
        inorder(node->right);
    }
    void preorder(Node *node)
    {
        if (node == nullptr)
            return;
        cout << node->key << " ";
        preorder(node->left);
        preorder(node->right);
    }
    void postorder(Node *node)
    {
```

```cpp
// AVL 9
        if (node == nullptr)
            return;
        postorder(node->left);
        postorder(node->right);
        cout << node->key << " ";
    }
    void printTree(Node *node, string indent, bool isRight)
    {
        if (node == nullptr)
            return;
        cout << indent;
        if (node == root)
            cout << "Root: ";
        else if (isRight)
            cout << "R--- ";
        else
            cout << "L--- ";
        cout << node->key << " (BF=" << balanceFactor(node) << ")" << endl;
        printTree(node->left, indent + "     ", false);
```

```cpp
// AVL 10
        printTree(node->right, indent + "     ", true);
    }
    void destroy(Node *node)
    {
        if (node == nullptr)
            return;
        destroy(node->left);
        destroy(node->right);
        delete node;
    }
public:
    AVLTree()
    {
        root = nullptr;
    }
    ~AVLTree()
    {
        destroy(root);
    }
```

```cpp
// AVL 11
    void insert(int key)
    {
        root = insert(root, key);
    }
    void remove(int key)
    {
        root = remove(root, key);
    }
    bool search(int key)
    {
        return search(root, key);
    }
    void inorder()
    {
        inorder(root);
        cout << endl;
    }
    void preorder()
    {
```

```cpp
// AVL 12
        preorder(root);
        cout << endl;
    }
    void postorder()
    {
        postorder(root);
        cout << endl;
    }
    void display()
    {
        if (root == nullptr)
            cout << "Tree is empty" << endl;
        else
            printTree(root, "", false);
    }
};
```

# Hashing

```cpp
// Hashing 1
class Node
{
public:
    int data;
    Node* next;
    Node(int value)
    {
        data = value;
        next = NULL;
    }
};
class HashTable
{
public:
    Node** table;
    int tableSize;
    int elements;
    int hashFunction(int value)
    {
```

```cpp
// Hashing 2
        return value % tableSize;
    }
    void insertWithoutRehash(int value)
    {
        int index = hashFunction(value);
        Node* newNode = new Node(value);
        newNode->next = table[index];
        table[index] = newNode;
    }
    HashTable(int size)
    {
        tableSize = size;
        elements = 0;
        table = new Node*[tableSize];
        for (int i = 0; i < tableSize; i++)
        {
            table[i] = NULL;
        }
    }
```

```cpp
// Hashing 3
    void insert(int value)
    {
        insertWithoutRehash(value);
        elements++;
        double loadFactor = (double)elements / tableSize;
        if (loadFactor > 0.75)
        {
            rehash();
        }
    }
    void rehash()
    {
        Node** oldTable = table;
        int oldSize = tableSize;
        tableSize = tableSize * 2 + 1;
        table = new Node*[tableSize];
        for (int i = 0; i < tableSize; i++)
        {
            table[i] = NULL;
```

```cpp
// Hashing 4
        }
        for (int i = 0; i < oldSize; i++)
        {
            Node* temp = oldTable[i];
            while (temp != NULL)
            {
                insertWithoutRehash(temp->data);
                temp = temp->next;
            }
        }
        for (int i = 0; i < oldSize; i++)
        {
            Node* temp = oldTable[i];
            while (temp != NULL)
            {
                Node* nextNode = temp->next;
                delete temp;
                temp = nextNode;
            }
```

```cpp
// Hashing 5
        }
        delete[] oldTable;
        cout << "Rehashing Completed!" << endl;
    }
    void search(int value)
    {
        int index = hashFunction(value);
        Node* temp = table[index];
        while (temp != NULL)
        {
            if (temp->data == value)
            {
                cout << "Value Found" << endl;
                return;
            }
            temp = temp->next;
        }
        cout << "Value Not Found" << endl;
    }
```

```cpp
// Hashing 6
    void deleteValue(int value)
    {
        int index = hashFunction(value);
        Node* temp = table[index];
        Node* prev = NULL;
        while (temp != NULL)
        {
            if (temp->data == value)
            {
                if (prev == NULL)
                {
                    table[index] = temp->next;
                }
                else
                {
                    prev->next = temp->next;
                }
                delete temp;
                elements--;
```

```cpp
// Hashing 7
                cout << "Value Deleted" << endl;
                return;
            }
            prev = temp;
            temp = temp->next;
        }
        cout << "Value Not Found" << endl;
    }
    void display()
    {
        for (int i = 0; i < tableSize; i++)
        {
            cout << i << " : ";
            Node* temp = table[i];
            while (temp != NULL)
            {
                cout << temp->data << " -> ";
                temp = temp->next;
            }
```

```cpp
// Hashing 8
            cout << "NULL" << endl;
        }
    }
    ~HashTable()
    {
        for (int i = 0; i < tableSize; i++)
        {
            Node* temp = table[i];
            while (temp != NULL)
            {
                Node* nextNode = temp->next;
                delete temp;
                temp = nextNode;
            }
        }
        delete[] table;
    }
};
int main()
```

```cpp
// Hashing 9
{
    HashTable h(5);
    h.insert(10);
    h.insert(15);
    h.insert(20);
    h.insert(25);
    h.insert(30);
    cout << endl;
    h.display();
    cout << endl;
    h.search(20);
    h.deleteValue(20);
    cout << endl;
    h.display();
    return 0;
}
```

# Graph

```cpp
// Graph 1
class Graph
{
public:
    int vertices;
    int graph[10][10];
    bool visited[10];
    Graph(int v)
    {
        vertices = v;
        for (int i = 0; i < vertices; i++)
        {
            visited[i] = false;
            for (int j = 0; j < vertices; j++)
                graph[i][j] = 0;
        }
    }
    void addEdge(int u, int v, int weight)
    {
        graph[u][v] = weight;
```

```cpp
// Graph 2
        graph[v][u] = weight;
    }
    void resetVisited()
    {
        for (int i = 0; i < vertices; i++)
            visited[i] = false;
    }
    // ================= BFS =================
    void BFS(int start)
    {
        resetVisited();
        int queue[100];
        int front = 0;
        int rear = 0;
        visited[start] = true;
        queue[rear++] = start;
        while (front < rear)
        {
            int current = queue[front++];
```

```cpp
// Graph 3
            cout << current << " ";
            for (int i = 0; i < vertices; i++)
            {
                if (graph[current][i] > 0 &&
                    !visited[i])
                {
                    visited[i] = true;
                    queue[rear++] = i;
                }
            }
        }
        cout << endl;
    }
    // ================= DFS =================
    void DFS(int current)
    {
        visited[current] = true;
        cout << current << " ";
        for (int i = 0; i < vertices; i++)
```

```cpp
// Graph 4
        {
            if (graph[current][i] > 0 &&
                !visited[i])
            {
                DFS(i);
            }
        }
    }
    // ================= Dijkstra =================
    void Dijkstra(int start)
    {
        int distance[10];
        resetVisited();
        for (int i = 0; i < vertices; i++)
        {
            distance[i] = 99999;
        }
        distance[start] = 0;
        for (int count = 0; count < vertices; count++)
```

```cpp
// Graph 5
        {
            int minimum = 99999;
            int current = -1;
            for (int i = 0; i < vertices; i++)
            {
                if (!visited[i] && distance[i] < minimum)
                {
                    minimum = distance[i];
                    current = i;
                }
            }
            if (current == -1)
                break;
            visited[current] = true;
            for (int i = 0; i < vertices; i++)
            {
                if (graph[current][i] > 0 &&
                    !visited[i])
                {
```

```cpp
// Graph 6
                    int newDistance =
                        distance[current] + graph[current][i];
                    if (newDistance < distance[i])
                    {
                        distance[i] = newDistance;
                    }
                }
            }
        }
        cout << "Shortest distances:\n";
        for (int i = 0; i < vertices; i++)
        {
            cout << start << " to " << i << " = ";
            if (distance[i] == 99999)
                cout << "Unreachable";
            else
                cout << distance[i];
            cout << endl;
        }
```

```cpp
// Graph 7
    }
bool hasCycle(int u, int parent)
{
    visited[u] = true;
    for (int v = 0; v < vertices; v++)
    {
        if (graph[u][v] > 0)
        {
            if (!visited[v])
            {
                if (hasCycle(v, u))
                    return true;
            }
            else if (v != parent)
            {
                return true;
            }
        }
    }
```

```cpp
// Graph 8
    return false;
}
bool isCycle()
{
    resetVisited();
    for (int i = 0; i < vertices; i++)
    {
        if (!visited[i])
        {
            if (hasCycle(i, -1))
                return true;
        }
    }
    return false;
}
};
```

# Merge

```cpp
// Merge 1
class MergeSort
{
public:
    void merge(int arr[], int left, int mid, int right)
    {
        int n1 = mid - left + 1;
        int n2 = right - mid;
        int L[100], R[100];
        for (int i = 0; i < n1; i++)
            L[i] = arr[left + i];
        for (int j = 0; j < n2; j++)
            R[j] = arr[mid + 1 + j];
        int i = 0;
        int j = 0;
        int k = left;
        while (i < n1 && j < n2)
        {
            if (L[i] <= R[j])
            {
```

```cpp
// Merge 2
                arr[k] = L[i];
                i++;
            }
            else
            {
                arr[k] = R[j];
                j++;
            }
            k++;
        }
        while (i < n1)
        {
            arr[k] = L[i];
            i++;
            k++;
        }
        while (j < n2)
        {
            arr[k] = R[j];
```

```cpp
// Merge 3
            j++;
            k++;
        }
    }
    void mergeSort(int arr[], int left, int right)
    {
        if (left < right)
        {
            int mid = left + (right - left) / 2;
            mergeSort(arr, left, mid);
            mergeSort(arr, mid + 1, right);
            merge(arr, left, mid, right);
        }
    }
};
```

# Heap

```cpp
// Heap 1
class MaxHeap
{
public:
    int heap[100];
    int size;
    MaxHeap()
    {
        size = 0;
    }
    void insert(int value)
    {
        heap[size] = value;
        int current = size;
        size++;
        while (current > 0)
        {
            int parent = (current - 1) / 2;
            if (heap[current] > heap[parent])
            {
```

```cpp
// Heap 2
                swap(heap[current], heap[parent]);
                current = parent;
            }
            else
            {
                break;
            }
        }
    }
    void heapifyDown(int current)
    {
        int largest = current;
        int left = 2 * current + 1;
        int right = 2 * current + 2;
        if (left < size && heap[left] > heap[largest])
        {
            largest = left;
        }
        if (right < size && heap[right] > heap[largest])
```

```cpp
// Heap 3
        {
            largest = right;
        }
        if (largest != current)
        {
            swap(heap[current], heap[largest]);
            heapifyDown(largest);
        }
    }
    void deleteRoot()
    {
        if (size == 0)
        {
            cout << "Heap is empty\n";
            return;
        }
        heap[0] = heap[size - 1];
        size--;
        heapifyDown(0);
```

```cpp
// Heap 4
    }
    int peek()
    {
        if (size == 0)
            return -1;
        return heap[0];
    }
    void display()
    {
        for (int i = 0; i < size; i++)
        {
            cout << heap[i] << " ";
        }
        cout << endl;
    }
};
```
