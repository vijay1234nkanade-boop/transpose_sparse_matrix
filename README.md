# transpose_sparse_matrix
transpose_sparse_matrix
# Fast Transpose of Sparse Matrix using Triplet Representation in C

##  What is a Sparse Matrix?

A **Sparse Matrix** is a 2D matrix in which most of the elements are **zero**.  
Instead of storing all elements, we store only the **non-zero elements** with their **row index, column index, and value** in a **triplet form**.  

The **Fast Transpose** method efficiently computes the transpose by using **counting and indexing**, which is faster than the simple column-wise method.

---

##  Algorithm
Start.
Input the number of rows m_VNK and columns n_VNK.
Allocate dynamic memory for the 2D matrix mat_VNK[m_VNK][n_VNK].
Input matrix elements.
Count the number of non-zero elements nonZero_VNK.
Allocate memory for triplet_VNK and trans_VNK arrays of size (nonZero_VNK + 1) × 3.
Store triplet representation:
Header row [m_VNK, n_VNK, nonZero_VNK].
Remaining rows [row_index, col_index, value].
Perform Fast Transpose:
Count number of elements in each column (total_VNK).
Determine starting index of each column (index_VNK).
Place elements directly at the correct positions in trans_VNK.
Print original and transposed triplet representations.
Free all dynamically allocated memory.
End.


## 📌 Pseudocode
```
START

Input number of rows (m_VNK) and columns (n_VNK)

Allocate mat_VNK[m_VNK][n_VNK]

Input elements of mat_VNK

Count non-zero elements → nonZero_VNK

Allocate triplet_VNK and trans_VNK [(nonZero_VNK + 1) × 3]

Store triplet:
triplet_VNK[0] = [m_VNK, n_VNK, nonZero_VNK]
k_VNK = 1
For i_VNK = 0 to m_VNK-1:
For j_VNK = 0 to n_VNK-1:
If mat_VNK[i_VNK][j_VNK] != 0:
triplet_VNK[k_VNK] = [i_VNK, j_VNK, mat_VNK[i_VNK][j_VNK]]
k_VNK++

Fast Transpose:

Initialize total_VNK[cols_VNK] = 0

For each element in triplet_VNK:
total_VNK[column_index]++

index_VNK[0] = 1

For i = 1 to cols_VNK-1:
index_VNK[i] = index_VNK[i-1] + total_VNK[i-1]

For each element in triplet_VNK:
pos = index_VNK[column_index]++
trans_VNK[pos] = [column_index, row_index, value]

Print triplet_VNK
Print trans_VNK

Free all memory

END
```

---
## 📌 Dry Run Example

### Input:
Rows = 3, Cols = 3  
Matrix:

0 5 0
3 0 4
0 2 0


### Step 1: Count Non-Zero Elements
Non-zero elements: **5, 3, 4, 2** → count = 4  

### Step 2: Triplet Representation
Row Col Value
3 3 4 ← header
0 1 5
1 0 3
1 2 4
2 1 2


### Step 3: Fast Transpose Triplet Representation
Row Col Value
3 3 4 ← header
1 0 3
0 1 5
2 1 2
1 2 4

##  C++Program

```c++
#include <iostream>
#include <vector>
using namespace std;

// Fast Transpose of a sparse matrix (triplet representation)
void fastTranspose(vector<vector<int>> &triplet_VNK, vector<vector<int>> &trans_VNK) {
    int rows_VNK = triplet_VNK[0][0], cols_VNK = triplet_VNK[0][1], terms_VNK = triplet_VNK[0][2];
    vector<int> total_VNK(cols_VNK, 0);
    vector<int> index_VNK(cols_VNK);

    trans_VNK[0][0] = cols_VNK;
    trans_VNK[0][1] = rows_VNK;
    trans_VNK[0][2] = terms_VNK;

    for (int i = 1; i <= terms_VNK; i++)
        total_VNK[triplet_VNK[i][1]]++;

    index_VNK[0] = 1;
    for (int i = 1; i < cols_VNK; i++)
        index_VNK[i] = index_VNK[i - 1] + total_VNK[i - 1];

    for (int i = 1; i <= terms_VNK; i++) {
        int j = index_VNK[triplet_VNK[i][1]]++;
        trans_VNK[j][0] = triplet_VNK[i][1];
        trans_VNK[j][1] = triplet_VNK[i][0];
        trans_VNK[j][2] = triplet_VNK[i][2];
    }
}

int main() {
    int m_VNK, n_VNK;
    cout << "Enter number of rows and columns: ";
    cin >> m_VNK >> n_VNK;

    vector<vector<int>> mat_VNK(m_VNK, vector<int>(n_VNK));
    cout << "Enter matrix elements:\n";
    for (int i = 0; i < m_VNK; i++)
        for (int j = 0; j < n_VNK; j++)
            cin >> mat_VNK[i][j];

    int nonZero_VNK = 0;
    for (int i = 0; i < m_VNK; i++)
        for (int j = 0; j < n_VNK; j++)
            if (mat_VNK[i][j] != 0)
                nonZero_VNK++;

    vector<vector<int>> triplet_VNK(nonZero_VNK + 1, vector<int>(3));
    vector<vector<int>> trans_VNK(nonZero_VNK + 1, vector<int>(3));

    triplet_VNK[0][0] = m_VNK;
    triplet_VNK[0][1] = n_VNK;
    triplet_VNK[0][2] = nonZero_VNK;

    int k_VNK = 1;
    for (int i = 0; i < m_VNK; i++) {
        for (int j = 0; j < n_VNK; j++) {
            if (mat_VNK[i][j] != 0) {
                triplet_VNK[k_VNK][0] = i;
                triplet_VNK[k_VNK][1] = j;
                triplet_VNK[k_VNK][2] = mat_VNK[i][j];
                k_VNK++;
            }
        }
    }

    fastTranspose(triplet_VNK, trans_VNK);

    cout << "\nOriginal Triplet Representation:\n";
    for (int i = 0; i <= nonZero_VNK; i++)
        cout << triplet_VNK[i][0] << "\t" << triplet_VNK[i][1] << "\t" << triplet_VNK[i][2] << "\n";

    cout << "\nFast Transpose Triplet Representation:\n";
    for (int i = 0; i <= nonZero_VNK; i++)
        cout << trans_VNK[i][0] << "\t" << trans_VNK[i][1] << "\t" << trans_VNK[i][2] << "\n";

    return 0;
}
## output
Enter number of rows and columns: 3 3
Enter matrix elements:
0 5 0
3 0 4
0 2 0
Original Triplet Representation:
3	3	4
0	1	5
1	0	3
1	2	4
2	1	2

Fast Transpose Triplet Representation:
3	3	4
1	0	3
0	1	5
2	1	2
1	2	4
