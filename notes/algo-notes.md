# 算法题复盘（LeetCode）

> 规则：每道题按固定格式记录——**题目 → 我的第一版思路 → 最优思路 → 代码 → 复杂度 → 易错点 → 同类题**。
> 复盘不是抄题解，而是写清楚"我当时为什么没想到"。

---

## 1. 两数之和（LeetCode 1，2026-12-21）

**题目**：给定整数数组 `nums` 和目标值 `target`，找出和为 `target` 的两个数，返回它们的下标。可以假设每种输入只对应一个答案，且同一个元素不能使用两次。

### 我的第一版：暴力枚举
两层循环枚举所有 `(i, j)`，判断 `nums[i] + nums[j] == target`。

```java
public int[] twoSum(int[] nums, int target) {
    for (int i = 0; i < nums.length; i++) {
        for (int j = i + 1; j < nums.length; j++) {
            if (nums[i] + nums[j] == target) {
                return new int[]{i, j};
            }
        }
    }
    return new int[]{};
}
```

- 时间复杂度 O(n²)（两层循环），空间复杂度 O(1)
- 问题：每找 `nums[i]` 的搭档都要把后面整个数组扫一遍，重复劳动

### 最优思路：HashMap 空间换时间
换个角度：遍历到 `nums[i]` 时，我要找的是 `target - nums[i]`（叫它 `need`）**之前有没有出现过**。
"某个值有没有出现过、在哪个下标"——这正是 HashMap 擅长的（值是 key，下标是 value）。
每次查找是 O(1)，整体一遍循环就够。

```java
public int[] twoSum(int[] nums, int target) {
    // key：已经见过的数字；value：它的下标
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int need = target - nums[i];
        if (map.containsKey(need)) {          // 之前出现过搭档
            return new int[]{map.get(need), i};
        }
        map.put(nums[i], i);                  // 先查再存，避免同一个元素用两次
    }
    return new int[]{};
}
```

- 时间复杂度 **O(n)**：每个元素最多进 map 一次、查一次，都是 O(1)
- 空间复杂度 **O(n)**：最坏情况下 map 存 n 个元素
- 本质：用额外空间把"找搭档"从 O(n) 降到 O(1)

### 我的复盘（为什么一开始没想到）
- 只会"两层循环试所有组合"的直觉；没养成"**用数据结构记住已经见过的东西**"的思路
- 看到"查找某个值是否存在"应该条件反射想到 **HashMap / HashSet**

### 易错点
1. **先查再存**：先 `put` 再查，遇到 `[3, 3], target = 6` 时会把同一个下标用两次（或者返回重复下标）
2. 返回值是 `int[]`，不是 boolean；题目假设一定有答案，循环外兜底返回空数组
3. 不需要排序：返回的是原数组下标，排序会打乱下标（如果要"返回值"另说）
4. key 存数字、value 存下标；不要反过来（要找的是值，所以值做 key）

### 同类题（后续刷）
- LeetCode 167 两数之和 II —— 输入有序数组，用**双指针** O(n) O(1)
- LeetCode 15 三数之和 —— 排序 + 双指针 + 去重
- LeetCode 454 四数相加 II —— HashMap 计数
- LeetCode 217 存在重复元素、242 有效的字母异位词 —— 哈希表入门

---

## 2. （下一题模板）

**题目**：

**我的第一版思路**：

**最优思路**：

```java
```

**复杂度**：时间 O( )，空间 O( )

**我的复盘（为什么没想到 / 卡在哪）**：

**易错点**：

**同类题**：
