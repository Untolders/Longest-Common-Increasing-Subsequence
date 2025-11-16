Given two arrays, a[] and b[], find the length of the longest common increasing subsequence(LCIS).

Note:  LCIS refers to a subsequence that is present in both arrays and strictly increases.

Examples:
```
Input: a[] = [3, 4, 9, 1], b[] = [5, 3, 8, 9, 10, 2, 1]
Output: 2
Explanation: The longest increasing subsequence that is common is [3, 9] and its length is 2.

```

```
Input: a[] = [1, 1, 4, 3], b[] = [1, 1, 3, 4]
Output: 2
Explanation: There are two common subsequences [1, 4] and [1, 3] both of length 2.

```
Constraints:
1 ≤ a.size(), b.size() ≤ 103
1 ≤ a[i], b[i] ≤ 104


```cpp
class Solution {
  public:
     int LCIS(vector<int> &a, vector<int> &b) {
        int n = (int)a.size();
        int m = (int)b.size();

        // lcis[j] = length of LCIS that ends with b[j]
        vector<int> lcis(m, 0);

        for (int i = 0; i < n; ++i) {
            
            int current = 0; // best LCIS length for a[0,...,i-1]
            
            for (int j = 0; j < m; ++j) {
                if (a[i] == b[j]) {
                    
                    if (lcis[j] < current + 1)
                        lcis[j] = current + 1;  // LCIS = previous best LCIS + 1, for current a[i]
                        
                } else if (a[i] > b[j]) {   // update current only for smaller b[j] than a[i]
                    
                    if (lcis[j] > current)
                        current = lcis[j];  // update current to best LCIS for a in less than i
                        
                }
            }
            
        }

        return *max_element(lcis.begin(), lcis.end());
    }
};

```
