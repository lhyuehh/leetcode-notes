# 208. 实现 Trie (前缀树)（中等）🔥

> **一句话核心**：前缀树是一棵**边存字符、节点存子字典 `son` 和结束标记 `isend`** 的多叉树；`insert` 沿路径缺啥补啥并置 `isend = True`，`search` 与 `startsWith` 共用同一段“顺藤摸瓜”逻辑，唯一区别是 `search` 最后必须检查 `cur.isend`。

![208-前缀树结构与isend标记](assets/208-前缀树结构与isend标记.svg)

---

## 一、核心直觉：为什么一定要建成“树结构”？

> 对应你代码里的关键思考：`# 不能直接记录数字的原因是，需要能是树的结构`

1. **为什么不能只用哈希表 `set` 或计数器？**
   - 如果把所有单词放进一个扁平 `set`，`search(word)` 确实是 $O(L)$，但 `startsWith(prefix)` 必须遍历集合里的每个词去比对前缀，时间复杂度退化为 $O(N \cdot L)$。
   - 如果只存数字/计数，无法表达字符之间的**先后顺序与共享前缀分支**（例如 `"app"`、`"apple"`、`"apply"` 前三个字符共用同一条路径，后面才分叉）。
2. **节点 `Node` 只需要两个核心字段**：
   - `self.son = {}`：字符 `c -> 下一个 Node` 的映射（也可以用长度 26 的数组 `[None] * 26`，Python 面试用 `dict` 更简洁且天然支持任意字符集）。
   - `self.isend = False`：标记**是否有完整单词在当前节点结束**。没有它，插入 `"apple"` 后就分不清 `"app"` 到底是一个独立单词，还是仅仅是 `"apple"` 的前缀。

---

## 二、我的 AC 代码 vs 精简复用写法

### ✅ 我的 AC 代码（清晰直白，一次过）

```python
class Node:
    def __init__(self):
        self.son = {}
        self.isend = False


class Trie:
    def __init__(self):
        self.root = Node()

    def insert(self, word: str) -> None:
        cur = self.root
        for c in word:
            if c not in cur.son:
                cur.son[c] = Node()
            cur = cur.son[c]
        cur.isend = True

    def search(self, word: str) -> bool:
        cur = self.root
        for c in word:
            if c not in cur.son:
                return False
            cur = cur.son[c]
        return cur.isend  # 等价于 if cur.isend: return True else: return False

    def startsWith(self, prefix: str) -> bool:
        cur = self.root
        for c in prefix:
            if c not in cur.son:
                return False
            cur = cur.son[c]
        return True
```

### ✨ 进阶精简版（抽公共 `_find` 辅助方法）

`search` 和 `startsWith` 的遍历代码完全重复，面试时抽一个 `_find(prefix)` 会显得工程感更好：

```python
class Trie:
    def __init__(self):
        self.root = Node()

    def insert(self, word: str) -> None:
        cur = self.root
        for c in word:
            if c not in cur.son:
                cur.son[c] = Node()
            cur = cur.son[c]
        cur.isend = True

    def _find(self, prefix: str):
        cur = self.root
        for c in prefix:
            if c not in cur.son:
                return None
            cur = cur.son[c]
        return cur

    def search(self, word: str) -> bool:
        node = self._find(word)
        return node is not None and node.isend

    def startsWith(self, prefix: str) -> bool:
        return self._find(prefix) is not None
```

- **时间复杂度**：`insert`、`search`、`startsWith` 均为 $O(L)$，$L$ 为输入字符串长度。
- **空间复杂度**：$O(\sum L_i)$，最坏情况下无共享前缀，节点总数等于所有插入字符总数。

---

## 三、面试高频 Follow-up（TikTok 搜索联想场景）

1. **Search Query 自动补全（Auto-complete / Top-K 热词联想）**：
   - 给定前缀 `prefix`，先用 `_find(prefix)` 定位到前缀末尾节点，再从该节点出发做 DFS 收集所有 `isend == True` 的词；如果要高并发 $O(L)$ 返回 Top-K 热词，可以在每个 `Node` 上额外缓存 `top_k` 列表（插入/更新词频时沿路径维护）。
2. **如何支持删除一个单词 `delete(word)`？**
   - 不能直接删节点（可能其他词共用该前缀）：如果目标节点还有子节点，只需把 `isend = False`；如果没有子节点，可以顺着路径向上清理不再被其他词使用的孤立节点（或给节点加 `pass_cnt` 计数）。
3. **关联高频题**：
   - `211. 添加与搜索单词`（支持通配符 `.` → 遇到 `.` 时 DFS 枚举 `cur.son.values()`）
   - `212. 单词搜索 II`（网格 DFS + Trie 剪枝）
