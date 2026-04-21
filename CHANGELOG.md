# 变更记录

## Beta 0: 本地档案、可选加密、分组和账户

- **本地桌面程序**（Iced 0.13，窗口 960 × 640）：开始页点 "Open Profile..." 或 "New Profile..." 选一个 `.db` 文件当档案（profile），放在哪自己定。
- **可选加密**（`crypto.rs`、`Db::open`）
  - 新建时设了主密码就加密，留空则不加密。
  - 加密用 Argon2id（64 MiB、3 轮、4 线程）从密码和 16 字节随机盐派生 32 字节密钥，交给 SQLCipher；盐存在同名的 `.salt` 文件。
  - 有 `.salt` 文件的档案打开时要输密码，密码不对显示 "wrong password"；派生出的密钥用完清零，主密码在新建、解锁成功后清零。
  - 新建时选了已存在的文件，删掉旧文件（连同 `.salt`）重建。
- **分组和账户**（`db.rs`、`model.rs`）
  - 左栏是分组，能新建、删除；删分组连同其中的账户一起删。
  - 右边是当前分组的账户卡片：网站、Email、Region、Payment、Notes；能新建、编辑、删除，网站必填。
  - 搜索框在当前分组里按这五项筛。
- **"Lock" 回到开始页**
- 合计：改了 5 个 .rs 文件（新增 5 个），加 891 行、删 0 行；数据和配置文件：`.gitignore`、`Cargo.lock`；依赖：`iced`、`rusqlite`（`bundled-sqlcipher-vendored-openssl`）、`argon2`、`rand`、`zeroize`、`rfd`。没有测试。
