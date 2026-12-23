# 24. 两两交换链表中的节点（中等）

**日期**：2026-12-23 ｜ **标签**：链表 / 递归 / 指针

> 复盘框架由 Claude 代写，"我的复盘"请改成你自己的真实想法。

## 题目
给你一个链表，两两交换其中相邻的节点，并返回交换后链表的头节点。
要求：**不能只交换节点里的值**，必须实际交换节点；节点数可能是奇数，最后一个节点不动。

```
输入：1 → 2 → 3 → 4
输出：2 → 1 → 4 → 3

输入：1 → 2 → 3
输出：2 → 1 → 3
```

## 我的第一版思路
链表题最容易想到"遍历 + 指针操作"，但直接改 `head` 和 `head.next` 很容易乱，
尤其是头节点也要参与交换时，需要单独处理头节点——用**虚拟头节点（dummy）**可以避免。

## 最优思路：虚拟头节点 + 迭代

固定一个 `prev` 指向"当前这一对节点的前一个节点"，每一轮把 `prev` 后面的两个节点交换：

```java
public ListNode swapPairs(ListNode head) {
    ListNode dummy = new ListNode(0);   // 虚拟头节点，dummy.next 指向真正的头
    dummy.next = head;
    ListNode prev = dummy;

    while (prev.next != null && prev.next.next != null) {
        ListNode first = prev.next;          // 这一对的第一个
        ListNode second = first.next;        // 这一对的第二个

        // 交换：prev → second → first → 后面
        first.next = second.next;
        second.next = first;
        prev.next = second;

        prev = first;                        // 下一轮：prev 指向这一对的尾部
    }
    return dummy.next;
}
```

过程拆解（1→2→3→4）：

| 轮次 | prev | first | second | 交换后这一段 |
|---|---|---|---|---|
| 第 1 轮 | dummy | 1 | 2 | dummy → 2 → 1 → 3 → 4，prev 移到 1 |
| 第 2 轮 | 1 | 3 | 4 | 1 → 4 → 3 → null，prev 移到 3 |
| 结束 | | | | 返回 dummy.next = 2 |

**另一种写法：递归**

```java
public ListNode swapPairs(ListNode head) {
    if (head == null || head.next == null) return head;  // 0 个或 1 个节点，不用换
    ListNode second = head.next;
    head.next = swapPairs(second.next);   // 先处理后面的一对
    second.next = head;                   // 把当前这一对换过来
    return second;                        // 新的头是第二个节点
}
```

- 迭代：时间 O(n)，空间 O(1)
- 递归：时间 O(n)，空间 O(n)（递归调用栈）

## 我的复盘（为什么没想到 / 卡在哪）

- 链表指针题的关键是**画图**：先把指针关系画出来，再动手写
- 用 dummy 节点后，头节点和中间节点一视同仁，不用 if 判断"是不是头"

## 易错点
1. **循环条件**要写 `prev.next != null && prev.next.next != null`：处理奇数个节点时最后一个要保留
2. **顺序不能乱**：先 `first.next = second.next`，再 `second.next = first`，最后 `prev.next = second`——先改哪个指针要想清楚，避免断链丢失后面的节点
3. `prev` 最后要移到 `first`（交换后这一对的末尾），不是移到 `second`
4. 题目要求交换节点本身，不能只 `int tmp = a.val; ...`
5. 递归写法别忘了 `head.next = swapPairs(second.next)` 要接上递归返回的新头

## 同类题（后续刷）
- LeetCode 206 反转链表
- LeetCode 92 反转链表 II
- LeetCode 25 K 个一组翻转链表（本题的升级版）
