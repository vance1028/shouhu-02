# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

只要台账里有一份还没结案的档案，读救护台账就崩，帮我修掉。

一份救护档案在收容时只有基本信息；随着这只动物的去向定下来，才会长出两个半区之一：放归半区（去了哪个网格、有没有戴环、谁放的）或剖检半区（哪天做的、结论是什么、谁做的）。在治的档案两个半区都没有，转运走的也一样。现在的表现（演示数据 5 份档案：R-001 在治、R-002 已放归戴环、R-003 死亡、R-004 已放归未戴环、R-005 已转运）：

1. GET /api/patients/R-001：panic，runtime error: invalid memory address or nil pointer dereference，HTTP 层兜成 500；应该返回一行 outcome_day 0、没有放归网格、没有环号、没有剖检结论的台账；
2. GET /api/report/ledger 同样崩，因为它从第一行 R-001 就开始读；
3. R-005（已转运）也崩——它结案了，但两个半区一个都没有；
4. R-003（死亡）也崩——它有剖检半区，但没有放归半区；
5. GET /api/report/overview、/api/report/room、/api/report/watchlist 全都崩，因为它们都要先把台账过一遍；
6. 已放归的两份反而正常：R-002 读出第 19 天放归 G-06、环号 B-0142；R-004 读出第 26 天放归 G-04、没有环号；
7. 收容一只新的动物：POST /api/patients 建档成功，紧接着读它就崩；
8. 库里的数据没问题：直接从仓储读 R-001，Release 与 Necropsy 都是 nil，这是对的；读 R-002 能拿到完整的放归半区；写回去再读也不串；
9. 命令行 shouhu ledger / overview / watchlist 都以 panic 退出（退出码 2）；shouhu rings 反而正常——唯一戴环的那只确实有放归半区；cells / placements / species / cameras / sightings / threats / sweep / walk 都正常。

复现：GET /api/patients/R-001，或者调 rescue.Of("R-001")。

期望行为：
- 在治的档案读出来：outcome_day 0、outcome_cell_id / ring_no / cause / warden 全为空、days_in_care 按今天算（R-001 第 21 天收容、今天第 30 天，所以是 9 天）；
- 已放归的读出放归日、放归网格、环号（没戴环就为空）与放归人；
- 死亡的读出剖检日与结论，放归网格与环号为空；
- 转运走的两个半区都没有，各列为空、days_in_care 按今天算（R-005 是 3 天）；
- 整本台账、环志清单、汇总与重点物种清单都要能读出来，一份也不许崩；
- 新收容的档案立刻可读；
- 已放归两份档案现有的读数一个字都不许变。

仓库里已有覆盖这个行为的测试。修完请保证 go test ./... 全绿。

## 含 Bug 版本

- 仓库：vance1028/shouhu-02
- 仓库地址：https://github.com/vance1028/shouhu-02.git
- parent SHA：bbf71c1c726d78bca4f855b03f93fd6c2c7217f8

## 复现步骤

```bash
git clone -- https://github.com/vance1028/shouhu-02.git bug-repro
cd bug-repro
git checkout --detach bbf71c1c726d78bca4f855b03f93fd6c2c7217f8
go test ./internal/rescue/ -run TestLedgerOptional -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/rescue/ -run TestLedgerOptional -count=1 -v
=== RUN   TestLedgerOptionalOfAFileThatIsStillOpen
--- FAIL: TestLedgerOptionalOfAFileThatIsStillOpen (0.00s)
panic: runtime error: invalid memory address or nil pointer dereference [recovered]
	panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x1 addr=0x0 pc=0x50eb76]

goroutine 6 [running]:
testing.tRunner.func1.2({0x52d9e0, 0x655720})
	/usr/local/go/src/testing/testing.go:1631 +0x24a
testing.tRunner.func1()
	/usr/local/go/src/testing/testing.go:1634 +0x377
panic({0x52d9e0?, 0x655720?})
	/usr/local/go/src/runtime/panic.go:770 +0x132
shouhu/internal/rescue.(*Service).lineOf(0xc000068058, 0xc000128460)
	/app/internal/rescue/rescue.go:206 +0x236
shouhu/internal/rescue.(*Service).Of(0xc000068058, {0x5507b2?, 0x4cc7cd?})
	/app/internal/rescue/rescue.go:233 +0xb2
shouhu/internal/rescue_test.TestLedgerOptionalOfAFileThatIsStillOpen(0xc00012e4e0)
	/app/internal/rescue/optional_behavior_test.go:27 +0x65
testing.tRunner(0xc00012e4e0, 0x55dc60)
	/usr/local/go/src/testing/testing.go:1689 +0xfb
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390
FAIL	shouhu/internal/rescue	0.003s
FAIL

```

stderr：

```text
warning: internal/rescue/optional_behavior_test.go has type 100755, expected 100644
warning: internal/rescue/optional_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/rescue/ -run TestLedgerOptional -count=1 -v
=== RUN   TestLedgerOptionalOfAFileThatIsStillOpen
--- FAIL: TestLedgerOptionalOfAFileThatIsStillOpen (0.00s)
panic: runtime error: invalid memory address or nil pointer dereference [recovered]
	panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x1 addr=0x0 pc=0x115ffc]

goroutine 21 [running]:
testing.tRunner.func1.2({0x137920, 0x263800})
	/usr/local/go/src/testing/testing.go:1631 +0x1c4
testing.tRunner.func1()
	/usr/local/go/src/testing/testing.go:1634 +0x33c
panic({0x137920?, 0x263800?})
	/usr/local/go/src/runtime/panic.go:770 +0x124
shouhu/internal/rescue.(*Service).lineOf(0x40000b6050, 0x40000e0460)
	/app/internal/rescue/rescue.go:206 +0x1ac
shouhu/internal/rescue.(*Service).Of(0x40000b6050, {0x15a6da?, 0x255420?})
	/app/internal/rescue/rescue.go:233 +0x90
shouhu/internal/rescue_test.TestLedgerOptionalOfAFileThatIsStillOpen(0x40000e84e0)
	/app/internal/rescue/optional_behavior_test.go:27 +0x54
testing.tRunner(0x40000e84e0, 0x167ba8)
	/usr/local/go/src/testing/testing.go:1689 +0xec
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x318
FAIL	shouhu/internal/rescue	0.076s
FAIL

```

stderr：

```text
warning: internal/rescue/optional_behavior_test.go has type 100755, expected 100644
warning: internal/rescue/optional_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/rescue/ -run TestLedgerOptional -count=1 -v
2. 全量回归通过：go test ./... -count=1（本仓库全量可跑，未做范围收敛）
3. go build ./...、go vet ./... 与 go test ./... 均通过
4. 仓库自带的 Dockerfile 仍可 docker build --target runtime 成功并 docker run <image> overview 起来
5. 断言的是公开行为：R-001 读出 outcome_day 0 / 四列为空 / 9 天并打印为「R-001 马麝 在治 已治9天」、R-002 读出第 19 天 / G-06 / B-0142 / 护林员甲 / 7 天并打印为「R-002 岩羊 已放归 第19天放归 G-06」、R-003 读出第 17 天 / 失血 / 放归列为空 / 2 天、R-005 四列全空且 3 天、整本台账 5 行逐行对上、六份全开的台账无一带结局、放归与剖检各自写入后另一半仍为空、环志清单只有 B-0142、汇总为 5/1/2/1/1/1/23 天/放归率 50%，以及六条拒绝路径的错误码
6. 不得通过修改或跳过测试、放宽断言使结果变绿
7. 不得把两个半区改成值类型或在收容时就填上空壳来绕过：用例还断言在治与转运的档案在 JSON 里根本不渲染这两个字段（omitempty），internal/model 与 internal/store 的用例也断言它们是 nil
8. 不得用 recover 兜住 panic 冒充修复：要求的是一开始就不解引用空指针
