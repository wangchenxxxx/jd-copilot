# W1 环境闭环：我把 Git、uv、curl、排错这一整套都跑了一遍

> 一个 27 届应届生做 AI 应用岗作品集的第一周。不碰 LangChain，先把"能提交、能回滚、能调 API、能查错"的闭环跑通——本文贴出每一步真实命令与结果，以及我为什么先做这些。

## 现象：我一开始想直接学 LangChain

拿到飞书和阿里两份 JD 后，我的第一反应是赶紧学 RAG、Agent、LangChain——JD 里全是这些词。但两份 JD 里都藏着另一句话：飞书写"重视代码质量、测试与日志规范，有较强的问题排查能力"，阿里写"拒绝纸上谈兵，有自己独立完成的小项目"。

我卡住的地方不是"不知道框架怎么用"，而是**就算照教程做出一个 demo，我也没法证明它是我做出来的、出了问题能查、换台机器还能跑**。所以我决定先花一周做一件反直觉的事：把工程闭环跑通，再碰框架。

这篇是我 W1 实际执行的全部命令，按模块顺序贴出来。环境：Windows MSYS2 UCRT64 终端 / uv 0.11.29 / Python 3.12.13 / Git（PortableGit）。

---

## 模块一：Git 身份配置与仓库初始化

先配置署名，否则第一次 `commit` 就会卡住：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
git config --list
```

**做什么**：告诉 Git 每次提交署名是谁。**为什么**：提交记录会永久带上它，团队靠这个辨认作者；`git config --list` 是验证配置是否生效。

建目录、进目录、初始化仓库：

```bash
mkdir ai-learning && cd ai-learning
git init
git status
```

**做什么**：`mkdir` 建文件夹，`cd` 进入，`git init` 在里面创建隐藏的 `.git` 目录，把普通目录变成仓库。**为什么先建目录再 init**：避免在用户主目录直接 init，导致所有文件都被追踪。

这里我踩过一个小坑：在终端里打 `cd /d D:\Git_study_repo\ai_learning`，报 `bash: cd: too many arguments`。原因是 `/d` 是 CMD 的"切换盘符"开关，bash 不认识，把它当成第二个路径参数。正确写法是 MSYS 路径：

```bash
cd /d/Git_study_repo/ai_learning
pwd    # 验证：/d/Git_study_repo/ai_learning
```

**做什么**：把 Windows 的 `D:\` 翻译成 bash 认识的 `/d/`。**为什么**：bash 来自 Unix，Unix 没有盘符概念，所有路径从根目录 `/` 长出；`/d/` 是 MSYS2 做的一层路径翻译。

---

## 模块二：安装 uv 与解决版本冲突

装 uv（包管理器）我用的是 winget：

```bash
winget install --id=astral-sh.uv -e
```

装完验证时发现了问题：

```bash
uv --version
which -a uv
```

**真实结果**：winget 装的是 `0.13.13`，但 `uv --version` 输出的是 `uv 0.11.29 (901092ee1 2026-07-15 ...)`。`which -a uv` 列出两个路径：

```
/c/Users/14176/.local/bin/uv          ← 旧版 0.11.29，排第一，生效
...winget 包目录.../uv.exe            ← 新版 0.13.13，排第二，永远轮不到
```

**根因**：PATH 是 shell 查找命令的搜索顺序列表，命中第一个就停。`which -a` 按 PATH 顺序列出所有同名程序——排第一的"赢了"。winget 提示"已修改路径环境变量；重启 shell 以使用新值"，但当前会话的 PATH 还是旧的。

**怎么解决**：我选了"统一到旧版"，卸载 winget 装的新版，系统里只剩 0.11.29：

```bash
winget uninstall --id astral-sh.uv
which -a uv
uv --version
```

**为什么这个选择合格**：我的目标不是"用最新版"，而是"只有一个版本、结果可复现"。0.11.29 完全够跑 `uv init / add / run`。

---

## 模块三：项目初始化与装第一个包

```bash
uv init --no-package
uv add requests
uv run python -c "import requests; print(requests.__version__)"
```

**做什么**：`uv init` 生成 `pyproject.toml`、`.python-version`；`--no-package` 表示不做成要发布的 Python 包；`uv add requests` 装包并生成 `uv.lock`；最后一条在项目虚拟环境里启动 Python 验证。

**真实结果**：`uv add` 时输出 `resolved 6 packages`、`installed 5 packages`，装了 certifi 2026.11.20、charset-normalizer 3.4.3、idna 3.21、requests 2.34.2、urllib3 2.8.0。**为什么只 add 一个却装了五个**：requests 自己依赖另外四个——这就是依赖树。最后一条输出 `2.34.2`，证明环境真的能用。

这里有个 warning：`Failed to hardlink files; falling back to full copy`。**根因**：uv 默认用硬链接把包从缓存复制进 `.venv`，但硬链接不能跨文件系统——我的缓存在 C 盘、虚拟环境在 D 盘，于是回退成完整复制。这是警告不是错误，包照样装好了；消除方法是 `export UV_LINK_MODE=copy`。

**为什么用 `uv run python` 而不是直接 `python`**：`uv run` 会自动进入虚拟环境、确保依赖装好再执行；直接 `python` 用的是系统 Python，很可能找不到刚装的包。

---

## 模块四：Git 三棵树闭环（今天最有价值的一练）

先制造第一次提交：

```bash
mkdir -p src experiments notes
echo "# AI 应用研发 · 16 周学习档案" > README.md
git status
git add README.md
git commit -m "chore: 初始化学习仓库结构"
git log --oneline
```

**做什么**：`>` 是覆盖写入；`git add README.md` 只暂存这一个文件（故意不用 `git add .`）；`git commit -m` 把暂存区内容永久记录，`chore:` 是约定俗成的"杂务"前缀；`git log --oneline` 验证。

我卡过一次：直接跑 `git log --oneline` 报 `fatal: your current branch 'master' does not have any commits yet`。**读错误栈**：`fatal:` 表示操作无法继续的状态错误，关键是 `does not have any commits yet`——前置条件不满足（没提交过），所以修法不是改命令，而是先制造一次提交。

然后故意犯错再回滚：

```bash
echo "这是一行错误内容" >> README.md
git add README.md
git commit -m "chore: 故意提交一个错误用于练习"
git log --oneline

git reset --mixed HEAD~1
git status
git checkout -- README.md
git log --oneline
```

**做什么**：`>>` 是追加写入；`HEAD~1` 指"当前提交的上一个"；`--mixed` 表示撤销提交但**保留文件改动**（错误内容还在 README 里，`git status` 显示"已修改未暂存"）；`git checkout -- README.md` 把文件恢复到上次提交的状态（更现代的写法是 `git restore README.md`）。

**为什么用 mixed 不用 hard**：mixed 给你"检查后再丢弃"的机会，是可逆的安全回滚；`--hard` 会连工作区改动一起永久丢弃。这是三棵树模型的核心——**工作区 → 暂存区 → 提交**，回滚的边界就在"你想保住哪一层"。

跑完 `git log` 只剩一条初始化提交，仓库恢复干净，证明我真的理解了三棵树。

---

## 模块五：curl 打通 HTTP 与状态码分诊

```bash
curl -I https://example.com
curl -sS -o /dev/null -w '状态码:%{http_code}\n耗时:%{time_total}s\n' --max-time 10 https://example.com
curl -I https://example.com/this-page-does-not-exist-xyz
```

**做什么**：`-I` 只请求响应头（第一行就是状态码，我看到了 `HTTP/2 200`）；第二条 `-sS` 静默但保留错误、`-o /dev/null` 丢弃响应体、`-w` 按模板输出两个数字、`--max-time 10` 防挂死；第三条故意打错地址，返回 `404`。

**为什么**：状态码是排错时第一时间的责任划分。我记住的分诊规则：

| 类别 | 潜台词 | 责任方 |
|---|---|---|
| 2xx | 办成了 | — |
| 3xx | 东西不在原处，给你新地址 | — |
| 4xx | 服务端看懂了但拒绝 | **我的请求错了** |
| 5xx | 服务端明白但自己故障 | **服务端错了** |

`404` 属于 4xx——服务器好好回了一句"这页不存在"，它没坏。排错口诀：**看到 4xx 先检查自己的请求，看到 5xx 才去看服务端日志**。这个数字后面调大模型 API、查接口错误会一直用到。

但网页不等于 API。验收清单要求"调通一个公开 API"，所以我又打了一次 GitHub 的公开 REST 接口：

```bash
curl -sS -o /dev/null --max-time 15 -w '正常:%{http_code} %{content_type}\n' \
  https://api.github.com/repos/octocat/Hello-World
curl -sS -o /dev/null --max-time 15 -w '错误:%{http_code} %{content_type}\n' \
  https://api.github.com/this-endpoint-does-not-exist-xyz
curl -sS -I --max-time 15 https://api.github.com/repos/octocat/Hello-World | head -8
```

**做什么**：`-o /dev/null` 丢掉长长的 JSON 响应体，只留下 `-w` 模板里的状态码和内容类型；`-I` 只取响应头。**真实结果**：正常端点 `200 application/json; charset=utf-8`（0.32s），错误端点 `404 application/json; charset=utf-8`，响应体是 `{"message": "Not Found", ...}`；响应头里有 `ETag: W/"c443..."`、`Cache-Control: public, max-age=60`、`Vary`——这些是 API 的典型特征，静态网页没有。

**为什么这一步不能省**：调网页只能证明"网络通"，调 API 才能证明"我能读懂结构化返回、能区分业务错误和 HTTP 错误"。后面接大模型 SDK 时，拿到的就是这种 JSON + 状态码组合。

---

## 模块六：Linux 排错四件套

造一份模拟日志（200 行，每 17 行插一条 ERROR）：

```bash
for i in $(seq 1 200); do
  if [ $((i % 17)) -eq 0 ]; then
    echo "2026-12-08 09:00:00 ERROR request_id=$i timeout"
  else
    echo "2026-12-08 09:00:00 INFO request_id=$i ok"
  fi
done > experiments/sample.log
```

**做什么**：`seq 1 200` 生成序列，`$((i % 17))` 是取模（整除得 0），`>` 把循环输出写进文件。**为什么自己造**：真实日志不可控，造的日志我能精确知道"应该有几条错误"，才能验证命令对不对。

四个动作各练一遍：

```bash
grep "ERROR" experiments/sample.log              # 过滤：只看错误行
grep "ERROR" experiments/sample.log | wc -l       # 管道：统计错误数
grep "ERROR" experiments/sample.log | head -5     # 管道：只看前 5 条
tail -20 experiments/sample.log                   # 看最新 20 行
ps -W | grep -i python                            # 看进程
```

**真实结果**：`grep "ERROR" | wc -l` 输出 **11**（200 行里每 17 行一条，200÷17=11）；`sample.log` 最终 8592 字节。

**这里我踩了一个坑**：一开始我用的是 `ps | grep -i python`，**没有输出**。根因是 MSYS2 的默认 `ps` 只列 MSYS2 自己的进程子树（就 5 行），Python 是 Windows 原生进程，要用 `ps -W`（`-W` 是 MSYS2/Cygwin 特有的"列出 Windows 原生进程"参数）才看得到。加上 `-W` 后抓到了两个 python 进程（WINPID 14048 是 `.venv\Scripts\python.exe` 入口，3368 是 uv 缓存里的解释器本体）。**这是"工具正常但前提不成立"的典型——命令没报错也没输出时，先问"我查的对象存在吗"**。

再练 `tail -f` 实时追踪：开两个终端都 `cd` 到仓库目录，终端 A 跑 `tail -f experiments/sample.log`（光标停住），终端 B 跑 `echo "2026-12-08 10:00:00 ERROR new one" >> experiments/sample.log`，回 A 看新行自己冒出来，`Ctrl+C` 退出。**为什么**：线上排错就是"日志在滚动，你盯最新几条"，这个动作比解释一百遍管用。两个终端必须在同一目录，否则相对路径会报 `No such file or directory`。

---

## 模块七：依赖隔离实验与导出清单

建第二个项目装一个**不同版本**的 requests：

```bash
export UV_LINK_MODE=copy
mkdir -p /d/Git_study_repo/venv_isolation_demo && cd /d/Git_study_repo/venv_isolation_demo
uv init --no-package
uv add "requests==2.28.0"
uv run python -c "import requests; print('项目B:', requests.__version__)"
cd /d/Git_study_repo/ai_learning
uv run python -c "import requests; print('项目A:', requests.__version__)"
```

**做什么**：`export UV_LINK_MODE=copy` 告诉 uv 直接用复制，避开跨盘硬链接警告；`==2.28.0` 是精确版本锁定；`&&` 表示前一条成功才执行后一条。

**真实结果**：项目 B 输出 `2.28.0`，项目 A 输出 `2.34.2`。

| 项目 | 声明 | 实际版本 |
|---|---|---|
| A（ai_learning） | `requests>=2.34.2` | 2.34.2 |
| B（venv_isolation_demo） | `requests==2.28.0` | 2.28.0 |

**这就是虚拟环境存在的全部理由**：同一个库的两个版本，在两个项目里和平共存，谁也不覆盖谁。隔离发生在 `.venv`，但"隔离成什么样"由 `pyproject.toml`（我声明想要什么）和 `uv.lock`（工具记录实际用了什么）决定。

导出依赖清单：

```bash
uv export --format requirements.txt -o requirements.txt --no-emit-project
```

**做什么**：把 `uv.lock` 的精确版本导出成 requirements 格式。**真实结果**：生成 144 行、11549 字节的文件，开头两行是 uv 自动写的"出身说明"：

```
# This file was autogenerated by uv via the following command:
#    uv export --format requirements.txt -o requirements.txt --no-emit-project
certifi==2026.11.20 \
    --hash=sha256:7422df... \
    --hash=sha256:af1cb2...
    # via requests
```

**为什么做这步**：把 uv 的锁定结果翻译成 pip、Docker、CI 都认识的通用语言。带 `--hash` 是为了让 `pip install --require-hashes` 能验证包没被篡改；`# via requests` 保留了依赖树关系——这就是为什么导出的是 144 行、而 `pyproject.toml` 只有 9 行。

**一个边界**：`pip freeze` 也能导出，但它导出当前环境里所有包（包括你随手装的无关包）；`uv export` 只导出这个项目声明的依赖树。环境干净，导出才有意义。

---

## 模块八：远端连接验证与推送

先把本地提交推上去，验证三层：

```bash
git remote -v
GIT_TERMINAL_PROMPT=0 git ls-remote origin
git push -u origin master
git ls-remote --heads origin
```

**做什么**：`git remote -v` 看本地配的远端地址；`git ls-remote origin` 发只读请求问"远端有哪些分支"，不改任何东西；`git push -u` 推送并建立本地分支与远端的追踪关系。

**真实结果**：第一次 `ls-remote` 退出码 0 但输出 0 条引用——**这不是失败，是远端还是空仓库**（我建仓库时没勾选初始化 README）。push 后 `ls-remote --heads origin` 返回 `360dac3b3e3f2b7c7a754052323dd45ff8f6e674 refs/heads/master`，和本地 HEAD 一致；`git status` 显示 `Your branch is up to date with 'origin/master'`。

**三层验证法**：配置（`remote -v`）→ 连通（`ls-remote`）→ 可写（`push`）。`ls-remote` 没输出 ≠ 连接失败，退出码 0 就代表访问成功；"能看"和"能改"是两种权限，所以第三层必须真推一次。

---

## 模块九：文档沉淀与分两次提交

把实验结果写成对照表（`EXPERIMENTS.md`）：

```bash
cat > EXPERIMENTS.md << 'EOF'
# 实验记录

| 实验 | 改动 | 结果 | 结论 |
|---|---|---|---|
| 虚拟环境隔离 | 项目B装 requests 2.28.0，项目A保持 2.34.2 | A=2.34.2, B=2.28.0 | 不同项目依赖版本互不干扰 |
| HTTP 状态码 | curl 请求 example.com 及不存在的路径 | 200 / 404 | 404 属 4xx，请求方错误 |
EOF
```

**做什么**：`<< 'EOF'` 是 here-doc，把中间内容整体写进文件；单引号包裹的 EOF 表示不做变量展开。**为什么**：这是"改了什么→结果如何→结论"的证据链起点，16 周后这个文件会有几十行。

收尾时分两次提交（这是当时实际执行的命令）：

```bash
rm main.py
printf '.venv/\n__pycache__/\n*.pyc\n' > .gitignore
git add .gitignore pyproject.toml uv.lock .python-version requirements.txt
git commit -m "chore: 锁定依赖版本并配置忽略规则"
git add README.md EXPERIMENTS.md notes/ experiments/
git commit -m "docs: 完成 W1 学习记录与实验数据"
git push
```

**做什么**：`rm main.py` 删 uv 生成的 hello world 模板（不该进作品集）；`printf` 比 `echo` 可靠地写多行；`.gitignore` 排除虚拟环境和缓存。

**为什么分两次**：第一次是"依赖配置"，第二次是"学习产出"，一次逻辑改动一个提交。面试官看 `git log` 能看出我不是把一天的东西一股脑塞进去——这就是 W1 学的暂存区精确控制。

**真实结果**：三条提交——

```
d4e4fbf docs: 完成 W1 学习记录与实验数据
1bd368b chore: 锁定依赖版本并配置忽略规则
360dac3 chore: 初始化学习仓库结构
```

**时间线说明**：上面三条提交完成时，本文还没写。随后我补写了这篇博客，并往 README 补录了飞书 JD 原文与实验结果、往周记补录了完整卡点清单——这些是之后独立的改动，不改写上面的历史。`blog/` 目录是这时才建的。

---

## 常见坑：那些"工具正常但前提不成立"的时刻

| 现象 | 根因 | 修法 |
|---|---|---|
| `cd: too many arguments` | `/d` 是 CMD 开关，bash 当第二个路径参数 | 用 `/d/Git_study_repo/...` |
| 两个 uv，版本对不上 | PATH 里旧版排前面，命中即停 | `which -a uv` 看优先级，统一到一个版本 |
| `git log` 报无提交 | 只 init 没 commit，前置条件不满足 | 先制造第一次提交 |
| `ps \| grep python` 无输出 | 默认 `ps` 只列 MSYS2 进程子树 | 用 `ps -W` 列 Windows 原生进程 |
| `git add` 的 LF/CRLF warning | `core.autocrlf=true`，工作区用 CRLF | 无害，文件已暂存，不用管 |
| `git push` 报 502 / Connection reset | 本地代理端口失效（64135→62622，动态分配） | `git -c http.proxy= -c https.proxy= push` |

最后一条值得单独讲：

```bash
git -c http.proxy= -c https.proxy= push
```

**做什么**：`git -c <key>=<value>` 是**单次命令级配置**，"这条命令执行时把配置项临时设成某值"；等号后空着表示显式设为空，git 就不走代理了。**为什么用 `-c` 不用 `git config --global`**：试错要用最小作用域，永久改会影响所有仓库。原理是 `-c` 的优先级高于环境变量，空值覆盖了那个坏掉的代理，git 直连 GitHub——通了。

---

## 小结

一周下来我没写一行框架代码，但手里有了一个能 clone、能跑、能查错、能回滚、有实验记录的仓库。回头看，W1 的命令看着杂，其实反复在练同一件事：**每一步我都知道自己想验证什么、实际结果是什么、和预期不符时该改哪一层**。

给你一个可迁移的判断标准——**学习顺序按能力依赖排（Python→RAG→Agent→微调），岗位顺序按交付风险排（能不能稳定上线、成本多少、出问题怎么查）**。JD 里那些"代码质量、日志规范、问题排查"不是套话，它们是实习生真正会被验收的东西。先跑通闭环，再学框架，不是慢，是让后面的每一步都有地方落。

下周（W2–3）我会用 Python + SQL 清洗这两份 JD 语料，产出技能频次分析和需求定义文档——那是"把模糊 JD 拆成可验收目标"的起点。
