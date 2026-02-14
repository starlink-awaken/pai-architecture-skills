# TLA-Protocol Workflow

使用TLA+验证协议状态机的工作流。

## 触发条件

- 协议设计
- 状态机验证
- 并发逻辑验证
- Protocol状态转换验证

## 工作流步骤

### Step 1: 理解协议

```
1.1 识别状态
    - 列出所有状态
    - 例如: idle, R, A, B, C, D, H

1.2 识别转换
    - 每个状态的可能转换
    - 触发条件

1.3 识别不变量
    - 必须始终为真的条件
    - 例如: 不会死锁、不会卡在某个状态
```

### Step 2: 编写TLA+ Spec

```tla
------------------------- MODULE Protocol -------------------------
EXTENDS Naturals, Sequences

VARIABLE
    \* @type: Str;
    protocol_state,
    \* @type: Set(Str);
    history

\* 状态集合
ProtocolStates == {"idle", "R", "A", "B", "C", "D", "H"}

\* 初始化
Init ==
    protocol_state = "idle" /\ history = {}

\* 协议转换规则
ProtocolNext ==
    \/ /\ protocol_state = "idle"
       /\ protocol_state' = "R"
    \/ /\ protocol_state = "R"
       /\ protocol_state' \in {"A", "B", "idle"}
    \/ /\ protocol_state = "A"
       /\ protocol_state' \in {"C", "idle"}
    \/ /\ protocol_state = "B"
       /\ protocol_state' \in {"C", "idle"}
    \/ /\ protocol_state = "C"
       /\ protocol_state' \in {"D", "idle"}
    \/ /\ protocol_state = "D"
       /\ protocol_state' = "idle"
    \/ /\ protocol_state = "H"
       /\ protocol_state' = "idle"

\* 完整规格
Spec == Init /\ [][ProtocolNext]_<<protocol_state, history>>

\* 类型不变量
TypeOK ==
    protocol_state \in ProtocolStates

\* 活性: 最终会到达idle
Liveness ==
    protocol_state = "idle" ~> (protocol_state = "idle" /\ Cardinality(history) > 1)

==================================================================
```

### Step 3: Model Check

```
使用TLC Model Checker:
1. 导入Spec
2. 配置:
   - STATE: ProtocolStates
   - ACTIONS: ProtocolNext
3. 运行时检查:
   - TypeOK
   - Liveness
4. 分析错误（如果有）
```

### Step 4: 修复问题

```
如果发现问题:
1. 分析错误trace
2. 理解问题根源
3. 修改Spec
4. 重新Model Check
5. 迭代直到通过
```

### Step 5: 生成报告

```
输出: TLA+验证报告
    - Spec代码
    - 验证配置
    - 验证结果
    - 发现的问题(如有)
```

## 输出格式

```markdown
# TLA+ 验证报告: Protocol状态机

## 1. 验证目标
- 不变式: TypeOK
- 活性: Liveness

## 2. 模型参数
- 状态数: 7
- 深度: 10

## 3. 验证结果
| 检查项 | 结果 | 说明 |
|--------|------|------|
| TypeOK | ✅ 通过 | 所有状态有效 |
| Liveness | ✅ 通过 | 不会死锁 |

## 4. Spec代码

\`\`\`tla
[代码]
\`\`\`

## 5. 结论
Protocol状态机设计正确，无死锁风险。
```
