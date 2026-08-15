# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

策略要求 context.token 的 Present=true 时，请求中 token 键存在但值为空字符串却没有命中 deny 规则。空值和缺失键在这里必须可区分。请修复 presence 匹配，同时保持 Equals、OneOf、前后缀和 pattern 条件的既有行为，并保证全量测试通过。

## 含 Bug 版本

- 仓库：zhanglei10281852-gif/gogo-37
- 仓库地址：https://github.com/zhanglei10281852-gif/gogo-37.git
- parent SHA：2b830ee6e73c06b0de282a8961fb3c969c6a0f5e

## 复现步骤

```bash
git clone -- https://github.com/zhanglei10281852-gif/gogo-37.git bug-repro
cd bug-repro
git checkout --detach 2b830ee6e73c06b0de282a8961fb3c969c6a0f5e
go test ./policy -run "^TestContextPresentMatchesEmptyValue$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./policy -run "^TestContextPresentMatchesEmptyValue$" -count=1 -v
=== RUN   TestContextPresentMatchesEmptyValue
    policy_test.go:449: decision = "allow", want deny for present empty context value
--- FAIL: TestContextPresentMatchesEmptyValue (0.00s)
FAIL
FAIL	agentguard/policy	0.003s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./policy -run "^TestContextPresentMatchesEmptyValue$" -count=1 -v
=== RUN   TestContextPresentMatchesEmptyValue
    policy_test.go:449: decision = "allow", want deny for present empty context value
--- FAIL: TestContextPresentMatchesEmptyValue (0.04s)
FAIL
FAIL	agentguard/policy	0.176s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

存在且为空的 map 值满足 Present=true；缺失键不满足；其他字符串条件不回归；双架构定向/全量/build/vet 通过。
