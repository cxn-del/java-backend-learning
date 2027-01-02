# 24. 两两交换链表中的节点（中等）

**日期**：2027-01-01 ｜ **标签**：链表 / 指针 / 递归

> 复盘框架由 Claude 整理（基于我的思路与代码），"我的复盘"可按自己的体会补充。

## 题目
给你一个链表，两两交换其中相邻的节点，并返回交换后链表的头节点。
要求：**不能只交换节点里的值**，必须实际交换节点；节点数为奇数时最后一个节点不动。

```
输入：1 → 2 → 3 → 4
输出：2 → 1 → 4 → 3

输入：1 → 2 → 3
输出：2 → 1 → 3
```

## 我的思路（先交换第一对定新头 + 循环）

- 三个指针：`p` 这一对第一个、`n` 这一对第二个、`pre` 上一对的尾巴（前驱）
- 边界：`head == null || head.next == null` 直接 `return head`
- **先交换第一对**：`p.next = n.next; n.next = p;` 用 `q` 记录新头（`q = n`），`pre = p`（这一对现在变成 `n → p`，尾巴是原来的 p）
- 后面用 `while (p != null && p.next != null)` 循环处理剩下的对，每轮：
  1. `n = p.next`
  2. `p.next = n.next`（第一个指向下一对）
  3. `n.next = p`（第二个指回第一个）
  4. `pre.next = n`（前驱接上新头）
  5. `pre = p`（前驱走到这一对的尾巴）
  6. `p = p.next`（到下一对第一个）
- 最后返回记录的新头 `q`

```java
class Solution {
    public ListNode swapPairs(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        ListNode p = head;
        ListNode n = p.next;

        // 先交换第一对，确定新头
        p.next = n.next;      // 1 → 3
        n.next = p;           // 2 → 1
        ListNode q = n;       // 新头
        ListNode pre = p;     // 前驱 = 第一对的尾巴（1）
        p = p.next;           // 下一对第一个（可能为 null）

        while (p != null && p.next != null) {
            n = p.next;
            p.next = n.next;  // 3 → 后面
            n.next = p;       // 4 → 3
            pre.next = n;     // 前驱 → 4
            pre = p;          // 前驱走到这一对尾巴（3）
            p = p.next;       // 到下一对第一个
        }
        return q;
    }
}
```

## 另一种写法：dummy 虚拟头节点

```java
class Solution {
    public ListNode swapPairs(ListNode head) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode pre = dummy;
        ListNode p = head;

        while (p != null && p.next != null) {
            ListNode n = p.next;
            p.next = n.next;
            n.next = p;
            pre.next = n;
            pre = p;
            p = p.next;
        }
        return dummy.next;
    }
}
```

对比：核心循环完全一样；dummy 把"第一对"也当普通的一对处理，`pre.next = n` 第一轮就自动更新 `dummy.next`，所以**不用特判空/单节点、不用 `q`、不用写两遍交换逻辑**。

**复杂度**：时间 O(n)，空间 O(1)

## 我的复盘（错在哪 → 改对了什么）

1. 一开始以为 `p.next = n.next; n.next = p;` 之后要先把 `p` 改成下一对的节点，结果改丢/成环——**改指针前先想好顺序**
2. 漏了 `pre.next = n` 时，新头 2 没人指向，链表断
3. `pre` 更新成 `n` 是错的，**pre 应该是这一对的尾巴（原来的 p）**，即 `pre = p`
4. `n = p.next` 写在循环外，遇到 `[1,2]` 会 NPE——应放到循环体内，用 `while (p != null && p.next != null)` 保护
5. 忘记 `return q`（新头不是原 head）
6. 空判断要放在访问 `p.next` 之前

## 易错点

1. 循环条件 `p != null && p.next != null`：奇数个节点时最后单个自动留下
2. 每轮 5 步顺序：`p.next = n.next` → `n.next = p` → `pre.next = n` → `pre = p` → `p = p.next`
3. `pre` 永远指"上一对的尾巴"，不是下一个节点
4. 返回新头（`q` 或 `dummy.next`）

## 同类题（后续刷）
- LeetCode 206 反转链表
- LeetCode 92 反转链表 II
- LeetCode 25 K 个一组翻转链表（本题升级版）
