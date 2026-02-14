# Alloy-Relations Workflow

使用Alloy进行关系模型建模与验证的工作流。

## 触发条件

- 关系建模
- 约束验证
- 实例生成
- 反例发现

## 工作流步骤

### Step 1: 理解领域

```
1.1 识别实体
    - 系统中有哪些对象？
    - 例如: Role, Protocol, Memory

1.2 识别关系
    - 对象之间如何关联？
    - 关系类型: 1-1, 1-N, N-N

1.3 识别约束
    - 哪些条件必须满足？
    - 哪些条件必须避免？
```

### Step 2: 编写Alloy Model

```alloy
-- 模块: SharedBrain Roles
-- 验证目标: 角色交互约束

-- 基础签名
sig Role {
    name: one Name,
    state: lone State,
    activeIn: set Protocol
}

sig Protocol {
    participants: set Role,
    currentState: one State
}

sig State {}

sig Name {}

-- 约束事实
fact {
    -- 每个Protocol必须有至少一个参与者
    all p: Protocol | #p.participants > 0

    -- 活跃状态必须对应活跃协议
    all r: Role | r.activeIn != none
        implies some p: r.activeIn | p.currentState in r.state

    -- 角色不能同时参与冲突协议
    no r: Role | r.activeIn.protocolType = Conflict
}

-- 验证属性
assert NoDeadlock {
    all p: Protocol | eventually p.currentState = Done
}

check NoDeadlock for 5
```

### Step 3: 验证

```
使用Alloy Analyzer:
1. 导入Model
2. 执行check命令
3. 分析反例(如果有)
4. 调整约束
5. 迭代
```

### Step 4: 实例生成

```
使用run命令:
- 生成符合约束的实例
- 可视化关系网络
- 验证设计直觉
```

## 输出格式

```markdown
# Alloy 验证报告: [模型名称]

## 1. 验证目标
- 属性: [名称]
- 作用域: N

## 2. 签名定义
\`\`\`alloy
[代码]
\`\`\`

## 3. 约束事实
\`\`\`alloy
[代码]
\`\`\`

## 4. 验证结果
| 检查项 | 结果 | 反例 |
|--------|------|------|
| Property1 | ✅ 无反例 | - |
| Property2 | ⚠️ 有反例 | 见下文 |

## 5. 实例示例
\`\`\`alloy
[生成的实例]
\`\`\`

## 6. 结论
[验证结论]
```
