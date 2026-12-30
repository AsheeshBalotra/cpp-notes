# C++ Algorithm Notes

## Table of contents

Searching and sorting:
- [1. Binary search](#1-binary-search)
- [2. `lower_bound` and `upper_bound`](#2-lower_bound-and-upper_bound)
- [3. Sort comparator: strict `<`, never `<=`](#3-sort-comparator-strict--never-)
	- [3.1 Sorting a `vector<vector<int>>` (intervals)](#31-sorting-a-vectorvectorint-intervals)

Recursion and DP:
- [4. Dynamic programming: recursion -> memoization -> iterative](#4-dynamic-programming-recursion---memoization---iterative)
- [5. Recursion direction: recursion itself is not top-down](#5-recursion-direction-recursion-itself-is-not-top-down)

Trees:
- [6. Tree terms: ancestor, descendant and LCA](#6-tree-terms-ancestor-descendant-and-lca)
- [7. Tree recursion: the 3-question framework](#7-tree-recursion-the-3-question-framework)
- [8. Leaf vs null: base cases in trees](#8-leaf-vs-null-base-cases-in-trees)
- [9. Inorder traversal: iterative version and BST validation](#9-inorder-traversal-iterative-version-and-bst-validation)

Pointer and loop techniques:
- [10. Slow and fast pointers: start positions and the math](#10-slow-and-fast-pointers-start-positions-and-the-math)
- [11. Loop boundary off-by-one: `> 0` vs `>= 0`](#11-loop-boundary-off-by-one--0-vs--0)
- [12. Majority element: the floor(n/2) detail](#12-majority-element-the-floorn2-detail)

Graphs:
- [13. Graph / grid BFS: mark visited at push time, not pop time](#13-graph--grid-bfs-mark-visited-at-push-time-not-pop-time)
- [14. Graph representations: adjacency list vs adjacency matrix](#14-graph-representations-adjacency-list-vs-adjacency-matrix)
	- [14.1 Adjacency matrix: a 2D array](#141-adjacency-matrix-a-2d-array)
	- [14.2 Adjacency list: a vector of vectors](#142-adjacency-list-a-vector-of-vectors)
	- [14.3 Adjacency matrix vs list: cost of each operation](#143-adjacency-matrix-vs-list-cost-of-each-operation)

Other files:
- [15. Related notes](#15-related-notes)

---

**Abbreviations**
- **LCA:** lowest common ancestor

---

## 1. Binary search

**Invariant:** the answer lies in `[start, end]`, inclusive.

**Loop condition:** `while (start <= end)`, not `start < end`.
- `start <= end` means at least one element is left to check.
- With `start < end`, the loop stops when one element is left (`start == end`) and never checks it.
- Use `start < end` only for boundary searches like `lower_bound` ("first element `>=` target"). There the loop is meant to stop at `start == end`, because that position is the answer.

**Middle:** `mid = start + (end - start) / 2`, not `(start + end) / 2`.
- `start + end` can overflow when both are near `INT_MAX`. `end - start` is at most the array size, so it cannot.
- It costs nothing, so always write it this way.

Standard template:
```cpp
int binarySearch(vector<int>& v, int target) {
    int start = 0, end = v.size() - 1;
    while (start <= end) {
        int mid = start + (end - start) / 2;
        if (v[mid] == target) return mid;
        else if (v[mid] < target) start = mid + 1;
        else end = mid - 1;
    }
    return -1;                                   // not found
}
```

---

## 2. `lower_bound` and `upper_bound`

- `lower_bound(target)`: the first element `>= target`.
- `upper_bound(target)`: the first element `> target` (strictly greater, so an exact match is excluded).
- **Trap:** `lower_bound` does not search for the target. When the target is missing, it points at the next bigger element, not at `end()`.It returns `end()` only when every element is smaller than the target. Before treating the result as found, check `it != v.end() && *it == target` (as an index: `i < n && v[i] == target`).

Sorted `{10, 20, 30, 40}`:
```
lower_bound(20)   -> 20     (exact match included)
upper_bound(20)   -> 30     (exact match skipped, next bigger)
lower_bound(25)   -> 30
upper_bound(25)   -> 30     (identical when there is no exact match: both return the next bigger element)
```
Two forms:
- Member functions on `set`, `map` and `multiset`: O(log n), using the tree structure directly.
- Free functions from `<algorithm>` on a sorted `vector` or array: `lower_bound(v.begin(), v.end(), x)`, an O(log n) binary search.
- **Trap:** the free function `lower_bound(s.begin(), s.end(), x)` on a `set` (or `map`, `multiset`) compiles and gives the right answer, but costs O(n). It makes only O(log n) comparisons, but a `set` iterator moves one step at a time, so jumping to each middle walks the elements one by one. The member `s.lower_bound(x)` walks down the tree in O(log n). The same O(n) walk happens with `distance(s.begin(), it)`.
- **To remember:** `lower_bound` is the left boundary of where the target fits (exact matches included). `upper_bound` is the right boundary, just past all elements equal to the target (exact matches skipped).

With duplicates, `lower_bound` lands on the first copy and `upper_bound` one past the last, so the copies are `[lower_bound, upper_bound)`. Sorted `{1, 2, 2, 2, 3}`, results as indexes:
```
lower_bound(2)                   -> 1     (the first 2)
upper_bound(2)                   -> 4     (one past the last 2)
upper_bound(2) - lower_bound(2)  -> 3     (how many 2s)
lower_bound(9)                   -> 5     (bigger than everything: v.size())
```
**Index from the iterator:** subtracting `begin()` gives the 0-based index. The target may be missing, so check the index before reading it. 34 Find First and Last Position of Element in Sorted Array:
```cpp
int first = lower_bound(nums.begin(), nums.end(), target) - nums.begin();
if (first == (int)nums.size() || nums[first] != target) return {-1, -1};   // target not in nums
int last = upper_bound(nums.begin(), nums.end(), target) - nums.begin() - 1;
return {first, last};
```

---

## 3. Sort comparator: strict `<`, never `<=`

`std::sort` (and `priority_queue`, `set`, `map`, ...) requires the comparator to be a **strict weak ordering**: `comp(x, x)` must be false for every `x`. So use strict `<` (or `>` for descending), never `<=` or `>=`. With `<=`, `comp(x, x)` is `x.second <= x.second`, which is always true:
```cpp
sort(dist.begin(), dist.end(), [](const pair<int,int>& a, const pair<int,int>& b) {
    return a.second <= b.second;       // wrong: use <
});
```

Plain `<` leaves equal elements in any order. For more control:
- **Keep the original order among ties:** use `stable_sort`, still with strict `<`.
- **Explicit tie-breaker:** a compound comparator with strict `<` at every level (the lambda below).

### 3.1 Sorting a `vector<vector<int>>` (intervals)

Each element is a `vector<int>`, so a comparator takes two `vector<int>`, not two `int`. The stock comparators compare **lexicographically** (the second values only when the first are equal):
```cpp
sort(v.begin(), v.end());                 // ascending by [0], then by [1]
sort(v.begin(), v.end(), greater<>());    // descending by [0], then by [1]
```
**Trap:** `greater<int>` is wrong twice. Without `()` it is a type, not an object, so it does not compile. With `()` it still fails, because it compares `int`, not `vector<int>`. Write `greater<>()`.

Start ascending and end descending on equal starts has no stock comparator, so write a compound lambda:
```cpp
auto cmp = [](const vector<int>& a, const vector<int>& b) {
    if (a[0] != b[0]) return a[0] < b[0];
    return a[1] > b[1];                   // same start: the longer interval first
};
sort(intervals.begin(), intervals.end(), cmp);
```
Result on `{1,3} {2,4} {1,5} {2,2} {1,4}`:
```
sort(v.begin(), v.end())               -> [1,3] [1,4] [1,5] [2,2] [2,4]
sort(v.begin(), v.end(), greater<>())  -> [2,4] [2,2] [1,5] [1,4] [1,3]
cmp above                              -> [1,5] [1,4] [1,3] [2,4] [2,2]
```
- **Trap:** a lambda stored in `auto cmp` is a statement, so it needs a `;` after the closing `}`.
- **Trap:** do not drop the `&` in the parameters. Without it, every comparison copies two whole vectors.
- **Use `const` references:** `sort` accepts non-const ones, but `lower_bound` passes the search value as `const`, so `vector<int>& a` does not compile there.

---

## 4. Dynamic programming: recursion -> memoization -> iterative

**When DP fits:** optimal substructure (the solution is built from subproblem solutions) plus overlapping subproblems (naive recursion computes the same subproblem many times).

Workflow, always in this order:
1. Write the brute-force recursion first. Do not jump to memoization.
2. Find the **state**: the smallest set of changing parameters that fully decides a subproblem's answer. The state's dimensions are the memo table's dimensions.
3. Check that overlap really exists. If it does not, memoization will not help.
4. Add the memo: check the cache before computing, store after computing.
5. Optionally convert to bottom-up (iterative) to avoid recursion overhead and stack overflow, then optimize space if only a fixed window of earlier states is needed.

Recursion -> memoization template (top-down):
```cpp
unordered_map<int,int> memo;   // or vector<int> memo(n+1, -1)

int solve(int n) {
    if (/* base case */) return base_value;
    if (memo.count(n)) return memo[n];   // check cache first
    memo[n] = /* recursive computation using solve(smaller n) */;
    return memo[n];
}
```
- The sentinel (`-1`) must be a value the real answer can never take. If answers can be negative, use a separate `visited[]` bool array instead.
- Time drops from exponential (for example O(2ⁿ) for naive Fibonacci) to O(n): each unique state is computed once, and repeats become O(1) cache hits.

Top-down vs bottom-up:

|             | Top-down                                          | Bottom-up                                        |
|-------------|---------------------------------------------------|--------------------------------------------------|
| Direction   | starts big, recurses down                         | starts at the base cases, iterates up            |
| Stack       | uses the call stack (overflow risk for large `n`) | no recursion, no stack risk                      |
| Deriving it | easier: add cache lines to the brute force        | needs the recurrence direction "flipped"         |
| Work done   | computes only the states actually needed          | computes every state up to `n`, even unused ones |

**Converting recursion to iteration is not "the same loop backward".** It means redefining what each table entry means, so the dependencies flow in the direction you iterate. Climbing Stairs:
- Top-down state `solve(idx)` = ways **from** `idx` **to** the end. It depends on future steps, so it is naturally recursive. Base case: `idx == n`.
- Bottom-up state `dp[idx]` = ways **from** the start **to** `idx`. It depends on past steps, so it is naturally iterative: loop forward from 0. Base cases: `idx == 0` / `1`.
- Same recurrence, mirrored direction. Pick one meaning for `dp[idx]`, make sure its dependencies are already computed, and loop in the direction that does that.

**Space optimization:** if `dp[i]` depends only on a fixed small window of earlier entries (such as `i-1` and `i-2`), replace the full array with a few variables, so O(n) space becomes O(1). This works only when the window is bounded. If `dp[i]` needs all earlier entries, keep the full table.

Common DP bugs:
- A wrong sentinel value (valid answers overlapping `-1`).
- Off-by-one in the memo size (`n+1` vs `n`).
- Memoizing on the wrong state: two different parameter combinations map to the same cell, giving silently wrong cached answers.
- A stale memo or map reused across separate top-level calls in a loop.

**Terms:** top-down = recursion + memoization, bottom-up = iteration + tabulation.

---

## 5. Recursion direction: recursion itself is not top-down

Recursion is just a function calling itself. Whether it works top-down or bottom-up depends on **where the work happens relative to the recursive call** (before or after), not on recursion itself.

**Top-down recursion:** the work happens **before** recursing, and state is passed **down** to the children as parameters. Information flows root -> leaves, as in this sum along each root-to-leaf path:
```cpp
void topDown(TreeNode* root, int sum) {
    if (!root) return;
    sum += root->val;                  // work before recursing
    if (!root->left && !root->right) { use(sum); return; }
    topDown(root->left, sum);
    topDown(root->right, sum);          // pass state down
}
```
**Bottom-up recursion:** recurse **first**, and combine or use the results only **after** the calls return (you need the children's answers first). Information flows leaves -> root, as in this tree height:
```cpp
int bottomUp(TreeNode* root) {
    if (!root) return 0;
    int left = bottomUp(root->left);
    int right = bottomUp(root->right);  // wait for children
    return 1 + max(left, right);        // combine after
}
```
- Most tree aggregate problems (height, diameter, balanced check, path-sum aggregates) are naturally bottom-up.
- Problems that track a running value downward (the sum from the root to the current node, the largest ancestor seen so far) are naturally top-down.

**Naming clash between DP and trees:** DP's "top-down" (recursion + memo) has the same shape as tree "bottom-up recursion" above (recurse first, combine after). DP names it by where you start reasoning (the big question), trees by when the combine step happens. Same mechanics, different convention.

---

## 6. Tree terms: ancestor, descendant and LCA

Example tree:
```
          A
        /   \
       B     C
      / \   / \
     D   E F   G
    /
   H
```
**Ancestor:** a node above you, on the way up to the root (parent, grandparent, ...). D's ancestors are B and A. Test: is it on the direct path from the node up to the root?

**Descendant:** a node below you, the opposite of an ancestor. A's descendants are all the other nodes in the tree.

**LCA:** the closest node that is an ancestor of both nodes: the point where their paths up to the root first meet.

LCA of each pair in the tree above:
```
D, E   -> B    (siblings: no need to go up to A)
D, F   -> A    (no shared parent, so they meet only at A)
D, H   -> D    (H is D's descendant, and a node counts as its own ancestor here)
```
- "Lowest" means closest, not furthest back. A is a common ancestor of nearly every pair, but it is the LCA only when no closer shared ancestor exists.
- Uses: the distance between two nodes, `dist(X, Y) = depth(X) + depth(Y) - 2 * depth(LCA)`, ancestor and descendant checks, and path-between-nodes problems.

Standard recursive LCA (binary tree, no parent pointers):
```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (root == nullptr || root == p || root == q) return root;
    TreeNode* left  = lowestCommonAncestor(root->left, p, q);
    TreeNode* right = lowestCommonAncestor(root->right, p, q);
    if (left && right) return root;   // p, q split -> root is LCA
    return left ? left : right;        // same subtree, or one found
}
```
- **Intuition:** a node that gets a non-null answer from **both** sides has `p` and `q` split across it, so it is their LCA.
- Tree types, from a general tree to a red-black tree: section 6 of `Notes_stl_internals.md`.

---

## 7. Tree recursion: the 3-question framework

**Q1. "What does one call to this function tell me?"** This is the **contract**: state it in one plain sentence before writing code. If you cannot state it, you are not ready to code.
- Example (height): "returns the height of the subtree rooted at this node."

**Q2. "What is the trivial case I already know without recursing?"** This is the **base case**: what breaks the pattern of having children to recurse into? Usually `nullptr`, sometimes specifically a leaf, depending on what the contract needs (see section 8).

**Q3. "If I had my children's answers, how do I build mine?"** This is the **combine** step, the recursive leap of faith: trust that the recursive calls already return correct answers per the contract. Do not unfold the whole call stack; just ask what to do with the left and right results.
- Example (height): "1 + the taller of my two children's heights" -> `return max(1 + left, 1 + right);`

**Q4. Only for global aggregates** (the largest diameter across the whole tree, not just at the root): "Is what I finally want the same as what I return to my parent, or a side computation to capture separately?"
- Same: just return it (Max Depth).
- Different: you need an **accumulator** that lives outside the normal return value (a member variable or a reference parameter), while the function still returns per the contract.
- Example (Diameter): the return value is the height (the parent needs it). Separately, `diameter = max(diameter, leftHeight + rightHeight)` is checked inside the function at **every** node, not just the root, because the longest path's peak can be any node.

Problem shapes:
- **Pure bottom-up value** (the parent's answer is a function of the children's only) -> just return. Max Depth, Path Sum (bool).
- **Global aggregate plus a local value** -> accumulator + normal return. Diameter, Balanced check.
- **Information flows both ways** -> pass extra parameters down, return up. Path Sum with a running remaining total.

Common bugs:
- **Aggregate computed once:** the accumulator must be updated at every node, not once at the root. Diameter takes `max(diameter, left + right)` at every node.
- **Discarded return value:** calling a pure function like `max(a, b)` and throwing the result away (`max(ans, x);` instead of `ans = max(ans, x);`). `max()` has no side effects: any function that returns a value must have that value assigned if you need it.

---

## 8. Leaf vs null: base cases in trees

**Null:** no node here at all (an empty subtree).

**Leaf:** a node exists here and has no children (`!root->left && !root->right`).

They get mixed up because a leaf's children **are** null, so recursing into a leaf's children hits the null base case. **The bug:** the null base case answers a question that only makes sense **at a leaf** (for example, "does this complete a valid root-to-leaf path?").

Before writing a base case, ask: "does this problem care about leaves specifically, or just empty subtrees?"
- **A separate leaf check is needed** when the problem says "leaf" and the answer depends on an accumulated condition (such as a running sum) that must hold exactly there.
- **No leaf check is needed** when the problem asks only about height, depth, count or structure: the null sentinel plus the combining formula usually handles leaves by itself (Max Depth, Diameter, Invert Tree, Count Good Nodes). `1 + max(left, right)` gives a leaf height 1 automatically, because its children hit the null sentinel.

Bug example, 112 Path Sum (a root-to-**leaf** path must sum to the target):
```cpp
// wrong: the null base case does leaf logic
bool solve(TreeNode* root, int targetSum) {
    if (!root) return targetSum == 0;   // fires on any null child, even of a
                                        // one-child node that isn't a leaf!
    ...
}
```
- It fails on `1 -> (right) 2` with `targetSum = 1`: `solve(null, 1 - 1 = 0)` wrongly returns true, but the only real path (1 -> 2, sum 3) does not match. The answer should be false.

The fixed version:
```cpp
// correct: an explicit leaf check, separate from the null check
bool hasPathSum(TreeNode* root, int targetSum) {
    if (!root) return false;
    if (!root->left && !root->right)
        return targetSum == root->val;   // the real leaf check
    bool left  = root->left  && hasPathSum(root->left,  targetSum - root->val);
    bool right = root->right && hasPathSum(root->right, targetSum - root->val);
    return left || right;
}
```
- Guard the recursive calls with `root->left &&` / `root->right &&` so that a missing child is never misread as a valid path ending.

**Technique:** write a base-case table before coding (112 Path Sum):
```
Empty subtree (root == nullptr)   -> false
Leaf (!left && !right)            -> targetSum == root->val
Internal (otherwise)              -> left || right
```

**Hand-trace these trees before trusting any tree recursion:** a single node (a leaf itself), a node with one real child and one null child (no leaf at the root), and a node with two leaf children. The one-real-one-null tree is the smallest case that exposes leaf-vs-null bugs, so always trace it first.

---

## 9. Inorder traversal: iterative version and BST validation

**Inorder traversal:** visit the left subtree, then the current node, then the right subtree, applied recursively at every node. For a binary search tree (BST), inorder visits the nodes in **sorted ascending order**. That property is what makes it useful for BST validation (below).

Recursive version, for contrast:
```cpp
void inorder(TreeNode* root, vector<int>& ans) {
    if (!root) return;
    inorder(root->left, ans);
    ans.push_back(root->val);
    inorder(root->right, ans);
}
```
Iterative version, using an explicit stack instead of the call stack:
```cpp
void iterative(TreeNode* curr, vector<int>& ans) {
    stack<TreeNode*> st;

    while (curr || !st.empty()) {
        // curr indicates the node that needs to be processed.
        // we validate it and then add it to the stack
        while (curr) {
            st.push(curr);
            curr = curr->left;
        }
        TreeNode* node = st.top(); st.pop();
        ans.push_back(node->val);
        curr = node->right;
    }
}
```
How to read this logic:
- The inner `while` walks down the **left spine** from `curr`, pushing every node. Processing is deferred: "I'll come back to you after I've gone as far left as possible."
- When `curr` is null, the leftmost unprocessed node is on top of the stack. Pop it and **visit** it, then move to its right subtree (`curr = node->right`). If that subtree has its own left spine, the inner loop walks it before the next visit.
- The outer condition `curr || !st.empty()` covers "a subtree is still to be walked down" and "a deferred node is waiting". The traversal is done when both are exhausted. The stack plays by hand the role the call stack plays in the recursive version.

Time O(n): every node is pushed and popped exactly once. Space O(h) for the explicit stack (`h` = tree height), the same as the recursion depth of the recursive version.

**Use: 98 Validate Binary Search Tree.** Inorder traversal of a valid BST produces values in **strictly ascending** order. So validating a BST reduces to: perform an inorder traversal, and check that each visited value is strictly greater than the previous one. If any value is `<=` the previous one, the tree is not a valid BST.

The iterative skeleton with that check added:
```cpp
bool isValidBST(TreeNode* root) {
    stack<TreeNode*> st;
    TreeNode* curr = root;
    long long prev = LLONG_MIN;   // sentinel smaller than any valid node value

    while (curr || !st.empty()) {
        while (curr) {
            st.push(curr);
            curr = curr->left;
        }
        TreeNode* node = st.top(); st.pop();
        if (node->val <= prev) return false;   // must be strictly increasing
        prev = node->val;
        curr = node->right;
    }
    return true;
}
```
- **Why this works:** it is the same skeleton with one check at the visit step. Inorder visits a valid BST in sorted order, so one linear pass is enough: no separate array to build and check.
- Use a `long long` sentinel, not `INT_MIN`: a valid node whose value is `INT_MIN` would otherwise fail the check.

---

## 10. Slow and fast pointers: start positions and the math

Both `slow` and `fast` start at the **same** position, `head`, not offset from each other:
```cpp
ListNode* slow = head; ListNode* fast = head;
```
**Why the same start matters:** the technique relies on a fixed speed ratio (fast moves 2 nodes per step, slow moves 1). Starting together, when fast finishes slow has covered exactly half the distance. Offsetting the start (for example `fast = head->next`) keeps the ratio but moves slow off the true middle.

**The math:** after `k` steps fast has moved `2k` nodes and slow `k`. The loop ends when fast reaches the end, `2k ≈ n`, so slow is at `n/2`. If fast moves `p` steps for every `q` of slow, slow ends at `n * (q/p)`: a 3:1 ratio ends at the 1/3 point.

Standard template, 876 Middle of the Linked List:
```cpp
ListNode* middleNode(ListNode* head) {
    ListNode* slow = head, *fast = head;
    while (fast != nullptr && fast->next != nullptr) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow;
}
```
Odd length, `n = 5` (indexes 0 to 4, true middle = index 2):
```
step 1   fast 0 -> 2, slow 0 -> 1
step 2   fast 2 -> 4, slow 1 -> 2
check    fast = 4, fast->next = null -> stop
slow = index 2: the exact middle
```
Even length, `n = 6` (indexes 0 to 5; LeetCode wants the **second** middle, index 3):
```
step 1   fast 0 -> 2, slow 0 -> 1   (continue, fast->next = 3 is valid)
step 2   fast 2 -> 4, slow 1 -> 2   (continue, fast->next = 5 is valid)
step 3   fast 4 -> 6 (null), slow 2 -> 3
check    fast = null -> stop
slow = index 3: correct
```
**Why the loop needs both conditions** (`fast != nullptr && fast->next != nullptr`):
- `fast->next != nullptr` alone crashes on even lengths: `fast` itself can be null, and then `fast->next` is undefined behavior.
- `fast != nullptr` alone crashes on odd lengths: `fast->next` can be null while `fast` is not, and then `fast->next->next` dereferences null.
- Both together handle both parities safely.

---

## 11. Loop boundary off-by-one: `> 0` vs `>= 0`

`while (i > 0 || j > 0)` stops **before** processing index 0. But index 0 is still valid, meaningful data (the last item to process), not a sentinel to exclude.
- Walking indexes down to and including 0: `while (i >= 0 || j >= 0)` (plus `|| carry` if needed, see section 11 of `Notes_strings.md`).
- The real "nothing left" state is when the index goes **negative** (`< 0`), not when it reaches 0. Index 0 is the last valid index of anything.

---

## 12. Majority element: the floor(n/2) detail

"Appears more than floor(n/2) times" means `count > floor(n/2)`, so `count >= floor(n/2) + 1`: strictly more than the **floored** half.

The smallest count that is a majority:
```
n = 6:  floor(6/2) = 3   -> need count >= 4
n = 7:  floor(7/2) = 3   -> need count >= 4   (3.5 is not reachable by an integer count anyway)
```
This guarantee (a true majority always wins any one-against-all cancelling) is **why Boyer-Moore Voting works**: no other element or mix of elements has enough occurrences to cancel the true majority out completely.

**Boyer-Moore Voting:** keep one candidate and a count. An element equal to the candidate adds 1, and any other element subtracts 1. When the count reaches 0, the current element becomes the new candidate with count 1. For 169 Majority Element:
```cpp
int majorityElement(vector<int>& nums) {
    int candidate = nums[0], count = 0;
    for (int x : nums) {
        if (x == candidate) count++; else count--;
        if (count == 0) { candidate = x; count = 1; }
    }
    return candidate;
}
```
- O(n) time, O(1) space.
- There is no second pass to check the count against n/2, because the problem (169) guarantees that a majority element exists. Without that guarantee the code still returns some value (`[1, 2, 3]` gives 3), so count the candidate in a second pass.

---

## 13. Graph / grid BFS: mark visited at push time, not pop time

**BFS vs DFS:** BFS uses a **queue** and visits the **closest** nodes first, level by level. DFS follows a single path to a dead end before backtracking.

**The classic bug ("delayed marking"):** marking a cell or node visited when it is **popped** from the queue, instead of when it is **pushed**.

The bug in code:
```cpp
// wrong: marks on pop
while (!q.empty()) {
    auto [i, j] = q.front(); q.pop();
    grid[i][j] = VISITED;          // <-- too late
    for (each neighbor (nx, ny))
        if (grid[nx][ny] == UNVISITED)
            q.push({nx, ny});
}
```
- **Why it is wrong:** a cell can have several unvisited neighbors in the queue at the same time, all pointing back to it. The cell is not marked visited until it is popped, so every one of those neighbors sees it as still unvisited and pushes it **again** before it is ever processed. The same cell ends up in the queue many times.
- **Example:** a 2x2 block of connected land. `(1,1)` has two neighbors, `(0,1)` and `(1,0)`. If you mark on pop, both can push `(1,1)` before its first copy is popped.
- **Impact:** the queue fills with duplicate entries, so an O(m·n) BFS becomes far slower: a classic cause of TLE in flood-fill problems (200 Number of Islands). It can also double count anything tallied per visited cell.

**Fix: mark visited at push time**, including the very first (starting) node:
```cpp
q.push({start_i, start_j});
grid[start_i][start_j] = VISITED;      // mark immediately

while (!q.empty()) {
    auto [i, j] = q.front(); q.pop();
    for (each neighbor (nx, ny))
        if (grid[nx][ny] == UNVISITED) {
            grid[nx][ny] = VISITED;     // mark before pushing
            q.push({nx, ny});
        }
}
```
- Now each cell is pushed exactly once: true O(m·n) time, and O(m·n) worst-case space (the largest queue, for example a solid block of land).

**Rule of thumb:** set "visited" when a node is **added** to the queue, never when it is removed. The same bug and fix show up in shortest-path and multi-source BFS.

---

## 14. Graph representations: adjacency list vs adjacency matrix

**`V`:** the number of vertices (nodes): `n` in most problem statements.

**`E`:** the number of edges (connections): `edges.size()` in most problems.

### 14.1 Adjacency matrix: a 2D array

Building one:
```cpp
vector<vector<int>> graph(n, vector<int>(n, 0));
graph[u][v] = 1;  // edge from u to v
```
- **Structure:** an `n × n` matrix where `graph[i][j] = 1` means the edge `i -> j` exists and `0` means no edge. For undirected graphs it is symmetric (`graph[i][j] == graph[j][i]`).
- **Space O(V²):** it **always** allocates `n²` cells, whatever the actual edge count. Example: 10,000 nodes with 100 edges still allocate 100,000,000 cells, using only 200 of them.
- Finding the neighbors of vertex `i` means scanning the whole row (below), so BFS / DFS costs O(V) per vertex and O(V²) in total, even if only E edges exist.

Scanning a row for neighbors:
```cpp
for (int j = 0; j < n; j++)
    if (graph[i][j] == 1) { /* j is a neighbor */ }
```
Use cases (rare):
- Dense graphs, where `E ≈ V²` (nearly every pair connected).
- When you need O(1) edge-existence checks very frequently.
- Algorithms such as Floyd-Warshall (all-pairs shortest paths) that iterate over all `V²` pairs anyway.

### 14.2 Adjacency list: a vector of vectors

Building one:
```cpp
vector<vector<int>> graph(n);  // n empty vectors
graph[u].push_back(v);         // add edge u->v
graph[v].push_back(u);         // undirected: add reverse too
```
- **Structure:** an array of `V` dynamic lists. `graph[i]` holds only the **actual** neighbors of vertex `i`.
- **Space O(V + E):** the outer structure is `V` vectors (one per vertex, possibly empty). The inner elements across all vectors total `2E` for undirected graphs (each edge is stored twice) or `E` for directed ones.

Breakdown for `V = 5`, `E = 6`:
```
graph[0] = [1, 2]       // 2 elements
graph[1] = [0, 3]       // 2 elements
graph[2] = [0, 3, 4]    // 3 elements
graph[3] = [1, 2, 4]    // 3 elements
graph[4] = [2, 3]       // 2 elements
Total: 5 (outer) + 12 (inner) = 17 units
```
- **Why "V + E", not "V × E":** you **add** the space of the structure (`V` vectors) and of the data (the sum of all inner sizes, `2E`). A matrix multiplies because all `V` rows have `V` columns, while list rows differ in size (their degree).
- Neighbors of `i`: `for (int neighbor : graph[i]) { /* process */ }`, O(degree). BFS / DFS therefore touches each edge at most twice (undirected), O(V + E) in total.
- Checking one edge is a linear search of `graph[u]`. Use `unordered_set<int>` instead of `vector<int>` for O(1) average lookup if needed.

Use cases (99% of graph problems):
- Sparse graphs (`E << V²`): real-world graphs are nearly always sparse.
- BFS, DFS and shortest-path algorithms (Dijkstra, Bellman-Ford).
- Most LeetCode and interview graph problems.

### 14.3 Adjacency matrix vs list: cost of each operation

| Operation         | Adjacency matrix | Adjacency list   |
|-------------------|------------------|------------------|
| Space             | O(V²)            | O(V + E)         |
| Check edge exists | O(1)             | O(degree) / O(V) |
| Get all neighbors | O(V)             | O(degree)        |
| Add edge          | O(1)             | O(1)             |
| BFS / DFS total   | O(V²)            | O(V + E)         |

Real-world impact (LeetCode constraint example: `V ≤ 2×10⁵`, `E ≤ 2×10⁵`):
```
Matrix:   2×10⁵ × 2×10⁵ = 4×10¹⁰ ints ≈ 160 GB   (impossible: out of memory)
List:     2×10⁵ + 4×10⁵ = 6×10⁵ ints ≈ 2.4 MB    (fits easily)
```
Standard template, 1971 Find if Path Exists in Graph:
```cpp
bool validPath(int n, vector<vector<int>>& edges, int source, int destination) {
    if (source == destination) return true;

    // Build adjacency list: O(V + E) space
    vector<vector<int>> graph(n);
    for (auto& edge : edges) {
        graph[edge[0]].push_back(edge[1]);
        graph[edge[1]].push_back(edge[0]);
    }

    // BFS
    queue<int> q;
    vector<bool> visited(n, false);

    q.push(source);
    visited[source] = true;

    while (!q.empty()) {
        int curr = q.front();
        q.pop();

        if (curr == destination) return true;

        // Only iterate actual neighbors: O(degree) per vertex
        for (int neighbor : graph[curr]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;  // mark at push time (see section 13)
                q.push(neighbor);
            }
        }
    }

    return false;
}
```
Common bugs:
- Forgetting to add **both** directions for undirected graphs (`graph[u].push_back(v)` **and** `graph[v].push_back(u)`).
- Using `graph.size()` when you meant `graph[i].size()` (outer size vs inner size).
- Trying to access `graph[u][v]` like a matrix when `graph[u]` is a list: a compile error or a logic bug (`v` is an index into the neighbor list, not a vertex-ID check).
- Not initializing the visited array, or reusing a stale one across several BFS / DFS calls in a loop.

---

## 15. Related notes

- [`Notes_containers.md`](Notes_containers.md): container methods, iterators and `map`
- [`Notes_stl_internals.md`](Notes_stl_internals.md): how the containers store their elements
- [`Notes_heap.md`](Notes_heap.md): `priority_queue`
- [`Notes_bits.md`](Notes_bits.md): bit operators and tricks
- [`Notes_strings.md`](Notes_strings.md): `string` operations
