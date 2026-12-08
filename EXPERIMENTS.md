# 实验记录

| 实验 | 改动 | 结果 | 结论 |
|---|---|---|---|
| 虚拟环境隔离 | 项目B装 requests 2.28.0，项目A保持 2.34.2 | A=2.34.2, B=2.28.0 | 不同项目依赖版本互不干扰 |
| HTTP 状态码 | curl 请求 example.com 及不存在的路径 | 200 / 404 | 404 属 4xx，请求方错误 |
| 公开 API 调用 | curl 请求 api.github.com/repos/octocat/Hello-World 与不存在的端点 | 200 / 404，响应类型 application/json; charset=utf-8 | 公开 API 调通；响应头含 ETag / Cache-Control，与网页响应不同 |
