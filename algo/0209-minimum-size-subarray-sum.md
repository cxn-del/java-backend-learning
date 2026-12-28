# 209. 长度最小的子数组（中等）

**日期**：2026-12-28 ｜ **标签**：数组 / 滑动窗口 / 前缀和

> 复盘框架由 Claude 代写，"我的复盘"请改成你自己的真实想法。

## 题目
给定一个含有 `n` 个**正整数**的数组 `nums` 和一个正整数 `target`，找出该数组中满足其和 **≥ target** 的**长度最小的连续子数组**，并返回其长度。如果不存在符合条件的子数组，返回 `0`。

```
输入：target = 7, nums = [2,3,1,2,4,3]
输出：2
解释：子数组 [4,3] 的和为 7，长度最短

输入：target = 4, nums = [1,4,4]
输出：1

输入：target = 11, nums = [1,1,1,1,1,1,1,1]
输出：0
```

约束：`n ≤ 10^5`，`nums[i]` 为正整数。

## 我的第一版思路：暴力枚举（会超时）

### 写法一：两层循环 O(n²)

固定左端点 `left`，从 `left` 开始往右累加 `sum`，第一次让 `sum >= target` 时的 `right` 就是"以 left 为起点的最短子数组"：

```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int n = nums.length;
        int minLen = Integer.MAX_VALUE;
        for (int left = 0; left < n; left++) {
            int sum = 0;
            for (int right = left; right < n; right++) {
                sum += nums[right];
                if (sum >= target) {
                    minLen = Math.min(minLen, right - left + 1);
                    break;   // 全是正数，继续加只会更长
                }
            }
        }
        return minLen == Integer.MAX_VALUE ? 0 : minLen;
    }
}
```

- 时间 **O(n²)**，空间 O(1)
- `n = 10^5` 时最坏约 10^10 次运算 → **超时**
- 还有最朴素的 O(n³) 写法（left、right、再一层循环求和），用累加 `sum` 替代就是上面的 O(n²)

**暴力法的重复劳动**：`left = 0` 时从 0 累加到 right；`left = 1` 时又从 1 重新累加——中间很多元素被反复加。

## 最优思路：滑动窗口（同向双指针）

关键观察：**数组全是正数** →
- `right` 往右扩，窗口和一定变大
- `left` 往右收，窗口和一定变小

所以窗口和是**单调**的，可以用两个指针不回头地滑：

1. `right` 不断往右加，把窗口撑到 `sum >= target`
2. 一旦满足，就**尝试缩小**（`left` 右移），每缩一次都更新最短长度，直到 `sum < target` 为止
3. 继续扩 `right`

```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int left = 0;
        int sum = 0;
        int minLen = Integer.MAX_VALUE;

        for (int right = 0; right < nums.length; right++) {
            sum += nums[right];                 // 右边界扩展

            while (sum >= target) {             // 窗口满足条件：尝试缩小
                minLen = Math.min(minLen, right - left + 1);
                sum -= nums[left];              // 左边界收缩
                left++;
            }
        }

        // 一次都没满足过 → 返回 0
        return minLen == Integer.MAX_VALUE ? 0 : minLen;
    }
}
```

**复杂度**：时间 **O(n)**（`right` 走 n 次，`left` 最多走 n 次，每个元素最多被加一次、减一次），空间 **O(1)**

**手动走一遍**：`nums = [2, 3, 1, 2, 4, 3], target = 7`

| right | 加入 | sum | 满足 ≥7？缩窗口 | minLen |
|---|---|---|---|---|
| 0 | 2 | 2 | 否 | ∞ |
| 1 | 3 | 5 | 否 | ∞ |
| 2 | 1 | 6 | 否 | ∞ |
| 3 | 2 | 8 | `[2,3,1,2]` len4 → 去掉 2，sum=6 | 4 |
| 4 | 4 | 10 | `[3,1,2,4]` len4 → 去掉 3→7；`[1,2,4]` len3 → 去掉 1→6 | 3 |
| 5 | 3 | 9 | `[2,4,3]` len3 → 去掉 2→7；`[4,3]` len2 → 去掉 4→3 | **2** |

## 我的复盘（为什么一开始没想到 / 卡在哪）

- 第一反应是"枚举所有子数组"；看到"**连续子数组 + 全是正数**"要考虑滑动窗口
- 暴力法里每个 left 都从头累加 → 重复计算；滑动窗口复用同一个窗口，左右指针都不回头
- 内层必须用 **`while`** 而不是 `if`：一个 right 可能连续收缩多次才能找到最短窗口。例如 `[1,5,2], target=5`，如果只缩一次会得到 2，正确答案是 1

## 易错点

1. **`while` 不是 `if`**（见上）
2. **结果何时为 1**：单个元素 ≥ target 时，while 会一直缩到只含该元素，`minLen` 必然被更新为 1；也可以 `if (minLen == 1) return 1;` 提前返回
3. `minLen` 初始值用 `Integer.MAX_VALUE` 或 `n + 1`，不能是 0；最后没找到返回 0
4. 长度是 `right - left + 1`，别漏 `+1`
5. 缩小窗口时先更新 `minLen`，再 `sum -= nums[left]; left++;`
6. 滑动窗口成立的前提是**数组元素全为正数**（窗口和单调）；有负数时不能用（要用前缀和 + 单调队列）
7. 返回值：不存在返回 **0**

## 同类题（后续刷）
- LeetCode 3 无重复字符的最长子串（滑动窗口）
- LeetCode 76 最小覆盖子串（滑动窗口 + 哈希计数，较难）
- LeetCode 713 乘积小于 K 的子数组（滑动窗口计数）
- LeetCode 904 水果成篮（滑动窗口）
