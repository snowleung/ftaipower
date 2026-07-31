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

将专家包目录放到专家目录下：

```
/Users/hans/.workbuddy/plugins/marketplaces/my-experts/plugins/cosmetic-safety-expert/
```

然后运行注册命令使其可见：

```bash
python3 scripts/register_expert.py <expert-dir>
```

## 打包分享

```bash
zip -r cosmetic-safety-expert.zip cosmetic-safety-expert/
```
