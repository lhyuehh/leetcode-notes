# Python 语法与高频编码避坑清单

> 专门整理刷题过程中**非算法思维层面的 Python 语法坑与编码习惯问题**。思路对了但 Submit 报错 / WA / TLE，优先按这份清单自查。

---

## 一、列表运算与初始化陷阱

### 1. 列表乘整数 `k * list` 不是向量乘法（`215`）
- **机制**：Python 中 `整数 * 列表` 表示**列表重复**，`负数 * 列表` 直接变成**空列表 `[]`**！
- ❌ `heap = -1 * nums` → 结果是 `[]`，后面 `heappop` 直接 `IndexError`
- ✅ `heap = [-x for x in nums]` → 逐元素运算必须用**列表推导式**

### 2. 二维列表浅拷贝共享引用（`72`）
- **机制**：`[[0] * n] * m` 里的 `m` 行其实指向**同一块内存**，改 `dp[0][1]` 会把 `dp[1][1]`、`dp[2][1]` 全部一起改掉。
- ❌ `dp = [[0] * (n + 1)] * (m + 1)` 或 `[0 for _ in range(n + 1)] * (m + 1)`
- ✅ `dp = [[0] * (n + 1) for _ in range(m + 1)]`

### 3. 收集可变列表忘记 `.copy()`（`78`、`46`、`131`）
- **机制**：`res.append(path)` 存的是**引用地址**，后面 `path.pop()` 回溯时，已经放进 `res` 的列表也会被一起清空，最后得到一堆 `[]`。
- ❌ `res.append(path)`
- ✅ `res.append(path.copy())`（或 `res.append(path[:])`）

### 4. 单调栈用 `append` 补零，而不是预分配（`739`）
- **习惯**：需要“按原下标回填结果”的题，先预分配定长数组，省去末尾手动补零、避免下标错位。
- ✅ `res = [0] * n`，结算时直接 `res[prev] = i - prev`

---

## 二、作用域、变量名与返回值

### 1. `nonlocal` 声明不能顺带赋值（`98`）
- ❌ `nonlocal pre = node.val` → `SyntaxError`
- ✅ 先单独声明 `nonlocal pre`，下一行再写 `pre = node.val`

### 2. 嵌套函数忘记写 `return`（`322`）
- **机制**：Python 函数没写 `return` 默认返回 `None`，外层一旦做 `1 + dfs(...)` 就会报 `TypeError: unsupported operand type(s) for +: 'int' and 'NoneType'`。
- ✅ 写完内部 `dfs` 先扫一眼最后一行有没有 `return ans`

### 3. 循环变量重名 / 用错旧下标（`994`）
- **习惯**：外层循环用 `i, j`，内层做四方向扩散时，新坐标单独起名 `nx, ny`，不要和外层变量混用。
- ❌ `if grid[i][j] == 1: grid[i][j] = 2`（在方向循环里用错了外层 `i, j`）
- ✅ `nx, ny = x + dx, y + dy`，后面统一操作 `grid[nx][ny]`

### 4. 混用“定长下标覆盖”和“动态栈 pop”（`46`）
- ❌ 一边初始化 `path = []`，一边写 `path[i] = x` 又写 `path.pop()` → `IndexError`
- ✅ 二选一并保持到底：
  - **定长槽位流**：`path = [None] * n`，用 `path[i] = x` 直接覆盖，**不用** `pop`
  - **动态栈流**：`path = []`，配对使用 `path.append(x)` + `path.pop()`

---

## 三、下标边界与切片（Off-by-One）

### 1. 网格上界写成 `<= m` / `<= n`（`994`）
- **机制**：长度为 `m` 的数组合法下标是 `0` 到 `m - 1`。
- ❌ `x + dx <= m`
- ✅ `0 <= nx < m and 0 <= ny < n`（Python 支持连写范围判断，最不容易写错）

### 2. 越界判断写在 `and` 右边
- **机制**：Python 从左到右短路求值，下标检查必须放最左边保护右边的数组访问。
- ❌ `while grid[nx][ny] == 1 and 0 <= nx < m:` → 先越界报错 `IndexError`
- ✅ `while 0 <= nx < m and 0 <= ny < n and grid[nx][ny] == 1:`

### 3. 切片右端点漏 `+ 1`（`131`）
- **机制**：Python 切片 `s[i:j]` 是**左闭右开 `[i, j)`**，不包含 `j`。
- ❌ 要切包含 `i` 到 `j` 的子串却写了 `s[i:j]`
- ✅ 切 `[i, j]` 必须写 `s[i:j + 1]`，下一层递归起点也是 `j + 1`

---

## 四、容器判空与循环控制

### 1. `deque([root])` 没给 `root` 判空（`102`、`199`）
- **机制**：`[None]` 是一个**长度为 1 的非空列表**，`bool(deque([None]))` 为 `True`！空树直接进 `while queue:` 后调 `node.val` 会报 `AttributeError`。
- ✅ BFS 开头第一行固定写：`if not root: return []`

### 2. 单调栈 / 单调队列存“值”而不是存“下标”（`42`、`239`、`739`、`84`）
- **机制**：存了值就丢了位置信息，算不出宽度 / 天数差，也判断不了滑窗是否过期。
- ✅ 栈/队列里**永远存下标 `i`**，比大小时索引回原数组：`nums[stack[-1]]`

### 3. 该用 `while` 连续清理时写成了 `if`
- **机制**：缩窗或弹栈往往要一次清掉多个不合法元素，`if` 只会清 1 个。
- ✅ 缩窗、单调栈弹栈、清理过期队头一律用 `while`

### 4. 每轮必做的更新放进了 `if/else` 分支里
- **习惯**：指针推进（如链表 `cur = cur.next`）、队列长度刷新（`queuelength = len(queue)`）如果每轮都要执行，必须放在 `if/else` 外面，或直接用 `for _ in range(len(queue)):` 自动锁当前层长度。

---

## 五、递归写法自查

### 1. 递归出口（Base Case）没放函数第一行（`17`、`78`、`46`、`131`）
- ✅ `dfs` 一进来先写 `if not node:` / `if i == n:` / `if target < 0:`，把边界挡在最前面，后面代码才安全。

### 2. 同一子树递归调用了两次没存变量（`543`）
- ❌ `max(depth(node.left), depth(node.right))` 外面再单独调一次 `depth(node.left)` → 每层翻倍，直接退化成指数级 TLE
- ✅ 必须先缓存：`l = dfs(node.left)`、`r = dfs(node.right)`，后面统一用 `l` 和 `r`

---

## 六、字典、标准库拼写与方法调用（`347`）

### 1. `defaultdict()` 漏传默认类型 `int`
- ❌ `freq = defaultdict()` → 没传工厂函数默认是 `None`，执行 `freq[num] += 1` 直接报 `KeyError`
- ✅ `freq = defaultdict(int)`，或者直接一行 `freq = Counter(nums)`

### 2. 字典遍历拆包漏掉 `.items()`、调方法漏加括号 `()`
- ❌ `for key, value in freq:` → 直接遍历字典只返回 `key`，拆包直接报 `TypeError`
- ❌ `list(freq.values)` → 漏加括号拿到的是方法对象而不是值列表
- ✅ 拿键值用 `freq.items()`，拿值用 `freq.values()`

### 3. 标准库拼写与堆元组顺序
- ❌ `heapy.heapify(...)` → 标准库叫 **`heapq`**（heap + queue）
- ✅ 往 `heapq` 里放元组时，**按谁排序就把谁放第 1 位**（如 `(-freq, num)`）

---

## 交题前 10 秒快速自检表

1. 空输入保护了吗？（`if not root:` / `if not nums:`）
2. 网格/数组下标严格 `< m` 且放 `and` 最左边了吗？
3. 二维 DP 用 `[[0] * n for _ in range(m)]` 了吗？
4. 回溯收集结果写 `.copy()` 了吗？
5. 递归函数最后有 `return` 吗？`l, r` 缓存了吗？
6. 列表取反用 `[-x for x in nums]` 了吗？字典写 `defaultdict(int)` 和 `.items()` 了吗？
