## W1 Day1 - 环境搭建
- 完成：git init、uv 0.11.29、requests、第一次提交、reset 回滚练习

## 本周目标
完成 W1：环境闭环、Git 三棵树、HTTP 与排错基础；锁定目标岗位。

## 实验结果
详见 [EXPERIMENTS.md](../EXPERIMENTS.md)：三组对照——虚拟环境隔离（项目 A 2.34.2 / 项目 B 2.28.0）、HTTP 状态码（200 与 404，404 属 4xx 请求方错误）、公开 API 调用（GitHub API 返回 200 / 404，响应类型 application/json）。

## 卡点与解决
1. PATH 里两个 uv 冲突（winget 0.13.13 与 .local/bin 0.11.29）：`which -a uv` 查优先级，卸载 winget 版统一到 0.11.29。
2. `git log` 报无提交：`fatal: does not have any commits yet` 是前置条件不满足，先制造第一次提交。
3. `cd /d D:\...` 报 `too many arguments`：`/d` 是 CMD 开关，bash 里改用 `/d/Git_study_repo/...`。
4. `ps | grep -i python` 无输出：默认 `ps` 只列 MSYS2 进程子树，用 `ps -W` 才能看到 Windows 原生进程。
5. `git add` 的 LF/CRLF warning：`core.autocrlf=true` 所致，无害。
6. `git push` 报 502 / Connection reset：代理端口动态变化失效，用 `git -c http.proxy= -c https.proxy= push` 单次绕过代理。

## 下周计划（W2–3）
Python + SQL 数据底座：清洗两份 JD 语料，产出技能频次分析与需求定义文档。
