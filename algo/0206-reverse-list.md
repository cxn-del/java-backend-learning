# 206. 反转链表（简单）

**日期**：2026-12-30 ｜ **标签**：链表 / 指针

> 复盘框架由 Claude 整理（基于我的多次尝试与订正）。

## 题目
给你单链表的头节点 `head`，反转链表并返回反转后的头节点。

```
输入：1 → 2 → 3 → 4 → 5
输出：5 → 4 → 3 → 2 → 1

输入：head = []
输出：[]

输入：head = [1]
输出：[1]
```

## 我的第一版思路（踩过的坑）

想用 `cur`、`pre`、`n` 三个指针边遍历边反转，但：

1. 先 `pre = cur; cur = cur.next; cur.next = pre;` —— 改的是"下一个节点"的指针，且移动 `cur` 用了已经被改过的 `cur.next` → 1↔2 成环 / 死循环
2. `n = cur.next` 写在循环外，`head == null` 时 NPE
3. `pre` 更新慢一拍，循环结束时 `pre` 停在倒数第二个节点，返回的不是新头
4. `return` 漏写 / 返回了错误的节点

## 最优思路：三指针，四步顺序不能换

```
循环不变量：pre = 已反转部分的头；cur = 待处理的第一个节点
每轮：
  1. 存 next  →  n = cur.next       （必须在改指针之前！）
  2. 改指针    →  cur.next = pre
  3. pre 前进  →  pre = cur
  4. cur 前进  →  cur = n           （用保存的 n，不能用 cur.next）
循环结束（cur == null）：pre 就是新头
```

```java
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode cur = head;
        ListNode pre = null;

        while (cur != null) {
            ListNode n = cur.next;   // 1. 先保存原来的后继
            cur.next = pre;          // 2. 当前节点反转，next 指向前一个
            pre = cur;               // 3. pre 前进到当前节点
            cur = n;                 // 4. cur 用保存的 n 前进
        }
        return pre;                  // pre 就是新的头
    }
}
```

**复杂度**：时间 O(n)，空间 O(1)

`[1,2,3]` 走一遍：

| 轮次 | cur | n | cur.next = pre | pre | cur = n |
|---|---|---|---|---|---|
| 1 | 1 | 2 | 1.next = null | 1 | 2 |
| 2 | 2 | 3 | 2.next = 1 | 2 | 3 |
| 3 | 3 | null | 3.next = 2 | 3 | null |
| 结束 | | | | return 3 → 3→2→1 ✅ | |

## 我的复盘（关键领悟）

- `cur.next = pre` 改的是**cur 当前所指节点**的 next 字段
- 一旦 `cur` 变量移动了，"cur 所指的节点"就变了——所以不能先移动再改指针
- 改 `cur.next` 之前必须把原后继存进 `n`，否则原后继丢失、前进会走回头路
- 在纸上画方框 + 箭头，比反复改代码更能看清顺序

## 易错点

1. 四步顺序：存 next → 改指针 → pre 前进 → cur 前进
2. `cur` 前进用 `n`，不用 `cur.next`
3. `while (cur != null)` 从头节点开始处理，空链表自然不进循环返回 null；单节点返回自身
4. 返回 `pre`，不是 `head`（head 已变成尾节点）
5. 递归写法也可以：`head.next.next = head; head.next = null;` 但用迭代版即可

## 同类题（后续刷）
- LeetCode 92 反转链表 II
- LeetCode 24 两两交换链表中的节点
- LeetCode 25 K 个一组翻转链表
- LeetCode 234 回文链表
