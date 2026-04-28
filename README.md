# luckin-coffee-order ☕

WorkBuddy Skill — 瑞幸咖啡自动化下单助手

通过浏览器自动化（Playwright）控制瑞幸网页端，完成选品 → 选店 → 加购物车 → 提交订单全流程，用户只需完成支付。

## 功能

- 🎯 **自然语言点单**：说"来杯冰美式"即可触发
- 📍 **自动选最近门店**：根据用户位置搜索并选择最近营业中的门店
- 🛒 **全自动流程**：搜索 → 配规格 → 加购 → 选店 → 提交，停在支付页
- 💰 **优惠券提醒**：主动检查并提示可用优惠
- 🔄 **异常兜底**：未登录/售罄/打烊等场景自动处理

## 触发词

```
帮我在瑞幸下单 | 瑞幸点单 | 点杯咖啡 | 来杯美式 | 来杯拿铁
luckin | 瑞幸咖啡 | 点杯瑞幸 | 帮我点瑞幸
```

## 依赖

- **Browser Automation MCP**（Playwright）：`@executeautomation/mcp-playwright`
- **瑞幸网页端登录态**：需提前登录 `app.luckincoffee.com`

## 安装

将 `luckin-coffee-order/` 目录复制到 WorkBuddy skills 目录：

```bash
cp -r luckin-coffee-order ~/.workbuddy/skills/
```

## 文件结构

```
luckin-coffee-order/
├── SKILL.md                                # 核心指令（触发词 + 流程 + 异常处理）
├── references/
│   ├── menu.md                             # 瑞幸热门菜单速查表
│   └── browser-automation-guide.md         # 网页端自动化操作指南
└── README.md
```

## 工作流程

```
用户："帮我在瑞幸点杯冰美式"
    ↓
Phase 1: 意图解析 → 冰美式 x1（大杯/冰/无糖）
    ↓
Phase 2: 门店选择 → 搜索最近门店 → "瑞幸咖啡（XX大厦店）"
    ↓
Phase 3: 浏览器自动化 → 打开瑞幸 → 搜索 → 配规格 → 加购 → 提交
    ↓
Phase 4: 停在支付页 → "订单已提交，请完成支付 🍃"
```

## License

MIT
