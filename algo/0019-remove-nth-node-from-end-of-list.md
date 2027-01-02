# 19. 删除链表的倒数第 N 个节点（中等）

**日期**：2027-01-02 ｜ **标签**：链表 / 双指针

> 复盘框架由 Claude 整理（基于我的思路与代码），"我的复盘"可按自己的体会补充。

## 题目
给你一个链表，删除链表的倒数第 `n` 个节点，并返回链表的头节点。

```
输入：head = [1,2,3,4,5], n = 2
输出：[1,2,3,5]          （删掉倒数第 2 个：4）

输入：head = [1], n = 1
输出：[]
```

约束：`1 ≤ n ≤ 链表长度`。

## 我的思路：两遍遍历（求长度 + 移动到目标）

1. 先遍历一遍求链表长度 `length`
2. `pre = null, p = head`，`for` 循环走 `length - n` 次（`pre = p; p = p.next;`）
   - 走 `length - n` 步后，`p` 正好指向要删的节点（索引 `length - n`），`pre` 是它的前驱
3. 删除：
   - 如果 `pre == null`（删的是头节点，即 `n == length`）→ 新头是 `head.next`
   - 否则 `pre.next = p.next`
4. 返回 `head`

**为什么是 `length - n` 次？** 从 head（索引 0）走 k 步到索引 k 的节点；倒数第 n 个 = 正数第 `length - n + 1` 个 = 索引 `length - n`。

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        if (head == null) return null;

        // 1. 求长度
        int length = 0;
        for (ListNode cur = head; cur != null; cur = cur.next) {
            length++;
        }

        // 2. pre 是 p 的前驱，走 length - n 步
        ListNode pre = null;
        ListNode p = head;
        for (int i = 0; i < length - n; i++) {
            pre = p;
            p = p.next;
        }

        // 3. 删除
        if (pre == null) {          // 删的是头节点
            return head.next;
        }
        pre.next = p.next;
        return head;
    }
}
```

**复杂度**：时间 O(n)（两遍），空间 O(1)

## 最优思路：快慢指针（一遍遍历）

1. 建 `dummy` 指向 head，`fast`、`slow` 都从 `dummy` 出发
2. `fast` 先走 **`n + 1` 步**（多走 1 步是为了让 slow 最后停在要删节点的**前驱**上）
3. `fast`、`slow` 同时走，直到 `fast == null`
4. 此时 `slow.next` 就是要删的节点：`slow.next = slow.next.next`
5. 返回 `dummy.next`

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode fast = dummy;
        ListNode slow = dummy;

        for (int i = 0; i < n + 1; i++) {
            fast = fast.next;
        }
        while (fast != null) {
            fast = fast.next;
            slow = slow.next;
        }

        slow.next = slow.next.next;
        return dummy.next;
    }
}
```

`[1,2,3,4,5], n=2` 走一遍：fast 从 dummy 走 3 步到 3；然后 fast/slow 同走 → fast 到 5、null 时 slow 停在 3；删 `slow.next`（4）→ `1→2→3→5`。

dummy 的好处：删头节点（`[1,2], n=2`）时 `slow` 就是 dummy，`dummy.next = 2`，不用特判。

**复杂度**：时间 O(n)，空间 O(1)

## 我的复盘（原来错在哪）

1. 循环次数写成 `length - n + 1`（多走一步，删成了倒数第 1 个）→ 应为 `length - n`
2. 删头节点返回 `pre`（是 null）→ 应返回 `head.next`
3. 开头 `if (head == null || head.next == null) return null;` 只在 n=1 时对，可以去掉统一处理
4. `pre` 初始为 null + 每轮 `pre = p; p = p.next;` 是正确的双指针推进

## 易错点

1. 循环次数 `length - n` 别多算 1
2. 删头节点：`pre == null` → 返回 `head.next`（不能返回 pre/null）
3. 删除后 `return head`，不是 `return p`
4. 快慢指针法：`fast` 从 dummy 走 `n + 1` 步；如果走 n 步，slow 会停在目标节点而不是前驱
5. 题目保证 n 合法（1 ≤ n ≤ length）
6. 删除后可以 `p.next = null` 断开（可选）

## 同类题（后续刷）
- LeetCode 876 链表的中间节点（快慢指针）
- LeetCode 141 / 142 环形链表（快慢指针）
- LeetCode 203 移除链表元素
- LeetCode 24 两两交换链表中的节点
