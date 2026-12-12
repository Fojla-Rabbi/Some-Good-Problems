## Links
- [Senior](https://www.asksenior.in/learn)
- [TLE Eliminators](https://www.tle-eliminators.com)


## ICPC

<details>
<summary>Problems</summary>

- [GCD](https://codeforces.com/gym/105588/problem/G)
  <details>
  <summary>Note</summary>
  This problem can be solved very easily with BFS. But if I wanted to solve it using DFS or DP
    then I must need to know the upper bound of the answer. And it is 26!

    But HOW?

    Simply think for two even numbers (both a, b are even), now if gcd(a, b) = 8, then definitely one of them is not divisible
    by 16 (if so, then gcd would be 16). Now I can make that number divisible by 16 by subtracting 8. Because the next and previous
    multiples of that number must be divisible by 16. Like say the number is 24, then previous = 16, next = 32.

    So, I can always subtract **next power of two** within at most 2 operations. 

    Why at most 2?

    Because say both of the current a and b are not divisible by 16, then I must subtract 8 (gcd(a, b)) from both, then in the
    next operation gcd will be 16. And I can subtract 16 then. So, I can subtract 2 then 4 then 8 then 16.....2^k...
    and for making each such subtraction I need at most 2 operations. So for a = 5000, it can be 2 * log(5000) = 2 * 12 = 24.
    But if both a and b are initially odd then need to subtract 1 from each first, so max = 26.
  </details>

</details>

# DP Problem List

- [DP Sheet AtCoder](https://atcoder.jp/contests/dp/tasks)
- [DP Sheet CSES](https://cses.fi/problemset/)
- [Divisible Group Sums](https://vjudge.net/problem/lightoj-1125)
- [Knapsack 2](https://atcoder.jp/contests/dp/tasks/dp_e)
  <details>
  <summary>📝 Note</summary>

  **Key idea:** In normal knapsack, $dp[w]$ stores the *maximum value* for weight $w$. Here $W$ can be as large as $10^9$, so that table is impossible. But the values are small ($v_i \le 10^3$), so we **swap the roles**.

  **State:**

  $$dp[v] = \text{minimum weight needed to get a total value of exactly } v$$

  **Base case:** $dp[0] = 0$ and every other $dp[v] = \infty$.

  **Transition** (for each item $i$, loop $v$ from high to low):

  $$dp[v] = \min\bigl(dp[v],\ dp[v - v_i] + w_i\bigr)$$

  **Answer:** the largest $v$ such that $dp[v] \le W$.

  ```cpp
  for (int i = 0; i < n; i++)
      for (int v = maxV; v >= val[i]; v--)
          dp[v] = min(dp[v], dp[v - val[i]] + wt[i]);
  ```

  **Complexity:** $O(N \cdot \sum v_i)$, which is about $100 \times 10^5 = 10^7$.

  > ⚠️ Use `long long` for the weights, and loop $v$ **downwards** so each item is used at most once.

  </details>
- [An Easy LCS](https://vjudge.net/problem/lightoj-1110)
- [Coin Change (II)](https://vjudge.net/problem/lightoj-1232)
- [Candies](https://atcoder.jp/contests/dp/tasks/dp_m)
  <details>
  <summary>📝 Note</summary>

  **Problem in one line:** Count the ways to give exactly $K$ candies to $N$ children, where child $i$ gets between $0$ and $a_i$ candies.

  **State:** $dp[i][j]$ = number of ways to give $j$ candies using the first $i$ children.

  **Transition:**

  $$dp[i][j] = \sum_{t=0}^{\min(a_i,\, j)} dp[i-1][j-t]$$

  This is a *range sum* over the previous row, so use a **prefix sum** to make each state $O(1)$:

  $$dp[i][j] = P[j] - P[j - a_i - 1]$$

  where $P[x] = \sum_{y \le x} dp[i-1][y]$.

  | Version              | Time           |
  |----------------------|----------------|
  | Direct sum           | $O(N K^2)$     |
  | With prefix sums     | $O(N K)$       |

  Remember to take everything modulo $10^9 + 7$.

  </details>
- [Increasing Subsequence](https://cses.fi/problemset/task/1145)
- [Removal Game](https://cses.fi/problemset/task/1097)
  <details>
  <summary>📝 Note</summary>

  **Key idea:** Both players play optimally, so instead of tracking two scores, track only the **score difference** (current player − opponent).

  **State:** $dp[l][r]$ = the best difference the player to move can get from the subarray $a[l \ldots r]$.

  **Transition:** the player takes either the left end or the right end, and then the roles swap (so the opponent's best difference is *subtracted*):

  $$dp[l][r] = \max\bigl(a[l] - dp[l+1][r],\ a[r] - dp[l][r-1]\bigr)$$

  **Base case:** $dp[i][i] = a[i]$.

  **Answer:** Let $S$ be the total sum. Player 1's score $X$ satisfies

  $$X - (S - X) = dp[0][n-1] \quad\Rightarrow\quad X = \frac{S + dp[0][n-1]}{2}$$

  **Complexity:** $O(n^2)$ time and memory, with $n \le 5000$.

  </details>
- [Two Sets II](https://cses.fi/problemset/task/1093)
- [Slimes](https://atcoder.jp/contests/dp/tasks/dp_n)
- [Array Walk](https://codeforces.com/contest/1389/problem/B)
  <details>
  <summary>📝 Note</summary>

  **Why do we need `total_left_move` as a DP state, but not `total_move`?**

  The reason is that `total_left_move` affects our future choices, while `total_move` does not.

  Let's consider a simple example where `z = 2` and `k = 5`.

  Suppose we reach index `i = 3` with `prev_move = 1` (meaning our last move was to the right) through two different paths.

  - **Path A:** We have used 0 left moves so far. So, we can still use up to 2 left moves in the remaining steps.
  - **Path B:** We have already used all 2 left moves. So, we cannot move left anymore and can only move right.

  Although both paths reach the same index with the same `prev_move`, their future possibilities are different.

  If we only use `dp[i][prev_move]`, the DP considers these two situations identical. Suppose Path B reaches this state first and its result is stored in `dp[3][1]`. Later, when Path A reaches the same state, the DP returns the previously calculated result without considering its remaining 2 left moves.

  As a result, we lose the opportunity to explore potentially better answers.

  That's why `total_left_move` must be included in the DP state. It helps distinguish situations where the number of remaining left moves is different.

  On the other hand, `total_move` does not need to be a DP state. It increases by 1 after every move, whether we move left or right. We only need it to check whether the total number of moves has exceeded `k`. It does not change our future choices independently of the other state variables.

  </details>
- [Division Path](https://codeforces.com/contest/2295/problem/E)
  <details>
  <summary>📝 Note</summary>

  **How can we get a sequence where $x_i \ge x_j$ and $y_i \ge y_j$?**

  I mean: current `x` ≥ previous `x` and current `y` ≥ previous `y`.

  </details>
## Dynamic Programming

<details>
<summary>Problems</summary>

- [DP Sheet AtCoder](https://atcoder.jp/contests/dp/tasks)
- [DP Sheet CSES](https://cses.fi/problemset/)
- [Divisible Group Sums](https://vjudge.net/problem/lightoj-1125)
- [Knapsack 2](https://atcoder.jp/contests/dp/tasks/dp_e)
- [An Easy LCS](https://vjudge.net/problem/lightoj-1110)
- [Coin Change (II)](https://vjudge.net/problem/lightoj-1232)
- [Candies](https://atcoder.jp/contests/dp/tasks/dp_m)
- [Increasing Subsequence](https://cses.fi/problemset/task/1145)
- [Removal Game](https://cses.fi/problemset/task/1097)
- [Two Sets II](https://cses.fi/problemset/task/1093)
- [Slimes](https://atcoder.jp/contests/dp/tasks/dp_n)
- [Array Walk](https://codeforces.com/contest/1389/problem/B)
  <details>
  <summary>Note</summary>
  In my solution, why it is needed to use total_left_move as state where total_move doesn't?</b><br>
  Why <b>total_left_move</b> changes the future?<br>Let's look at a concrete scenario where omitting total_left_move from the state breaks your logic. Assume $z = 2$ and $k = 5$. Imagine reaching index i = 3 with prev_move = 1 (meaning you just arrived here by moving right) via two different paths:<br><b>Path A</b>: You reached index 3 having used 0 left moves so far.From this point on, you are still allowed to make up to 2 left moves. This opens up options to cycle back and forth on high-value elements nearby.<br><b>Path B:</b> You reached index 3 having already used 2 left moves so far.From this point on, you are allowed to make 0 left moves. You can only move right.<br>If your DP table only checks dp[i][prev_move], it treats Path A and Path B as completely identical.If Path B reaches index 3 first in your recursion, it calculates the maximum score possible (which is heavily restricted because it cannot move left anymore) and stores it in dp[3[1]. Later, when Path A reaches index 3, your code sees that dp[3][1] is already calculated, skips the recursion, and blindly returns that heavily restricted score—completely wiping out its ability to use its 2 available left moves.<br><br> On the other hand, the <b>total_move</b> part is very straightforward. It is increasing each time whether moving to left or right and it is needed only for cheaking whether total moves exceeding k or not.
  </details>
- [Unexpected Precipitation](https://codeforces.com/contest/2292/problem/D)
- [Division Path](https://codeforces.com/contest/2295/problem/E)
   <details>
  <summary>Note</summary>
   How can we get a sequence where ```math x_i >= x_j and y_i >= y_j ```??
     ```math
    x_1+x_2+\cdots+x_k=n
    ```
  </details>

</details>


## Number Theory

<details>
<summary>Problems</summary>

- [No Cost Too Great (Easy Version)](https://codeforces.com/contest/2154/problem/C1)
- [Stable Groups](https://codeforces.com/contest/1539/problem/C)
- [M-arrays](https://codeforces.com/contest/1497/problem/B)
- [Ugly Numbers](https://vjudge.net/problem/uva-136)
- [Chef and Prime Divisors](https://vjudge.net/problem/codechef-chapd)
- [Again Prime? No Time.](https://vjudge.net/problem/uva-10780)
- [Trailing Zeroes (I)](https://vjudge.net/problem/lightoj-1028)
- [Integer Divisibility](https://vjudge.net/problem/lightoj-1078)
- [Divisors 2](https://vjudge.net/problem/spoj-div2)
- [Odd Numbers of Divisors](https://vjudge.net/problem/spoj-odddiv)
- [Swords](https://codeforces.com/contest/1216/problem/D)
- [Power Sequence](https://codeforces.com/contest/1397/problem/B)
- [How Many bases?](https://vjudge.net/problem/uva-12216)
- [Elections in Saransk (easy version)](https://codeforces.com/contest/2236/problem/F1)
- [Row GCD](https://codeforces.com/contest/1459/problem/C)
- [Two Divisors](https://codeforces.com/contest/1366/problem/D)

</details>


## Combinatorics

<details>
<summary>Problems</summary>

- [Tiles](https://codeforces.com/contest/1178/problem/C)

</details>


## Modulo and Binary Exponentiation

<details>
<summary>Problems</summary>

- [Modulo](https://vjudge.net/problem/Toph-modulo)
- [Geometric Progression](https://vjudge.net/problem/AtCoder-abc293_e)

</details>

## Graph Theory

<details>
<summary>Problems</summary>

- [Nearest Opposite Parity](https://codeforces.com/contest/1272/problem/E)
- [Trapped in the Witch's Labyrinth](https://codeforces.com/contest/2034/problem/C)
- [Drunken Maze](https://codeforces.com/contest/2041/problem/D)
- [ Village Guilds](https://codeforces.com/contest/2238/problem/C)

</details>


## Segment Tree

<details>
<summary>Problems</summary>

- [Number of Minimums on a Segment](https://codeforces.com/edu/course/2/lesson/4/1/practice/contest/273169/problem/C)
- [Interesting Array](https://codeforces.com/contest/482/problem/B)
- [SUM and REPLACE](https://codeforces.com/contest/920/problem/F)

</details>


## Offline Queries

<details>
<summary>Problems</summary>

- [Yaroslav and Divisors](https://codeforces.com/contest/301/problem/D)

</details>


## Bitmask

<details>
<summary>Problems</summary>

- [Preparing Olympiad](https://codeforces.com/contest/550/problem/B)
- [Little Girl and Maximum XOR](https://codeforces.com/contest/276/problem/D)
- [Sum of XOR Functions](https://codeforces.com/contest/1879/problem/D)
- [Interesting Array](https://codeforces.com/contest/482/problem/B)
- [Max Sum OR (Hard Version)](https://codeforces.com/contest/2146/problem/D2)
- [The 67th XOR Problem](https://codeforces.com/contest/2218/problem/E)
- [Test Generator](https://codeforces.com/contest/2203/problem/C)
- [XOR Problem](https://codeforces.com/contest/2271/problem/C)

</details>


## Binary Search

<details>
<summary>Problems</summary>

- [K-th Sum](https://codeforces.com/problemset/problem/XXXX)
- [Chat Ban](https://codeforces.com/problemset/problem/YYYY)
- [Scuza](https://codeforces.com/contest/1742/problem/E)
- [Ropes](https://codeforces.com/edu/course/2/lesson/6/2/practice/contest/283932/problem/B)

</details>


## Two Pointers

<details>
<summary>Problems</summary>

- [Monocarp's String](https://codeforces.com/problemset/problem/2145/C)
- [Binary Deque](https://codeforces.com/contest/1692/problem/E)
- [Hidden Knowledge of the Ancients](https://codeforces.com/contest/2149/problem/E)
- [Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/description/)

</details>


## Difference Array

<details>
<summary>Problems</summary>

- [Greg and Array](https://codeforces.com/contest/295/problem/A)
- [Karen and Coffee](https://codeforces.com/contest/816/problem/B)
- [Little Girl and Maximum Sum](https://codeforces.com/contest/276/problem/C)

</details>


## Just Fix It

<details>
<summary>Problems</summary>

- [Sum of Two Values](https://codeforces.com/problemset/gymProblem/102961/G)
- [ Subarray Divisibility](https://codeforces.com/problemset/gymProblem/102961/ZC)

</details>



## Regular Bracket Sequence

<details>
<summary>Problems</summary>

- [Cost of a Bracket Sequence](https://codeforces.com/contest/2233/problem/C)

</details>


## Random

<details>
<summary>Problems</summary>

- [Catching the Krug](https://codeforces.com/contest/2152/problem/B)
- [ Friends and the Restaurant](https://codeforces.com/contest/1729/problem/D)
- [Stone Age Problem](https://codeforces.com/contest/1679/problem/B)
- [Jumping Through Segments](https://codeforces.com/contest/1907/problem/D)
- [Production of Snowmen](https://codeforces.com/contest/2182/problem/C)
- [Racing](https://codeforces.com/contest/2110/problem/C))
- [Flower Boy](https://codeforces.com/contest/2106/problem/D)
- [Stepan and Permutation](https://codeforces.com/contest/2244/problem/C)
- [Lock and Unlock](https://codeforces.com/contest/2278/problem/D)
  <details>
  <summary>Note</summary>
  Where I struggled was I thought taking the global smallest group would be optimal. 
    But that is actually wrong.
    
    **Locking the left side or right side is only allowed.**
    Because of that, the right side tends to decrease to some value
    and left side tends to increase to some value, so ultimately both sides tend to **meet in the middle.**
    But locking somewhere in the middle will take the right side **far away** when increasing 
    while taking left close to the middle.
    
  </details>
 - [Balanced Bitstring](https://codeforces.com/contest/1404/problem/A)


</details>



## Super Implementation Technique

<details>
<summary>Problems</summary>

- [Divisible Pairs](https://codeforces.com/contest/1931/problem/D)
- [Find the Different Ones!](https://codeforces.com/contest/1927/problem/D)
- [Romantic Glasses](https://codeforces.com/contest/1915/problem/E)
- [Bracket Coloring](https://codeforces.com/contest/1837/problem/D)
- [Hypercarp and the Control Panel](https://codeforces.com/contest/2253/problem/B)
- [Sum of LDS](https://codeforces.com/contest/2128/problem/D)
- [Ultimate Value](https://codeforces.com/contest/2140/problem/C)
- [Annoying Game](https://codeforces.com/contest/2158/problem/C)
- [Inversion Graph](https://codeforces.com/contest/1638/problem/C)

</details>

## Need to be Handled Smartly

<details>
<summary>Problems</summary>

- [Mathematically Hard](https://vjudge.net/problem/lightoj-1007)
- [Primal Fear](https://vjudge.net/problem/spoj-vectar8)
- [Ugly Numbers](https://vjudge.net/problem/uva-136)
- [Chipmunk Theo and Equality](https://codeforces.com/contest/2231/problem/C)
- [Unique Activities](https://codeforces.com/gym/103081/problem/K)
</details>


## Dividing the Problem into Cases

Actually it is the most optimal way to **tackle a complex problem**. The solution will be longer but
it will be easier to implement and debug. Also there is a very **less chance to make mistakes** and
get it wrong.
             ---  [sahaun](https://codeforces.com/profile/sahaun) bhai

<details>
<summary>Problems</summary>

- [Sum of Distinct Values in a Matrix](https://codeforces.com/contest/2253/problem/C)
- [Always Changing](https://codeforces.com/contest/2252/problem/B)
</details>
