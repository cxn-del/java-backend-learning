# 142. 环形链表 II（中等）

**日期**：2027-01-02 ｜ **标签**：链表 / 快慢指针 / 哈希表

> 复盘框架由 Claude 整理（基于我的思路与问题），"我的复盘"可按自己的体会补充。

## 题目
给定一个链表的头节点 `head`，返回链表开始入环的第一个节点；如果链表无环，返回 `null`。

```
输入：head = [3,2,0,-4]，尾节点 -4 连回 2（索引 1）
输出：返回索引 1 的节点（值为 2）

输入：head = [1]，无环
输出：null
```

## 我的第一版思路（两层循环找"谁指向 p"）

- 外层 `p` 遍历每个节点，内层 `pre` 往后走，找有没有节点 `pre.next == p`
- 问题：
  1. **有环时内层 `while (pre != null)` 永远出不来**——pre 进环后在环里绕圈，`pre` 永远不是 null
  2. 写法 `if (pre.next = p)` 是赋值不是比较（要 `==`）；`pre = pre.next` 后 `pre` 可能为 null 再 `.next` 会 NPE
  3. 方法末尾缺少 return
  4. 即使能跑也是 O(n²)
- 也想过"先遍历一遍求长度再限制循环"——**不行**：有环时 `while (cur != null)` 求长度本身就死循环，长度根本算不出来

## 最优思路：快慢指针（Floyd 判环）

**第一步：判断有没有环**
`slow` 每次 1 步，`fast` 每次 2 步：
- 无环：`fast` 走到 null → 返回 null
- 有环：`fast` 在环里追上 `slow` → 相遇（每轮多走 1 步，最多一圈就追上，**不会死循环**）

**第二步：找环入口**
相遇后，把 `p` 放回 `head`，`p` 和 `slow`（在相遇点）**各走一步**，再次相遇处就是入口。

**为什么？** 设 head→入口 = a，入口→相遇点 = b，环长 L = b + c（c = 相遇点→入口）：
```
slow 走的距离 = a + b
fast 走的距离 = a + b + L        （fast 多绕了一圈/几圈）
fast = 2 × slow → a + b + L = 2(a + b) → a = L - b = c
```
即 head 到入口的距离 = 相遇点到入口的距离 → 两个指针同速走会在入口相遇。

```java
public class Solution {
    public ListNode detectCycle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;          // 慢的 1 步
            fast = fast.next.next;     // 快的 2 步
            if (slow == fast) {        // 相遇 → 有环
                ListNode p = head;
                while (p != slow) {    // 从头和相遇点同速走
                    p = p.next;
                    slow = slow.next;
                }
                return p;              // 再次相遇 = 环的入口
            }
        }
        return null;                   // fast 到 null → 无环
    }
}
```

**复杂度**：时间 O(n)，空间 O(1)

## 暴力但好懂的写法：HashSet

```java
public ListNode detectCycle(ListNode head) {
    Set<ListNode> seen = new HashSet<>();
    while (head != null) {
        if (!seen.add(head)) return head;   // 第二次遇到 → 入口
        head = head.next;
    }
    return null;
}
```
时间 O(n)，空间 O(n)。每个节点最多访问一次，不会死循环；面试再写快慢指针版。

## 我的复盘（卡在哪）

- 有环链表**不能**用"走到 null 为止"来遍历/求长度，否则死循环
- 两层循环的暴力思路在有环时会卡在内层
- 快慢指针两步走：先用 `slow/fast` 相遇判有环，再让一个指针回 head、同速走到相遇即为入口

## 易错点

1. 循环条件 `fast != null && fast.next != null`（两个都要判，不然 `fast.next.next` NPE）
2. 第二步是 `p = head`，而 `slow` 留在相遇点，**两个都每次走一步**
3. 返回的是相遇时的 `p`，不是 `slow`（虽然那时两者相等）
4. 无环返回 `null`
5. 有自环 `[1]` → 返回该节点；`[1,2]` 无环 → null
6. 结论记牢：**相遇后，一个回 head、一个留原地，同速走，再次相遇即环入口**

## 同类题（后续刷）
- LeetCode 141 环形链表（只判断有没有环）
- LeetCode 876 链表的中间节点（快慢指针）
- LeetCode 287 寻找重复数（快慢指针找环入口思想）
