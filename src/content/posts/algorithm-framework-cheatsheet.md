---
title: 算法刷题框架速查手册（Java 版）
published: 2026-12-14
pinned: false
description: 基于 labuladong「第零章·核心刷题框架汇总」整理的算法速查手册：看到题目特征马上知道用什么算法，忘了模板马上能抄。涵盖双指针、链表、滑动窗口、二分搜索、二叉树、递归、动态规划、回溯、BFS、贪心、分治、复杂度分析与数学技巧，代码统一为 Java。
image: ""
tags: [算法, 数据结构, Java, LeetCode, 刷题模板]
category: 算法
slug: algorithm-framework-cheatsheet
sourceLink: "https://labuladong.online/zh/algo/home/"
---

> [!NOTE] 关于本文
> 本文是对 [labuladong 的算法笔记](https://labuladong.online/zh/algo/home/)「第零章、核心刷题框架汇总」的提炼与整理，代码统一改写/校对为 **Java**。
> 定位是一本**速查手册**：做题卡壳时，先看 [第一节「题型 → 算法」速查表](#一看到题目先查这里题型--算法速查表)，再跳到对应章节抄模板。

## 一、看到题目先查这里：题型 → 算法速查表

| 题目特征 / 关键词 | 首选算法 | 跳转 |
| --- | --- | --- |
| 链表：合并、分解、倒数第 k 个、中点、判环、相交 | 链表双指针 + 虚拟头结点 | [链表双指针](#三链表双指针) |
| **有序**数组 / 原地修改 / 去重 / 移除元素 / 两数之和 / 反转 / 回文 | 数组双指针（快慢 / 左右） | [数组双指针](#四数组双指针) |
| **子串 / 子数组**，求最长、最短、满足条件的连续区间 | 滑动窗口 | [滑动窗口](#五滑动窗口) |
| **有序**数组查找、找左右边界、"最小的最大值 / 最大的最小值"、答案具有单调性 | 二分搜索 | [二分搜索](#六二分搜索) |
| 频繁求**区间和** | 前缀和 | [前缀和](#前缀和) |
| 频繁对**区间整体加减** | 差分数组 | [差分数组](#差分数组) |
| 二叉树相关、"子树"信息、路径、深度、直径 | 二叉树：遍历 / 分解问题 | [二叉树](#七二叉树) |
| 求**最值**（最大、最小、最长、最少次数），且有重叠子问题 | 动态规划 | [动态规划](#九动态规划) |
| 求**所有方案**：排列、组合、子集、N 皇后、数独、切割 | 回溯（DFS） | [回溯](#十回溯算法) |
| 网格 / 岛屿 / 连通块 / 洪水填充 | DFS | [DFS 模板](#网格-dfs-模板岛屿问题) |
| **最少步数 / 最短路径**（无权图）、迷宫、转盘锁、单词接龙 | BFS | [BFS](#十一bfs-算法) |
| 每步都选"当前最优"即可得全局最优（区间调度、跳跃游戏） | 贪心 | [贪心](#十二贪心算法) |
| 合并 K 个有序结构、归并排序、可二分拆分且合并代价低 | 分治 | [分治](#十三分治算法) |
| 取模、大数幂、最大公约数 | 数学技巧 | [数学技巧](#十五必知必会数学技巧) |

### 根据数据规模反推复杂度

> [!TIP]
> 判题平台一般 1 秒约能跑 10^7 ~ 10^8 次基本运算。看一眼数据范围，就能大概知道该用什么复杂度的算法。

| 数据规模 n | 可接受复杂度 | 常见算法 |
| --- | --- | --- |
| n ≤ 10 | O(n!) | 全排列回溯 |
| n ≤ 20 | O(2^n) | 子集回溯、状态压缩 |
| n ≤ 500 | O(n^3) | 区间 DP、Floyd |
| n ≤ 5000 | O(n^2) | 二维 DP、双重循环 |
| n ≤ 10^6 | O(n log n) | 排序、堆、二分 |
| n ≤ 10^8 | O(n) | 双指针、滑动窗口、前缀和、哈希表 |
| n 更大 | O(log n) / O(1) | 二分、数学公式 |

### 解题决策流程图

```mermaid
flowchart TD
    A["拿到题目"] --> B{"能否抽象成树或递归结构?"}
    B -->|否| C{"数组/链表/字符串?"}
    C -->|"有序或原地修改"| D["双指针"]
    C -->|"连续子数组/子串"| E["滑动窗口"]
    C -->|"有序 + 查找/单调性"| F["二分搜索"]
    C -->|"区间和/区间修改"| G["前缀和 / 差分"]
    B -->|是| H{"要求什么?"}
    H -->|"所有方案"| I["回溯 / DFS (遍历思维)"]
    H -->|"最值且有重叠子问题"| J["动态规划 (分解问题)"]
    H -->|"最短路径/最少步数"| K["BFS"]
    H -->|"能证明局部最优即全局最优"| L["贪心"]
    H -->|"拆分后合并更快"| M["分治"]
```

---

## 二、框架思维：一切的总纲

### 2.1 两句话总结数据结构与算法

> [!IMPORTANT] 核心总纲
> - **种种数据结构，皆为数组（顺序存储）和链表（链式存储）的变换。** 数据结构的关键点在于遍历和访问，即增删查改。
> - **种种算法，皆为穷举。** 穷举的关键点在于**无遗漏**和**无冗余**。熟练掌握算法框架，可以做到无遗漏；充分利用信息，可以做到无冗余。

| 存储方式 | 优点 | 缺点 | 衍生结构 |
| --- | --- | --- | --- |
| 数组（顺序存储） | 随机访问 O(1)、省空间 | 扩容 O(N)，中间插入删除 O(N) | 堆（完全二叉树）、邻接矩阵、线性探查哈希表、数组实现的栈/队列 |
| 链表（链式存储） | 插入删除 O(1)（已知前驱时），无扩容问题 | 不能随机访问，指针占额外空间 | 普通二叉树、BST、红黑树、邻接表、拉链法哈希表 |

### 2.2 所有数据结构的遍历框架

遍历方式只有两种：**线性（for/while 迭代）** 和 **非线性（递归）**。

```java title="遍历框架大全"
// 数组遍历：线性迭代
void traverse(int[] arr) {
    for (int i = 0; i < arr.length; i++) {
        // 迭代访问 arr[i]
    }
}

// 链表遍历：兼具迭代和递归
class ListNode {
    int val;
    ListNode next;
}
void traverseIter(ListNode head) {
    for (ListNode p = head; p != null; p = p.next) {
        // 迭代访问 p.val
    }
}
void traverseRecur(ListNode head) {
    if (head == null) return;
    // 前序位置
    traverseRecur(head.next);
    // 后序位置（在这里打印即可倒序输出链表）
}

// 二叉树遍历：典型的非线性递归
class TreeNode {
    int val;
    TreeNode left, right;
}
void traverse(TreeNode root) {
    if (root == null) return;
    // 前序位置
    traverse(root.left);
    // 中序位置
    traverse(root.right);
    // 后序位置
}

// N 叉树遍历：二叉树的扩展
class Node {
    int val;
    Node[] children;
}
void traverse(Node root) {
    if (root == null) return;
    for (Node child : root.children) {
        traverse(child);
    }
}
// 图的遍历 = N 叉树遍历 + visited 数组防止成环死循环
```

### 2.3 穷举的两个难点

| 难点 | 原因 | 代表算法 |
| --- | --- | --- |
| **如何穷举**（无遗漏） | 对算法框架掌握不到位，写不出正确的穷举代码 | 递归类：回溯、动态规划（难点在写出状态转移方程） |
| **如何聪明地穷举**（无冗余） | 没有充分利用信息，导致重复计算 | 非递归技巧：双指针、滑动窗口、二分、前缀和、并查集、贪心 |

> [!TIP] 遇到新题的两个思考维度
> 1. **如何穷举？** 即无遗漏地穷举所有可能解。只要能穷举，就一定能找到答案。
> 2. **如何聪明地穷举？** 即避免冗余计算，用尽可能少的资源求出答案。

---

## 三、链表双指针

> [!TIP] 何时用虚拟头结点 dummy
> **当你需要创造一条新链表的时候**（合并、分解、删除可能涉及头结点），用 `dummy` 可以避免处理空指针等边界情况，最后返回 `dummy.next`。

| 技巧 | 题目 | 核心思路 |
| --- | --- | --- |
| 合并两个有序链表 | 21 | 拉拉链：p1、p2 比较，小的接到 p 后面 |
| 链表分解 | 86 | 两个 dummy 分别收集，再拼接；**记得断开原节点 next** |
| 合并 K 个有序链表 | 23 | 最小堆每次取 K 个头里最小的，O(N log K) |
| 倒数第 k 个节点 | 19 | p1 先走 k 步，然后 p1、p2 同时走，p1 到头时 p2 即为答案 |
| 链表中点 | 876 | 快慢指针，slow 走一步 fast 走两步 |
| 判断是否有环 | 141 | 快慢指针相遇即有环 |
| 环的起点 | 142 | 相遇后一个指针回到 head，同速前进，再相遇处即环起点 |
| 两链表相交 | 160 | p1 走完 A 接着走 B，p2 走完 B 接着走 A，相遇即交点 |

### 3.1 合并两个有序链表（LC 21）

```java title="21. 合并两个有序链表"
class Solution {
    public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
        // 虚拟头结点
        ListNode dummy = new ListNode(-1), p = dummy;
        ListNode p1 = l1, p2 = l2;
        while (p1 != null && p2 != null) {
            // 将值较小的节点接到 p 指针
            if (p1.val > p2.val) {
                p.next = p2;
                p2 = p2.next;
            } else {
                p.next = p1;
                p1 = p1.next;
            }
            p = p.next;
        }
        if (p1 != null) p.next = p1;
        if (p2 != null) p.next = p2;
        return dummy.next;
    }
}
```

### 3.2 单链表的分解（LC 86）

```java title="86. 分隔链表" {17-20}
class Solution {
    public ListNode partition(ListNode head, int x) {
        // 存放小于 x 的链表
        ListNode dummy1 = new ListNode(-1);
        // 存放大于等于 x 的链表
        ListNode dummy2 = new ListNode(-1);
        ListNode p1 = dummy1, p2 = dummy2;
        ListNode p = head;
        while (p != null) {
            if (p.val >= x) {
                p2.next = p;
                p2 = p2.next;
            } else {
                p1.next = p;
                p1 = p1.next;
            }
            // 断开原链表中每个节点的 next 指针，否则结果可能成环
            ListNode temp = p.next;
            p.next = null;
            p = temp;
        }
        // 连接两个链表
        p1.next = dummy2.next;
        return dummy1.next;
    }
}
```

> [!WARNING]
> 如果是把原链表的节点**直接接到新链表上**（而不是 new 新节点），养成习惯：把节点从原链表上断开（`next = null`），否则容易产生环。

### 3.3 合并 K 个有序链表（LC 23）

```java title="23. 合并 K 个升序链表（优先级队列）"
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        if (lists.length == 0) return null;
        ListNode dummy = new ListNode(-1);
        ListNode p = dummy;
        // 最小堆
        PriorityQueue<ListNode> pq = new PriorityQueue<>(
            lists.length, (a, b) -> Integer.compare(a.val, b.val));
        // 将 k 个链表的头结点加入最小堆
        for (ListNode head : lists) {
            if (head != null) pq.add(head);
        }
        while (!pq.isEmpty()) {
            // 获取最小节点，接到结果链表中
            ListNode node = pq.poll();
            p.next = node;
            if (node.next != null) pq.add(node.next);
            p = p.next;
        }
        return dummy.next;
    }
}
```

时间复杂度 O(N log k)，k 是链表条数，N 是节点总数。这题还有[分治解法](#十三分治算法)。

### 3.4 倒数第 k 个节点（LC 19）

```java title="19. 删除链表的倒数第 N 个结点"
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        // 虚拟头结点：防止删除的是第一个节点时找不到前驱
        ListNode dummy = new ListNode(-1);
        dummy.next = head;
        // 删除倒数第 n 个，要先找倒数第 n + 1 个节点
        ListNode x = findFromEnd(dummy, n + 1);
        x.next = x.next.next;
        return dummy.next;
    }

    // 返回链表的倒数第 k 个节点
    private ListNode findFromEnd(ListNode head, int k) {
        ListNode p1 = head;
        // p1 先走 k 步
        for (int i = 0; i < k; i++) p1 = p1.next;
        ListNode p2 = head;
        // p1 和 p2 同时走 n - k 步
        while (p1 != null) {
            p2 = p2.next;
            p1 = p1.next;
        }
        // p2 现在指向第 n - k + 1 个节点，即倒数第 k 个节点
        return p2;
    }
}
```

### 3.5 链表中点 / 判环 / 环起点（LC 876 / 141 / 142）

::: code-group labels=[876 中点, 141 判环, 142 环起点]

```java
public ListNode middleNode(ListNode head) {
    ListNode slow = head, fast = head;
    // 快指针走到末尾时停止
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    // 偶数长度时返回靠后的那个中点
    return slow;
}
```

```java
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        // 快慢指针相遇，说明含有环
        if (slow == fast) return true;
    }
    return false;
}
```

```java
public ListNode detectCycle(ListNode head) {
    ListNode fast = head, slow = head;
    while (fast != null && fast.next != null) {
        fast = fast.next.next;
        slow = slow.next;
        if (fast == slow) break;
    }
    // fast 遇到空指针说明没有环
    if (fast == null || fast.next == null) return null;
    // 重新指向头结点
    slow = head;
    // 快慢指针同步前进，相交点就是环起点
    while (slow != fast) {
        fast = fast.next;
        slow = slow.next;
    }
    return slow;
}
```

:::

> [!NOTE] 环起点原理
> 相遇时 slow 走了 k 步，fast 走了 2k 步，多走的 k 步是在环里转圈，所以 k 是环长的整数倍。设相遇点距环起点 m，则 head 到环起点距离为 k - m，而从相遇点再走 k - m 步也恰好到环起点。所以让一个指针回到 head，同速走，再相遇处就是环起点。

### 3.6 两个链表相交（LC 160）

```java title="160. 相交链表"
class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        ListNode p1 = headA, p2 = headB;
        while (p1 != p2) {
            // p1 走完 A 链表后转到 B 链表
            p1 = (p1 == null) ? headB : p1.next;
            // p2 走完 B 链表后转到 A 链表
            p2 = (p2 == null) ? headA : p2.next;
        }
        // 不相交时两者同时为 null，也能正确返回
        return p1;
    }
}
```

---

## 四、数组双指针

双指针分两类：

- **快慢指针**：两个指针同向而行，一快一慢。典型：原地修改数组、滑动窗口。
- **左右指针**：两个指针相向而行（或从中心相背而行）。典型：二分搜索、两数之和、反转数组、回文串。

> [!TIP]
> **只要数组有序，就应该想到双指针技巧。**

### 4.1 快慢指针：原地修改

核心：`fast` 在前面探路，`slow` 在后面维护"结果区"。

::: code-group labels=[26 有序数组去重, 83 有序链表去重, 27 移除元素, 283 移动零]

```java
public int removeDuplicates(int[] nums) {
    if (nums.length == 0) return 0;
    int slow = 0, fast = 0;
    while (fast < nums.length) {
        if (nums[fast] != nums[slow]) {
            slow++;
            // 维护 nums[0..slow] 无重复
            nums[slow] = nums[fast];
        }
        fast++;
    }
    // 长度为索引 + 1
    return slow + 1;
}
```

```java
public ListNode deleteDuplicates(ListNode head) {
    if (head == null) return null;
    ListNode slow = head, fast = head;
    while (fast != null) {
        if (fast.val != slow.val) {
            slow.next = fast;   // nums[slow] = nums[fast];
            slow = slow.next;   // slow++;
        }
        fast = fast.next;       // fast++
    }
    // 断开与后面重复元素的连接
    slow.next = null;
    return head;
}
```

```java
public int removeElement(int[] nums, int val) {
    int fast = 0, slow = 0;
    while (fast < nums.length) {
        if (nums[fast] != val) {
            // 先赋值再 slow++，保证 nums[0..slow-1] 不含 val
            nums[slow] = nums[fast];
            slow++;
        }
        fast++;
    }
    return slow;
}
```

```java
public void moveZeroes(int[] nums) {
    // 去除 nums 中的所有 0，返回去除 0 之后的数组长度
    int p = removeElement(nums, 0);
    // 将 p 之后的所有元素赋值为 0
    for (; p < nums.length; p++) {
        nums[p] = 0;
    }
}
// removeElement 同 LC 27
```

:::

> [!NOTE] 去重 vs 移除的细节差异
> - 去重：先 `slow++` 再赋值 → `nums[0..slow]` 是结果，返回 `slow + 1`。
> - 移除：先赋值再 `slow++` → `nums[0..slow-1]` 是结果，返回 `slow`。

### 4.2 左右指针

::: code-group labels=[167 两数之和 II, 344 反转字符串, 回文判断]

```java
public int[] twoSum(int[] numbers, int target) {
    // 一左一右两个指针相向而行
    int left = 0, right = numbers.length - 1;
    while (left < right) {
        int sum = numbers[left] + numbers[right];
        if (sum == target) {
            // 题目要求的索引是从 1 开始的
            return new int[]{left + 1, right + 1};
        } else if (sum < target) {
            left++;   // 让 sum 大一点
        } else {
            right--;  // 让 sum 小一点
        }
    }
    return new int[]{-1, -1};
}
```

```java
public void reverseString(char[] s) {
    int left = 0, right = s.length - 1;
    while (left < right) {
        char temp = s[left];
        s[left] = s[right];
        s[right] = temp;
        left++;
        right--;
    }
}
```

```java
boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        if (s.charAt(left) != s.charAt(right)) return false;
        left++;
        right--;
    }
    return true;
}
```

:::

### 4.3 中心扩散：最长回文子串（LC 5）

回文串长度可能是奇数也可能是偶数，核心是**从中心向两端扩散**的双指针。

```java title="5. 最长回文子串"
class Solution {
    public String longestPalindrome(String s) {
        String res = "";
        for (int i = 0; i < s.length(); i++) {
            // 以 s[i] 为中心的最长回文子串（奇数长度）
            String s1 = palindrome(s, i, i);
            // 以 s[i] 和 s[i+1] 为中心的最长回文子串（偶数长度）
            String s2 = palindrome(s, i, i + 1);
            res = res.length() >= s1.length() ? res : s1;
            res = res.length() >= s2.length() ? res : s2;
        }
        return res;
    }

    // 在 s 中寻找以 s[l] 和 s[r] 为中心的最长回文串
    String palindrome(String s, int l, int r) {
        while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) {
            l--;
            r++;
        }
        // 此时 s[l+1..r-1] 就是最长回文串
        return s.substring(l + 1, r);
    }
}
```

### 4.4 前缀和与差分数组

<a id="前缀和"></a>

#### 前缀和：频繁查询区间和

```java title="303. 区域和检索 - 数组不可变"
class NumArray {
    // preSum[i] 记录 nums[0..i-1] 的累加和
    private int[] preSum;

    public NumArray(int[] nums) {
        preSum = new int[nums.length + 1];
        for (int i = 1; i < preSum.length; i++) {
            preSum[i] = preSum[i - 1] + nums[i - 1];
        }
    }

    // 查询闭区间 [left, right] 的累加和，O(1)
    public int sumRange(int left, int right) {
        return preSum[right + 1] - preSum[left];
    }
}
```

<a id="差分数组"></a>

#### 差分数组：频繁对区间整体加减

```java title="差分数组工具类"
class Difference {
    // 差分数组：diff[i] = nums[i] - nums[i-1]
    private int[] diff;

    public Difference(int[] nums) {
        diff = new int[nums.length];
        diff[0] = nums[0];
        for (int i = 1; i < nums.length; i++) {
            diff[i] = nums[i] - nums[i - 1];
        }
    }

    // 给闭区间 [i, j] 增加 val（可以是负数），O(1)
    public void increment(int i, int j, int val) {
        diff[i] += val;
        if (j + 1 < diff.length) {
            diff[j + 1] -= val;
        }
    }

    // 根据差分数组还原结果数组
    public int[] result() {
        int[] res = new int[diff.length];
        res[0] = diff[0];
        for (int i = 1; i < diff.length; i++) {
            res[i] = res[i - 1] + diff[i];
        }
        return res;
    }
}
```

---

## 五、滑动窗口

**适用场景**：子串 / 子数组问题，寻找满足某条件的**最长 / 最短**连续区间。属于快慢双指针，O(N) 时间（left、right 都只增不减，每个元素进出窗口各一次）。

> [!IMPORTANT] 套框架前先回答三个问题
> 1. 什么时候应该移动 `right` 扩大窗口？窗口加入字符时，应该更新哪些数据？
> 2. 什么时候窗口应该暂停扩大，开始移动 `left` 缩小窗口？从窗口移出字符时，应该更新哪些数据？
> 3. 什么时候应该更新结果？（扩大时？收缩时？收缩完成后？）
>
> 能回答这三个问题，就能用滑动窗口。

### 5.1 滑动窗口框架

```java title="滑动窗口框架（左闭右开区间 [left, right)）"
void slidingWindow(String s) {
    // 用合适的数据结构记录窗口中的数据，根据场景变通
    // 记录元素出现次数用 Map；记录窗口和只用一个 int 即可
    Map<Character, Integer> window = new HashMap<>();

    int left = 0, right = 0;
    while (right < s.length()) {
        // c 是将移入窗口的字符
        char c = s.charAt(right);
        // 增大窗口
        right++;
        // 进行窗口内数据的一系列更新
        // ...

        // debug 输出位置（提交时删掉，IO 耗时可能导致超时）
        // System.out.printf("window: [%d, %d)\n", left, right);

        // 判断左侧窗口是否要收缩
        while (left < right && /* window needs shrink */ false) {
            // d 是将移出窗口的字符
            char d = s.charAt(left);
            // 缩小窗口
            left++;
            // 进行窗口内数据的一系列更新（与上面扩大时完全对称）
            // ...
        }
    }
}
```

> [!TIP] 为什么用左闭右开 `[left, right)`
> 初始化 `left = right = 0` 时窗口 `[0, 0)` 为空，`right` 右移一位后 `[0, 1)` 恰好包含一个元素，边界处理最省心。

### 5.2 最小覆盖子串（LC 76）—— 框架的标准用法

```java title="76. 最小覆盖子串"
class Solution {
    public String minWindow(String s, String t) {
        Map<Character, Integer> need = new HashMap<>();
        Map<Character, Integer> window = new HashMap<>();
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }

        int left = 0, right = 0;
        // 窗口中满足 need 条件的字符个数
        int valid = 0;
        // 记录最小覆盖子串的起始索引及长度
        int start = 0, len = Integer.MAX_VALUE;
        while (right < s.length()) {
            char c = s.charAt(right);
            right++;
            // 窗口内数据更新
            if (need.containsKey(c)) {
                window.put(c, window.getOrDefault(c, 0) + 1);
                if (window.get(c).equals(need.get(c))) valid++;
            }

            // 窗口已覆盖 t，开始收缩
            while (valid == need.size()) {
                // 收缩时更新最小覆盖子串
                if (right - left < len) {
                    start = left;
                    len = right - left;
                }
                char d = s.charAt(left);
                left++;
                // 窗口内数据更新（与上面对称）
                if (need.containsKey(d)) {
                    if (window.get(d).equals(need.get(d))) valid--;
                    window.put(d, window.get(d) - 1);
                }
            }
        }
        return len == Integer.MAX_VALUE ? "" : s.substring(start, start + len);
    }
}
```

> [!CAUTION] Java 包装类比较
> `Integer`、`String` 等要用 `equals` 判断相等，**不能用 `==`**！`window.get(d) == need.get(d)` 在数值超过 127 时会出错。

### 5.3 同一框架秒杀其他题

| 题目 | 何时收缩 | 何时更新结果 | 与 76 题的区别 |
| --- | --- | --- | --- |
| 567. 字符串的排列 | `right - left >= t.length()`（定长窗口） | 收缩时 `valid == need.size()` 直接返回 true | 收缩条件变为窗口长度 |
| 438. 找所有字母异位词 | `right - left >= t.length()` | 收缩时 `valid == need.size()` 则 `res.add(left)` | 同 567，只是收集所有起点 |
| 3. 无重复字符的最长子串 | `window.get(c) > 1`（出现重复） | **收缩完成后** `res = max(res, right - left)` | 不需要 need 和 valid |

::: code-group labels=[567 字符串的排列, 438 字母异位词, 3 无重复最长子串]

```java
// 判断 s 中是否存在 t 的排列
public boolean checkInclusion(String t, String s) {
    Map<Character, Integer> need = new HashMap<>();
    Map<Character, Integer> window = new HashMap<>();
    for (char c : t.toCharArray()) need.put(c, need.getOrDefault(c, 0) + 1);

    int left = 0, right = 0, valid = 0;
    while (right < s.length()) {
        char c = s.charAt(right);
        right++;
        if (need.containsKey(c)) {
            window.put(c, window.getOrDefault(c, 0) + 1);
            if (window.get(c).equals(need.get(c))) valid++;
        }
        // 定长窗口：窗口大小达到 t.length() 时收缩
        while (right - left >= t.length()) {
            if (valid == need.size()) return true;
            char d = s.charAt(left);
            left++;
            if (need.containsKey(d)) {
                if (window.get(d).equals(need.get(d))) valid--;
                window.put(d, window.get(d) - 1);
            }
        }
    }
    return false;
}
```

```java
public List<Integer> findAnagrams(String s, String t) {
    Map<Character, Integer> need = new HashMap<>();
    Map<Character, Integer> window = new HashMap<>();
    for (char c : t.toCharArray()) need.put(c, need.getOrDefault(c, 0) + 1);

    int left = 0, right = 0, valid = 0;
    List<Integer> res = new ArrayList<>();
    while (right < s.length()) {
        char c = s.charAt(right);
        right++;
        if (need.containsKey(c)) {
            window.put(c, window.getOrDefault(c, 0) + 1);
            if (window.get(c).equals(need.get(c))) valid++;
        }
        while (right - left >= t.length()) {
            // 窗口符合条件时，把起始索引加入 res
            if (valid == need.size()) res.add(left);
            char d = s.charAt(left);
            left++;
            if (need.containsKey(d)) {
                if (window.get(d).equals(need.get(d))) valid--;
                window.put(d, window.get(d) - 1);
            }
        }
    }
    return res;
}
```

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> window = new HashMap<>();
    int left = 0, right = 0, res = 0;
    while (right < s.length()) {
        char c = s.charAt(right);
        right++;
        window.put(c, window.getOrDefault(c, 0) + 1);
        // 窗口中出现重复字符，收缩
        while (window.get(c) > 1) {
            char d = s.charAt(left);
            left++;
            window.put(d, window.get(d) - 1);
        }
        // 收缩完成后窗口内一定无重复，在这里更新答案
        res = Math.max(res, right - left);
    }
    return res;
}
```

:::

---

## 六、二分搜索

> [!IMPORTANT] 二分搜索的精髓
> 通过已知信息尽可能多地收缩（折半）搜索空间。写对的关键是理解**搜索区间**：
> - 搜索区间为空时必须停止，否则死循环；
> - 搜索过程中不能漏掉元素。
>
> 技巧：**不要写 else，所有情况都用 else if 写清楚**；`mid = left + (right - left) / 2` 防溢出。

### 6.1 统一模板（两端都闭 `[left, right]`）

三种场景统一：`while (left <= right)`，边界更新统一 `mid ± 1`，**只有 `nums[mid] == target` 的处理和返回值不同**。

```java title="二分搜索统一模板" {10-11,26-27,44-45}
// 寻找一个数，不存在返回 -1
int binarySearch(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] < target) {
            left = mid + 1;
        } else if (nums[mid] > target) {
            right = mid - 1;
        } else if (nums[mid] == target) {
            return mid; // 直接返回
        }
    }
    return -1;
}

// 寻找左侧边界（第一个等于 target 的位置）
int leftBound(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] < target) {
            left = mid + 1;
        } else if (nums[mid] > target) {
            right = mid - 1;
        } else if (nums[mid] == target) {
            right = mid - 1; // 别返回，收缩右边界，锁定左侧边界
        }
    }
    // 不判断时，left 是「大于等于 target 的最小索引」（即插入位置）
    if (left < 0 || left >= nums.length) return -1;
    return nums[left] == target ? left : -1;
}

// 寻找右侧边界（最后一个等于 target 的位置）
int rightBound(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] < target) {
            left = mid + 1;
        } else if (nums[mid] > target) {
            right = mid - 1;
        } else if (nums[mid] == target) {
            left = mid + 1; // 别返回，收缩左边界，锁定右侧边界
        }
    }
    // 不判断时，right 是「小于等于 target 的最大索引」
    if (right < 0 || right >= nums.length) return -1;
    return nums[right] == target ? right : -1;
}
```

| 问题 | 答案 |
| --- | --- |
| 为什么 `while (left <= right)`？ | 闭区间 `[left, right]`，终止时 `left == right + 1`，区间为空；用 `<` 会漏掉 `[left, left]` 这一个元素 |
| 为什么 `left = mid + 1`、`right = mid - 1`？ | mid 已经搜索过，应从闭区间中去除 |
| target 不存在时 `leftBound` 返回什么？ | 去掉 -1 判断时，返回大于 target 的最小元素索引，例：`[2,3,5,7]` 找 4 返回 2 |
| target 不存在时 `rightBound` 返回什么？ | 去掉 -1 判断时，返回小于 target 的最大元素索引，例：`[2,3,5,7]` 找 4 返回 1 |

### 6.2 左闭右开写法 `[left, right)`（看懂别人代码用）

| 对比项 | 两端都闭 `[left, right]` | 左闭右开 `[left, right)` |
| --- | --- | --- |
| right 初始化 | `nums.length - 1` | `nums.length` |
| 循环条件 | `left <= right` | `left < right` |
| 右边界收缩 | `right = mid - 1` | `right = mid` |
| 左边界收缩 | `left = mid + 1` | `left = mid + 1` |

```java title="左闭右开：寻找左侧边界"
int leftBound(int[] nums, int target) {
    int left = 0, right = nums.length;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) {
            right = mid;       // 在 [left, mid) 中继续找
        } else if (nums[mid] < target) {
            left = mid + 1;
        } else if (nums[mid] > target) {
            right = mid;
        }
    }
    if (left >= nums.length) return -1;
    return nums[left] == target ? left : -1;
}
```

### 6.3 二分思维的实际运用：在单调函数上找边界

真实题目很少直接让你写二分查找，而是"求满足条件的最小速度 / 最小容量 / 最大值的最小值"。套路：

1. 确定自变量 `x`（题目要求的值）、单调函数 `f(x)`、目标值 `target`；
2. 确定 `x` 的取值范围作为 `left`、`right`；
3. 根据"求最小 x 还是最大 x"选择左边界或右边界二分。

```java title="875. 爱吃香蕉的珂珂（求最小速度 = 左边界二分）"
class Solution {
    public int minEatingSpeed(int[] piles, int h) {
        int left = 1, right = 1_000_000_000;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (f(piles, mid) <= h) {
                // 能吃完，速度还可以再小，收缩右边界
                right = mid - 1;
            } else {
                // 吃不完，需要加快速度
                left = mid + 1;
            }
        }
        return left;
    }

    // 速度为 x 时吃完所有香蕉需要的小时数，x 越大 f(x) 越小（单调递减）
    long f(int[] piles, int x) {
        long hours = 0;
        for (int p : piles) {
            hours += (p + x - 1) / x; // 向上取整
        }
        return hours;
    }
}
```

---

## 七、二叉树

> [!IMPORTANT] 二叉树解题总纲（所有递归算法的基础）
> 1. **遍历思维**：能否通过遍历一遍二叉树得到答案？可以 → 用一个无返回值的 `traverse` 函数 + 外部变量。
> 2. **分解问题思维**：能否定义一个递归函数，通过子树的答案推导出原问题的答案？可以 → 写清楚函数定义，充分利用返回值。
> 3. 无论哪种思维，都要想清楚：**单独抽出一个节点，它需要做什么？在什么时候（前 / 中 / 后序位置）做？** 其他节点交给递归。

### 7.1 前中后序是三个"时间点"

前中后序不只是三个顺序不同的 List，而是遍历过程中处理每个节点的三个**特殊时间点**：

| 位置 | 执行时机 | 能拿到的信息 |
| --- | --- | --- |
| 前序位置 | 刚进入节点时 | 只能拿到父节点通过**参数**传下来的数据 |
| 中序位置 | 左子树遍历完、右子树开始前 | 参数 + 左子树返回值（主要用于 **BST**，中序遍历 BST 等于遍历有序数组） |
| 后序位置 | 即将离开节点时 | 参数 + **左右子树的返回值**（能力最强） |

> [!TIP] 后序位置的特殊性
> **一旦题目和"子树"有关，大概率要给函数设置合理的定义和返回值，在后序位置写代码。**
> 如果你写出了"递归里套递归"的 O(N^2) 解法，通常可以用后序位置优化成 O(N)。

- 快速排序 = 二叉树的**前序遍历**（先切分 partition，再递归左右）
- 归并排序 = 二叉树的**后序遍历**（先递归排序左右，再 merge）

### 7.2 两种思维写同一道题：最大深度（LC 104）

::: code-group labels=[遍历思维, 分解问题思维]

```java
class Solution {
    // 记录遍历到的节点的深度
    int depth = 0;
    // 记录最大深度
    int res = 0;

    public int maxDepth(TreeNode root) {
        traverse(root);
        return res;
    }

    void traverse(TreeNode root) {
        if (root == null) return;
        // 前序位置：进入节点，深度加一
        depth++;
        // 到达叶子节点时更新最大深度
        if (root.left == null && root.right == null) {
            res = Math.max(res, depth);
        }
        traverse(root.left);
        traverse(root.right);
        // 后序位置：离开节点，深度减一
        depth--;
    }
}
```

```java
class Solution {
    // 定义：输入一个节点，返回以该节点为根的二叉树的最大深度
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;
        // 利用定义，计算左右子树的最大深度
        int leftMax = maxDepth(root.left);
        int rightMax = maxDepth(root.right);
        // 后序位置：整棵树的最大深度 = 左右子树最大深度的较大值 + 1
        return 1 + Math.max(leftMax, rightMax);
    }
}
```

:::

### 7.3 后序位置的威力：二叉树的直径（LC 543）

直径 = 某个节点左右子树最大深度之和。在 `maxDepth` 的后序位置顺便计算即可，O(N)。

```java title="543. 二叉树的直径" {13-15}
class Solution {
    int maxDiameter = 0;

    public int diameterOfBinaryTree(TreeNode root) {
        maxDepth(root);
        return maxDiameter;
    }

    int maxDepth(TreeNode root) {
        if (root == null) return 0;
        int leftMax = maxDepth(root.left);
        int rightMax = maxDepth(root.right);
        // 后序位置，顺便计算最大直径
        int myDiameter = leftMax + rightMax;
        maxDiameter = Math.max(maxDiameter, myDiameter);
        return 1 + Math.max(leftMax, rightMax);
    }
}
```

### 7.4 层序遍历（BFS 的原型）

```java title="二叉树层序遍历框架"
void levelTraverse(TreeNode root) {
    if (root == null) return;
    Queue<TreeNode> q = new LinkedList<>();
    q.offer(root);
    int depth = 0;
    // while 循环负责从上到下遍历每一层
    while (!q.isEmpty()) {
        int sz = q.size();
        // for 循环负责从左到右遍历每一层的每个节点
        for (int i = 0; i < sz; i++) {
            TreeNode cur = q.poll();
            // 访问 cur 节点...
            if (cur.left != null) q.offer(cur.left);
            if (cur.right != null) q.offer(cur.right);
        }
        depth++;
    }
}
```

### 7.5 用树的视角看动归 / 回溯 / DFS

> [!IMPORTANT] 一句话区分
> 动归 / DFS / 回溯都可以看做二叉树问题的扩展，只是关注点不同：
> - **动态规划**属于分解问题（分治）思路，关注整棵「**子树**」；
> - **回溯算法**属于遍历思路，关注节点间的「**树枝**」；
> - **DFS 算法**属于遍历思路，关注单个「**节点**」。

```java title="DFS 与回溯的代码区别：做选择 / 撤销选择在 for 循环外还是内"
// DFS：「做选择」「撤销选择」在 for 循环外面（关注节点）
void dfs(Node root) {
    if (root == null) return;
    // 做选择
    System.out.println("enter node " + root.val);
    for (Node child : root.children) {
        dfs(child);
    }
    // 撤销选择
    System.out.println("leave node " + root.val);
}

// 回溯：「做选择」「撤销选择」在 for 循环里面（关注树枝）
void backtrack(Node root) {
    if (root == null) return;
    for (Node child : root.children) {
        // 做选择
        System.out.println("branch " + root.val + " -> " + child.val);
        backtrack(child);
        // 撤销选择
        System.out.println("branch " + child.val + " -> " + root.val);
    }
}
```

---

## 八、递归：一个视角 + 两种思维

> [!IMPORTANT]
> - **一个视角**：理解递归最有效的方式是「**树**」的视角（不是栈、不是镜子）。递归函数就像在递归树上游走的指针。
> - **两种思维**：「**遍历**」和「**分解问题**」。两种都试一下，必然有一种能写出来。

| 对比 | 遍历思维 | 分解问题思维 |
| --- | --- | --- |
| 函数特征 | 无返回值 `void traverse(...)` / `void backtrack(...)` | 有返回值，函数名表达功能，如 `int dp(...)` |
| 状态 | 靠外部变量收集结果 | 利用子问题返回值推导原问题 |
| 关键 | 正确维护进入 / 离开节点时的状态 | **必须写清楚函数定义**，并相信这个定义 |
| 代表算法 | 回溯、DFS | 动态规划、分治 |
| 例子 | 全排列 | 斐波那契、二叉树最大深度 |

**写递归的步骤：**

1. 这个问题能否抽象成一棵树？能 → 用递归。
2. 思考「遍历」和「分解问题」哪种更合适。
3. 分解问题：写清函数定义，利用定义计算子问题，推导原问题；遍历：用无返回值函数遍历递归树，收集结果。

```java title="斐波那契：分解问题思维的最简例子"
// 定义：输入非负整数 n，返回斐波那契数列中的第 n 个数
int fib(int n) {
    if (n < 2) return n;
    // 利用定义，计算子问题
    int fibN1 = fib(n - 1);
    int fibN2 = fib(n - 2);
    // 通过子问题的解，计算原问题的解
    return fibN1 + fibN2;
}
```

---

## 九、动态规划

> [!IMPORTANT] 动态规划三要素 + 解题思维框架
> - 一般形式：**求最值**；核心：**穷举**。
> - 三要素：**重叠子问题**（用备忘录 / DP table 消除）、**最优子结构**（子问题相互独立，可由子问题最值推出原问题最值）、**状态转移方程**（最难）。
> - 思维框架：**明确「状态」→ 明确「选择」→ 定义 dp 数组 / 函数的含义 → 确定 base case**。

### 9.1 代码框架

```java title="动态规划框架（伪码）"
// 自顶向下：递归 + 备忘录
int dp(状态1, 状态2, ...) {
    if (base case) return ...;
    if (memo 中已有) return memo[...];
    int result = 初始值;
    for (选择 : 所有可能的选择) {
        // 做了选择之后状态改变
        result = 求最值(result, dp(新状态1, 新状态2, ...));
    }
    memo[...] = result;
    return result;
}

// 自底向上：DP table 迭代
dp[0][0][...] = base case;
for (状态1 : 状态1的所有取值) {
    for (状态2 : 状态2的所有取值) {
        for (...) {
            dp[状态1][状态2][...] = 求最值(选择1, 选择2, ...);
        }
    }
}
```

### 9.2 斐波那契：理解重叠子问题的四个版本

::: code-group labels=[暴力递归 O(2^n), 备忘录 O(n), DP table O(n), 空间压缩 O(1)]

```java
int fib(int n) {
    if (n == 0 || n == 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```

```java
int fib(int n) {
    // 备忘录全初始化为 -1，表示未计算
    int[] memo = new int[n + 1];
    Arrays.fill(memo, -1);
    return dp(memo, n);
}

int dp(int[] memo, int n) {
    if (n == 0 || n == 1) return n;
    // 已经计算过，直接返回
    if (memo[n] != -1) return memo[n];
    memo[n] = dp(memo, n - 1) + dp(memo, n - 2);
    return memo[n];
}
```

```java
int fib(int n) {
    if (n == 0 || n == 1) return n;
    int[] dp = new int[n + 1];
    // base case
    dp[0] = 0;
    dp[1] = 1;
    // 状态转移
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    return dp[n];
}
```

```java
int fib(int n) {
    if (n == 0 || n == 1) return n;
    // 分别代表 dp[i - 1] 和 dp[i - 2]
    int dpI1 = 1, dpI2 = 0;
    for (int i = 2; i <= n; i++) {
        int dpI = dpI1 + dpI2;
        // 滚动更新
        dpI2 = dpI1;
        dpI1 = dpI;
    }
    return dpI1;
}
```

:::

### 9.3 凑零钱（LC 322）：如何列出状态转移方程

1. **状态**：原问题和子问题中会变化的变量 → 目标金额 `amount`；
2. **选择**：导致状态变化的行为 → 选择哪枚硬币；
3. **dp 定义**：`dp(n)` = 凑出金额 n 所需的最少硬币数；
4. **base case**：`n == 0` 返回 0，`n < 0` 返回 -1。

状态转移方程：

$$
dp(n) = \begin{cases} 0, & n = 0 \\ -1, & n < 0 \\ \min\{dp(n - coin) + 1 \mid coin \in coins\}, & n > 0 \end{cases}
$$

::: code-group labels=[暴力递归, 备忘录（自顶向下）, DP table（自底向上）]

```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        return dp(coins, amount);
    }

    // 定义：要凑出目标金额 amount，至少要 dp(coins, amount) 个硬币
    int dp(int[] coins, int amount) {
        if (amount == 0) return 0;
        if (amount < 0) return -1;
        int res = Integer.MAX_VALUE;
        for (int coin : coins) {
            int subProblem = dp(coins, amount - coin);
            // 子问题无解则跳过
            if (subProblem == -1) continue;
            // 在子问题中选择最优解，然后加一
            res = Math.min(res, subProblem + 1);
        }
        return res == Integer.MAX_VALUE ? -1 : res;
    }
}
```

```java
class Solution {
    int[] memo;

    public int coinChange(int[] coins, int amount) {
        memo = new int[amount + 1];
        // 初始化为一个不会被取到的特殊值，代表还未被计算
        Arrays.fill(memo, -666);
        return dp(coins, amount);
    }

    int dp(int[] coins, int amount) {
        if (amount == 0) return 0;
        if (amount < 0) return -1;
        // 查备忘录，防止重复计算
        if (memo[amount] != -666) return memo[amount];

        int res = Integer.MAX_VALUE;
        for (int coin : coins) {
            int subProblem = dp(coins, amount - coin);
            if (subProblem == -1) continue;
            res = Math.min(res, subProblem + 1);
        }
        // 把计算结果存入备忘录
        memo[amount] = (res == Integer.MAX_VALUE) ? -1 : res;
        return memo[amount];
    }
}
```

```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        // 定义：当目标金额为 i 时，至少需要 dp[i] 枚硬币凑出
        int[] dp = new int[amount + 1];
        // 初始化为 amount + 1 相当于正无穷（不用 MAX_VALUE 防止 +1 溢出）
        Arrays.fill(dp, amount + 1);
        // base case
        dp[0] = 0;
        // 外层遍历所有状态
        for (int i = 0; i < dp.length; i++) {
            // 内层求所有选择的最小值
            for (int coin : coins) {
                if (i - coin < 0) continue;
                dp[i] = Math.min(dp[i], 1 + dp[i - coin]);
            }
        }
        return (dp[amount] == amount + 1) ? -1 : dp[amount];
    }
}
```

:::

### 9.4 动态规划要点速记

> [!TIP]
> - **递归算法时间复杂度 = 子问题个数 × 解决一个子问题的时间**。
> - 难点永远是写出**暴力解（状态转移方程）**；加备忘录、改 DP table、空间压缩都是固定套路。
> - 自顶向下（备忘录）与自底向上（DP table）本质相同，DP table 就是填满后的 memo。
> - 若 `dp[i]` 只依赖前面几个状态，可用几个变量滚动更新做**空间压缩**（二维 → 一维同理）。
> - 子问题结果为什么要 `+1`？回去看 **dp 函数的定义**，定义决定一切。
> - 70.爬楼梯 本质就是斐波那契。

---

## 十、回溯算法

> [!IMPORTANT] 回溯 = 遍历一棵决策树
> 站在决策树的每个节点上，只需思考三个问题：
> 1. **路径**：已经做出的选择；
> 2. **选择列表**：当前可以做的选择；
> 3. **结束条件**：到达决策树底层，无法再做选择的条件。
>
> 回溯是纯暴力穷举，没有重叠子问题可优化，复杂度一般很高（如全排列 O(N!)），只能靠**剪枝**减少无效分支。

### 10.1 回溯框架

```java title="回溯算法框架"
List<List<Integer>> res = new LinkedList<>();

void backtrack(路径, 选择列表) {
    if (满足结束条件) {
        res.add(new LinkedList<>(路径)); // 注意要拷贝一份！
        return;
    }
    for (选择 : 选择列表) {
        // 做选择（前序位置）
        将该选择从选择列表移除;
        路径.add(选择);
        // 进入下一层决策树
        backtrack(路径, 选择列表);
        // 撤销选择（后序位置）
        路径.remove(选择);
        将该选择再加入选择列表;
    }
}
```

### 10.2 全排列（LC 46）

```java title="46. 全排列"
class Solution {
    List<List<Integer>> res = new LinkedList<>();

    public List<List<Integer>> permute(int[] nums) {
        // 记录「路径」
        LinkedList<Integer> track = new LinkedList<>();
        // 「路径」中的元素会被标记为 true，避免重复使用
        boolean[] used = new boolean[nums.length];
        backtrack(nums, track, used);
        return res;
    }

    // 路径：记录在 track 中
    // 选择列表：nums 中 used[i] 为 false 的元素
    // 结束条件：nums 中的元素全都在 track 中出现
    void backtrack(int[] nums, LinkedList<Integer> track, boolean[] used) {
        if (track.size() == nums.length) {
            res.add(new LinkedList<>(track));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            // 排除不合法的选择
            if (used[i]) continue;
            // 做选择
            track.add(nums[i]);
            used[i] = true;
            // 进入下一层决策树
            backtrack(nums, track, used);
            // 取消选择
            track.removeLast();
            used[i] = false;
        }
    }
}
```

### 10.3 排列 / 组合 / 子集：9 种变体一网打尽

题目无非是从 `nums` 中按规则取若干元素，有三种基本形式，排列 / 组合 / 子集各三种，共 9 种：

- **形式一：元素无重不可复选**（最基本）
- **形式二：元素可重不可复选** → 先排序，再剪枝去重
- **形式三：元素无重可复选** → 递归时 `start` 传 `i` 而不是 `i + 1`

> [!TIP] 只需记住两棵树
> - **子集 / 组合树**：用 `start` 参数控制只往后选，避免产生重复子集。**组合问题和子集问题是等价的**（大小为 k 的组合 = 第 k 层的子集）。
> - **排列树**：用 `used` 数组排除已选元素，每层都从 0 开始选。

| 变体 | 关键代码改动 | 典型题 |
| --- | --- | --- |
| 子集 / 组合（无重不可复选） | `for (int i = start; ...)`，递归 `backtrack(nums, i + 1)` | 78 子集、77 组合、216 组合总和 III |
| 排列（无重不可复选） | `used[i]` 跳过已选 | 46 全排列 |
| 子集 / 组合（可重不可复选） | 先 `Arrays.sort`，`if (i > start && nums[i] == nums[i - 1]) continue;` | 90 子集 II、40 组合总和 II |
| 排列（可重不可复选） | 先排序，`if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;` | 47 全排列 II |
| 子集 / 组合（无重可复选） | 递归 `backtrack(nums, i)`（不是 i + 1），并加上和 / 长度的结束条件 | 39 组合总和 |
| 排列（无重可复选） | 去掉 `used` 数组 | — |

::: code-group labels=[78 子集, 77 组合, 90 子集 II, 40 组合总和 II, 47 全排列 II, 39 组合总和]

```java
class Solution {
    List<List<Integer>> res = new LinkedList<>();
    LinkedList<Integer> track = new LinkedList<>();

    public List<List<Integer>> subsets(int[] nums) {
        backtrack(nums, 0);
        return res;
    }

    void backtrack(int[] nums, int start) {
        // 前序位置，每个节点的值都是一个子集
        res.add(new LinkedList<>(track));
        for (int i = start; i < nums.length; i++) {
            track.addLast(nums[i]);
            // 通过 start 参数控制树枝的遍历，避免产生重复的子集
            backtrack(nums, i + 1);
            track.removeLast();
        }
    }
}
```

```java
class Solution {
    List<List<Integer>> res = new LinkedList<>();
    LinkedList<Integer> track = new LinkedList<>();

    public List<List<Integer>> combine(int n, int k) {
        backtrack(1, n, k);
        return res;
    }

    void backtrack(int start, int n, int k) {
        // 到达第 k 层，收集结果
        if (track.size() == k) {
            res.add(new LinkedList<>(track));
            return;
        }
        for (int i = start; i <= n; i++) {
            track.addLast(i);
            backtrack(i + 1, n, k);
            track.removeLast();
        }
    }
}
```

```java
class Solution {
    List<List<Integer>> res = new LinkedList<>();
    LinkedList<Integer> track = new LinkedList<>();

    public List<List<Integer>> subsetsWithDup(int[] nums) {
        // 先排序，让相同的元素靠在一起
        Arrays.sort(nums);
        backtrack(nums, 0);
        return res;
    }

    void backtrack(int[] nums, int start) {
        res.add(new LinkedList<>(track));
        for (int i = start; i < nums.length; i++) {
            // 剪枝：值相同的相邻树枝，只遍历第一条
            if (i > start && nums[i] == nums[i - 1]) continue;
            track.addLast(nums[i]);
            backtrack(nums, i + 1);
            track.removeLast();
        }
    }
}
```

```java
class Solution {
    List<List<Integer>> res = new LinkedList<>();
    LinkedList<Integer> track = new LinkedList<>();
    int trackSum = 0;

    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        Arrays.sort(candidates);
        backtrack(candidates, 0, target);
        return res;
    }

    void backtrack(int[] nums, int start, int target) {
        if (trackSum == target) {
            res.add(new LinkedList<>(track));
            return;
        }
        // 超过目标和，直接结束
        if (trackSum > target) return;
        for (int i = start; i < nums.length; i++) {
            // 剪枝：值相同的树枝，只遍历第一条
            if (i > start && nums[i] == nums[i - 1]) continue;
            track.add(nums[i]);
            trackSum += nums[i];
            backtrack(nums, i + 1, target);
            track.removeLast();
            trackSum -= nums[i];
        }
    }
}
```

```java
class Solution {
    List<List<Integer>> res = new LinkedList<>();
    LinkedList<Integer> track = new LinkedList<>();
    boolean[] used;

    public List<List<Integer>> permuteUnique(int[] nums) {
        // 先排序，让相同的元素靠在一起
        Arrays.sort(nums);
        used = new boolean[nums.length];
        backtrack(nums);
        return res;
    }

    void backtrack(int[] nums) {
        if (track.size() == nums.length) {
            res.add(new LinkedList<>(track));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            // 剪枝：固定相同元素在排列中的相对位置
            // 前一个相同元素没被用过，说明当前分支和前面重复了
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;
            track.add(nums[i]);
            used[i] = true;
            backtrack(nums);
            track.removeLast();
            used[i] = false;
        }
    }
}
```

```java
class Solution {
    List<List<Integer>> res = new LinkedList<>();
    LinkedList<Integer> track = new LinkedList<>();
    int trackSum = 0;

    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        backtrack(candidates, 0, target);
        return res;
    }

    void backtrack(int[] nums, int start, int target) {
        if (trackSum == target) {
            res.add(new LinkedList<>(track));
            return;
        }
        // 必须有这个结束条件，否则可复选会无限递归
        if (trackSum > target) return;
        for (int i = start; i < nums.length; i++) {
            track.add(nums[i]);
            trackSum += nums[i];
            // 关键：传 i 而不是 i + 1，表示当前元素可以被重复使用
            backtrack(nums, i, target);
            track.removeLast();
            trackSum -= nums[i];
        }
    }
}
```

:::

### 10.4 回溯 / DFS 常见疑问

| 疑问 | 解答 |
| --- | --- |
| 回溯和 DFS 有何区别？ | 本质都是遍历穷举树。回溯关注**树枝**，做选择 / 撤销选择写在 for **里面**；DFS 关注**节点**，写在 for **外面** |
| 为什么有时在 for 循环外做选择？ | 那就是 DFS 写法，需要处理"节点"本身（如进入格子就标记）。注意根节点的处理差异 |
| backtrack / dfs 能有返回值吗？ | 可以。比如只需要找**一个**可行解（数独）时，返回 boolean，找到就层层返回，提前结束 |
| base case 和剪枝写在哪？ | 写在函数开头最清晰（先进入再判断）；写在递归调用前可以少一次函数调用，两种都对，保持一致即可 |

### 网格 DFS 模板（岛屿问题）

```java title="200. 岛屿数量（二维网格 DFS）"
class Solution {
    public int numIslands(char[][] grid) {
        int res = 0;
        int m = grid.length, n = grid[0].length;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == '1') {
                    // 发现一个岛屿，岛屿数量加一
                    res++;
                    // 用 DFS 把整个岛屿淹掉
                    dfs(grid, i, j);
                }
            }
        }
        return res;
    }

    // 从 (i, j) 开始，将与之相邻的陆地都变成海水
    void dfs(char[][] grid, int i, int j) {
        int m = grid.length, n = grid[0].length;
        // 超出索引边界
        if (i < 0 || j < 0 || i >= m || j >= n) return;
        // 已经是海水了
        if (grid[i][j] == '0') return;
        // 将 (i, j) 变成海水（相当于 visited 标记）
        grid[i][j] = '0';
        // 淹没上下左右的陆地
        dfs(grid, i + 1, j);
        dfs(grid, i, j + 1);
        dfs(grid, i - 1, j);
        dfs(grid, i, j - 1);
    }
}
```

---

## 十一、BFS 算法

> [!IMPORTANT] 适用场景
> **求最短路径 / 最少步数**（无权图）。BFS 本质是二叉树的层序遍历：第一次到达终点时走过的步数就是最少步数，不需要遍历全部节点；而 DFS 必须遍历完整棵树才能确定最短。
>
> 难点不在框架，而在**把场景题抽象成图**：节点是什么？邻居是什么？起点终点是什么？

### 11.1 BFS 框架

```java title="BFS 框架（记录步数）"
// 从 start 开始 BFS，返回走到 target 的最少步数
int bfs(Node start, Node target) {
    Queue<Node> q = new LinkedList<>();
    Set<Node> visited = new HashSet<>();   // 防止走回头路
    q.offer(start);
    visited.add(start);
    int step = 0;
    while (!q.isEmpty()) {
        int sz = q.size();
        // 将当前队列中的所有节点向四周扩散
        for (int i = 0; i < sz; i++) {
            Node cur = q.poll();
            // 判断是否到达终点
            if (cur.equals(target)) return step;
            // 将邻居节点加入队列
            for (Node next : neighborsOf(cur)) {
                if (!visited.contains(next)) {
                    q.offer(next);
                    visited.add(next);
                }
            }
        }
        // 在这里增加步数
        step++;
    }
    // 没找到目标
    return -1;
}
```

> [!TIP] 抽象技巧
> - 状态是二维数组等可变结构时，**序列化成字符串**存入 `HashSet`（如 773 滑动谜题把 2×3 棋盘转成 `"123450"`）。
> - 二维坐标 (i, j) 映射到一维索引：`idx = i * n + j`；一维中的左右邻居 `idx ± 1`，上下邻居 `idx ± n`。
> - 不能出现的状态（如 deadends）可直接放进 `visited` 初始集合。

### 11.2 例题：打开转盘锁（LC 752）

```java title="752. 打开转盘锁" collapse={44-58}
class Solution {
    public int openLock(String[] deadends, String target) {
        // 记录需要跳过的死亡密码
        Set<String> deads = new HashSet<>();
        for (String s : deadends) deads.add(s);
        if (deads.contains("0000")) return -1;

        // 记录已经穷举过的密码，防止走回头路
        Set<String> visited = new HashSet<>();
        Queue<String> q = new LinkedList<>();
        int step = 0;
        q.offer("0000");
        visited.add("0000");

        while (!q.isEmpty()) {
            int sz = q.size();
            for (int i = 0; i < sz; i++) {
                String cur = q.poll();
                // 判断是否到达终点
                if (cur.equals(target)) return step;
                // 将一个节点的合法相邻节点加入队列
                for (String neighbor : getNeighbors(cur)) {
                    if (!visited.contains(neighbor) && !deads.contains(neighbor)) {
                        q.offer(neighbor);
                        visited.add(neighbor);
                    }
                }
            }
            step++;
        }
        return -1;
    }

    // 将 s 的每一位向上或向下拨动一次，共 8 种相邻密码
    List<String> getNeighbors(String s) {
        List<String> neighbors = new ArrayList<>();
        for (int i = 0; i < 4; i++) {
            neighbors.add(plusOne(s, i));
            neighbors.add(minusOne(s, i));
        }
        return neighbors;
    }

    // 将 s[j] 向上拨动一次
    String plusOne(String s, int j) {
        char[] ch = s.toCharArray();
        if (ch[j] == '9') ch[j] = '0';
        else ch[j] += 1;
        return new String(ch);
    }

    // 将 s[j] 向下拨动一次
    String minusOne(String s, int j) {
        char[] ch = s.toCharArray();
        if (ch[j] == '0') ch[j] = '9';
        else ch[j] -= 1;
        return new String(ch);
    }
}
```

### 11.3 双向 BFS（进阶优化）

从起点和终点**同时**扩散，两边有交集时停止。Big O 不变，但实际更快。

> [!WARNING] 局限性
> 必须**知道终点在哪**才能用。比如二叉树最小深度（终点是未知的最近叶子）就不能用双向 BFS。

```java title="双向 BFS 核心（以转盘锁为例）"
public int openLock(String[] deadends, String target) {
    Set<String> deads = new HashSet<>(Arrays.asList(deadends));
    if (deads.contains("0000")) return -1;
    if (target.equals("0000")) return 0;

    // 用集合代替队列，可以快速判断是否有交集
    Set<String> q1 = new HashSet<>();
    Set<String> q2 = new HashSet<>();
    Set<String> visited = new HashSet<>();
    q1.add("0000");
    q2.add(target);
    visited.add("0000");
    visited.add(target);

    int step = 0;
    while (!q1.isEmpty() && !q2.isEmpty()) {
        step++;
        // 遍历过程中不能修改集合，用 newQ1 存储邻居
        Set<String> newQ1 = new HashSet<>();
        for (String cur : q1) {
            for (String neighbor : getNeighbors(cur)) {
                // 两个方向相遇，找到最短路径
                if (q2.contains(neighbor)) return step;
                if (!visited.contains(neighbor) && !deads.contains(neighbor)) {
                    newQ1.add(neighbor);
                    visited.add(neighbor);
                }
            }
        }
        q1 = newQ1;
        // 每次选择元素较少的集合进行扩散
        if (q1.size() > q2.size()) {
            Set<String> temp = q1;
            q1 = q2;
            q2 = temp;
        }
    }
    return -1;
}
```

---

## 十二、贪心算法

> [!IMPORTANT] 贪心 vs 回溯 vs 动归
> - 回溯的剪枝：提前排除不可能的答案，复杂度一般仍是**指数级**；
> - 动归的备忘录：避免重复计算，把树形结构优化成线性，复杂度一般是**多项式级**；
> - 以上两者都穷举了所有可行解。**贪心则是发现了「贪心选择性质」，不需要穷举所有解就能得到最优解**，效率最高。
>
> 并不是所有问题都有贪心选择性质，没把握时老老实实用动态规划。

**思考路径**：先想暴力穷举（画出递归树）→ 观察能否每一步都直接选出最优分支 → 能就是贪心。

::: code-group labels=[55 跳跃游戏, 45 跳跃游戏 II]

```java
public boolean canJump(int[] nums) {
    int n = nums.length;
    // 当前能跳到的最远位置
    int farthest = 0;
    for (int i = 0; i < n - 1; i++) {
        // 不断计算能跳到的最远距离
        farthest = Math.max(farthest, i + nums[i]);
        // 卡在了值为 0 的位置，跳不动了
        if (farthest <= i) return false;
    }
    return farthest >= n - 1;
}
```

```java
public int jump(int[] nums) {
    int n = nums.length;
    // [i, end] 是当前这一跳可以到达的区间
    int end = 0, farthest = 0;
    int jumps = 0;
    for (int i = 0; i < n - 1; i++) {
        // 在当前区间内，计算下一跳能到达的最远位置
        farthest = Math.max(nums[i] + i, farthest);
        // 走到当前区间的尽头，必须再跳一次
        if (end == i) {
            jumps++;
            end = farthest;
        }
    }
    return jumps;
}
```

:::

---

## 十三、分治算法

> [!NOTE] 分治思想 vs 分治算法
> - **分治思想**无处不在：除了回溯（遍历思路），几乎所有递归算法（动归、二叉树分解问题）都属于分治思想。
> - 狭义的**分治算法**有一个额外特征：**分解后求解比直接求解的时间复杂度更低**。如桶排序、归并排序。
>
> 原理类比：(a + b)^2 ≥ a^2 + b^2。所以一般只有**多项式级**复杂度的问题，才可能通过分治提升效率。

```java title="23. 合并 K 个升序链表（分治解法）"
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        if (lists.length == 0) return null;
        return mergeKLists(lists, 0, lists.length - 1);
    }

    // 定义：合并 lists[start..end] 为一个有序链表
    ListNode mergeKLists(ListNode[] lists, int start, int end) {
        if (start == end) return lists[start];
        int mid = start + (end - start) / 2;
        // 合并左半边
        ListNode left = mergeKLists(lists, start, mid);
        // 合并右半边
        ListNode right = mergeKLists(lists, mid + 1, end);
        // 后序位置：合并左右两个有序链表
        return mergeTwoLists(left, right);
    }

    ListNode mergeTwoLists(ListNode l1, ListNode l2) {
        // 同 LC 21
        ListNode dummy = new ListNode(-1), p = dummy;
        while (l1 != null && l2 != null) {
            if (l1.val > l2.val) { p.next = l2; l2 = l2.next; }
            else { p.next = l1; l1 = l1.next; }
            p = p.next;
        }
        p.next = (l1 != null) ? l1 : l2;
        return dummy.next;
    }
}
```

逐个两两合并是 O(Nk)，分治合并递归树高度 log k，每层合并总代价 O(N)，总复杂度降为 **O(N log k)**。

```java title="归并排序 = 二叉树后序遍历"
// 定义：排序 nums[lo..hi]
void sort(int[] nums, int lo, int hi) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;
    sort(nums, lo, mid);
    sort(nums, mid + 1, hi);
    // 后序位置：合并两个有序子数组
    merge(nums, lo, mid, hi);
}
```

---

## 十四、时空复杂度分析

### 14.1 Big O 记号两条规则

1. **只保留增长最快的项**，常数因子可忽略：`O(2N + 100) = O(N)`、`O(N^3 + 999N^2) = O(N^3)`。但注意 `O(2^(2N)) = O(4^N)`，指数里的常数不能随便消。
2. **Big O 表示上界**：估不准时按最坏情况放大上界即可，数量级（对数 / 线性 / 平方 / 指数）对上就行。

### 14.2 常用分析方法

| 场景 | 分析方法 |
| --- | --- |
| 循环 | 看嵌套层数和每层循环次数 |
| 双指针 / 滑动窗口 | 指针只增不减，每个元素进出各一次 → O(N) |
| 递归 | **递归树节点数 × 每个节点的工作量** |
| 带备忘录的递归 / DP | **状态总数 × 每个状态的选择数** |
| 回溯 | 决策树节点数，通常 O(N!) 或 O(2^N)，再乘每个节点的拷贝代价 |
| 空间 | 额外申请的数组 / 集合大小 + **递归栈深度** |

---

## 十五、必知必会数学技巧

### 15.1 模运算

- 加法：`(a + b) % k = (a % k + b % k) % k`
- 乘法：`(a * b) % k = (a % k) * (b % k) % k`（防止乘法溢出，最常用）
- 减法：`(a - b) % k = (a % k - b % k + k) % k`（`+ k` 防止出现负数）

### 15.2 快速幂与最大公约数

::: code-group labels=[快速幂 O(log b), 最大公约数 GCD]

```java
// 计算 (a ^ b) % k
long quickPow(long a, long b, long k) {
    long res = 1;
    a %= k;
    while (b > 0) {
        // b 为奇数
        if ((b & 1) == 1) {
            res = (res * a) % k;
        }
        a = (a * a) % k;
        // 右移一位，相当于除以 2
        b >>= 1;
    }
    return res;
}
```

```java
// 辗转相除法
int gcd(int a, int b) {
    return b == 0 ? a : gcd(b, a % b);
}

// 最小公倍数：先除后乘防溢出
long lcm(int a, int b) {
    return (long) a / gcd(a, b) * b;
}
```

:::

---

## 十六、Java 刷题易错点清单

> [!WARNING] 提交前扫一眼
> - `Integer` / `String` 比较用 `equals`，不要用 `==`。
> - 二分取中点用 `left + (right - left) / 2` 防溢出。
> - DP 初始化"正无穷"时，若后面有 `+1` 操作，不要用 `Integer.MAX_VALUE`，用 `amount + 1` 之类的值。
> - 回溯收集结果时必须**拷贝**：`res.add(new LinkedList<>(track))`，否则最后全是空列表。
> - 优先级队列比较器用 `Integer.compare(a.val, b.val)`，`a.val - b.val` 在极端值时可能溢出。
> - 把原链表节点接到新链表时，记得断开 `next`，防止成环。
> - 需要修改链表头结点时，优先上 `dummy` 虚拟头结点。
> - 滑动窗口默认用左闭右开 `[left, right)`，窗口长度就是 `right - left`。
> - 网格 DFS / BFS 别忘了越界判断和 visited 标记。
> - 最终提交前删掉 debug 输出，IO 很耗时。

---

## 总结

> [!TIP] 最后再背一遍
> - 数据结构：**数组 / 链表**的变换，关键是**遍历 + 访问**。
> - 算法：**穷举**，追求**无遗漏、无冗余**。
> - 递归：**树的视角** + **遍历 / 分解问题**两种思维。
> - 二叉树是一切递归的基础：**回溯 / DFS = 遍历思维**，**动规 / 分治 = 分解问题思维**，**BFS = 层序遍历**。
> - 非递归技巧（双指针、滑动窗口、二分、前缀和、贪心）都是在「**聪明地穷举**」。

参考资料：[labuladong 的算法笔记 · 第零章 核心刷题框架汇总](https://labuladong.online/zh/algo/home/)
