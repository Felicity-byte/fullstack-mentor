# 好坏解释对比

> 用具体例子校准解释质量。每个场景给一个 ❌ 差例子、一个 ✅ 好例子，并说明为什么。

---

## 场景 1：JWT access token

`	s
const token = jwt.sign({ sub: userId, role }, secret, { expiresIn: '15m' });
`

### ❌ 差

> "这里使用 jwt.sign 方法签发一个 JWT token，payload 包含 sub 和 role 字段，设置 expiresIn 为 15 分钟。"

**为什么差**：全是术语翻译（"签发 JWT token"——不懂 JWT 的人还是不懂），没说为什么 15 分钟，没说为什么用 sub 而不是 userId。

### ✅ 好

`	s
const token = jwt.sign({ sub: userId, role }, secret, { expiresIn: '15m' });
// ← JWT 就像游乐园手环——上面印着你是谁(sub)、能玩什么(role)
// 15 分钟过期：手环贴手腕上到处晃，时间短点，丢了也不怕
// sub 是国际标准写法，不用自定义 userId——以后换成微信登录别人也认识
`

**为什么好**：用游乐园手环比喻，解释了三层（是什么、为什么 15 分钟、为什么 sub）。术语只有 JWT 和 sub 两个，其余是类比。

---

## 场景 2：bcrypt 哈希

`	s
const hash = await bcrypt.hash(password, 12);
`

### ❌ 差

> "bcrypt.hash 使用 12 轮 salt rounds 对密码进行哈希，返回包含 salt 的哈希值。12 轮提供了足够的安全强度。"

**为什么差**："salt rounds"、"安全强度"——全是术语堆砌，新手完全不知道在说什么。

### ✅ 好

`	s
const hash = await bcrypt.hash(password, 12);
// ← bcrypt 是一个"故意做得很慢的绞肉机"
// 正常哈希一秒处理 10 万次，bcrypt 一秒只处理几次
// 对正常用户来说，登录多等 0.3 秒没感觉
// 但对黑客来说，暴力猜密码从"一小时试一亿次"变成了"一小时试几千次"
// 12 是"慢度"（轮数），越大越慢——12 是当前公认的甜点值
`

**为什么好**："故意做得很慢的绞肉机"——一听就记住。解释了为什么慢是好事（防黑客不防用户），还解释了 12 的含义。比喻先行，术语辅助。

---

## 场景 3：函数级解释 — 中间件

`	s
function authenticate(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'No token' });
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    return res.status(401).json({ error: 'Invalid token' });
  }
}
`

### ❌ 差

> "authenticate 中间件从请求头提取 Bearer token，使用 jwt.verify 验证，验证通过后调用 next() 继续处理链。"

**为什么差**：只是把代码翻译成人话。没有回答"为什么这样设计"、"为什么放在这"、"不放这行不行"。

### ✅ 好

`
**authenticate** — 门卫大叔，每个请求都先过他这关

→ 做什么：检查你有没有合法"手环"（JWT token），有就放行，没有就拦下
→ 为什么这么写：Express 中间件是天然的门卫机制——来了请求先过安检通道，通过了才能到目的地。不用中间件，就得在每个路由里都写一遍"验手环"，代码重复 100 遍
→ 不这么写会怎样：把验证逻辑塞在每个路由里 = 门卫不站门口，走进去屋里每个房间都有人问你要证件，浪费口舌还容易漏
`

**为什么好**：门卫比喻瞬间理解角色。三层结构完整（做什么 → 为什么 → 不这样做会怎样）。比代码翻译多了一层"设计意图"。

---

## 场景 4：数据库事务

`	s
await pool.query('BEGIN');
await pool.query('UPDATE accounts SET balance = balance - 100 WHERE id = ', [fromId]);
await pool.query('UPDATE accounts SET balance = balance + 100 WHERE id = ', [toId]);
await pool.query('COMMIT');
`

### ❌ 差

> "使用数据库事务确保转账操作的原子性，BEGIN 开始事务，COMMIT 提交，如果出错可以 ROLLBACK。"

**为什么差**："原子性"——这个词对新手零意义。没说如果不包事务会发生什么，没说为什么不能分两步。

### ✅ 好

`
**转账操作** — 要么全做要么全不做

→ 做什么：从 A 扣 100 元，给 B 加 100 元，两步绑在一起
→ 为什么用事务包起来：想象钱在银行柜台之间运输。如果包在"包裹车"里（事务），车到了目的地才卸货（COMMIT），路上翻了全部退回（ROLLBACK）。如果不用事务——"A 扣了 100 元"成功了，"给 B 加 100 元"失败了——100 元凭空消失了！
→ 常见坑：忘了 COMMIT，事务一直开着 = 银行柜台暂停营业，其他人都办不了业务（锁表）
`

**为什么好**："包裹车"比喻直观传达了事务的 all-or-nothing 特性。点出常见坑（忘记 COMMIT）是加分项。

---

## 场景 5：连接池

`	s
const client = await pool.connect();
try {
  const result = await client.query('SELECT * FROM users WHERE id = ', [id]);
  return result.rows[0];
} finally {
  client.release();
}
`

### ❌ 差

> "从连接池借用连接，执行查询后在 finally 块中释放连接回池中。"

**为什么差**：翻译代码，没解释"为什么要用连接池"、"为什么必须用 try...finally"、"不释放会怎样"。

### ✅ 好

`	s
const client = await pool.connect();
// ← 从"餐桌池"借一张桌子，不是新建一张——省时省力
try {
  // ... 查询 ...
} finally {
  client.release();
  // ← 必须还回去！finally 保证就算菜上错了（抛异常），桌子也还回去
  // 不还的话：10 张桌子全被占着不还 → 新客人站着等 → 网站崩了
}
`

**为什么好**：餐桌比喻解释连接池。强调 inally 的作用（报错也还），并用"不还会怎样"点出后果。

---

## 核心口诀

写解释时默念三句话：

1. **不是翻译代码，是翻译意图** — 别说"这段代码做了什么"，说"为什么需要这段代码"
2. **比喻从厨房/餐厅/快递/游乐园来，不从另一个技术概念来** — "内存就像缓存"是无效类比
3. **解释完让读者能讲给朋友听** — 如果你的解释别人没法转述给另一个人，它不够好