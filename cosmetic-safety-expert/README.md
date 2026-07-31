# Cosmetic Safety Expert

化妆品配方合规校验与安全评估专家，帮助审核配方表是否符合化妆品注册备案送检要求。

## 类型

Agent 型（单个 AI 专家）

## 功能

- **INCI 名称一致性**：同原料多行出现时 INCI 名称必须完全一致
- **INCI 格式规范**：大小写、空格、括号、连字符符合国际命名标准
- **中英文名称对应**：中文名称与 INCI 名称准确对应
- **成分百分比核算**：子组分合计是否等于 100%，实际含量计算是否正确
- **完整性检查**：序号连续性、必填列不缺失
- **10 项规则**，P0/P1/P2 三级优先级输出，给出送检判定

## 使用示例

- 帮我校验这份化妆品配方表是否合规
- 审核这份配方中的INCI名称和成分百分比是否正确
- 检查这份配方是否可以送检

## 头像

头像已自动生成在 `avatars/` 目录下。如需替换为自定义头像，要求：
- 格式：PNG（推荐）或 JPG
- 尺寸：512×512 px
- 大小：单张不超过 500KB

## 安装

在 WorkBuddy 对话中直接告诉 AI：

> 帮我安装 cosmetic-safety-expert 专家包，目录在 ftaipower/cosmetic-safety-expert/

AI 会自动完成初始化、校验和注册，无需手动敲命令。

如果是从 GitHub 获取：

> 从 https://github.com/snowleung/ftaipower clone 仓库，把里面的 cosmetic-safety-expert 注册为专家
