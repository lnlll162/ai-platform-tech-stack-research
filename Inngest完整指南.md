# Inngest 完整指南

## 目录
1. [什么是 Inngest](#1-什么是-inngest)
2. [核心概念和特性](#2-核心概念和特性)
3. [安装和配置](#3-安装和配置)
4. [基础使用方法](#4-基础使用方法)
5. [高级功能](#5-高级功能)
6. [架构和部署](#6-架构和部署)
7. [最佳实践](#7-最佳实践)
8. [常见用例](#8-常见用例)
9. [故障排除](#9-故障排除)
10. [总结](#10-总结)

---

## 1. 什么是 Inngest

Inngest 是一个现代化的**工作流编排和任务调度平台**，专门为开发者设计，用于处理复杂的异步任务、定时作业和事件驱动的业务流程。

### 主要特点：
- 事件驱动架构
- 函数式工作流定义
- 强大的步骤管理
- 优秀的开发体验
- 企业级可靠性

---

## 2. 核心概念和特性

### 2.1 事件驱动架构
- 基于事件触发工作流执行
- 支持多种事件源（HTTP webhooks、定时器、数据库变更等）
- 事件持久化存储，确保可靠性

### 2.2 函数式工作流定义
```typescript
import { inngest } from "./client";

export const processOrder = inngest.createFunction(
  { name: "Process Order" },
  { event: "order/created" },
  async ({ event, step }) => {
    // 步骤1：验证订单
    const validatedOrder = await step.run("validate-order", () => 
      validateOrder(event.data.orderId)
    );
    
    // 步骤2：处理支付
    const payment = await step.run("process-payment", () => 
      processPayment(validatedOrder)
    );
    
    // 步骤3：发送确认邮件
    await step.run("send-confirmation", () => 
      sendConfirmationEmail(validatedOrder, payment)
    );
  }
);
```

### 2.3 强大的步骤管理
- **步骤重试**：自动重试失败的步骤
- **步骤回滚**：支持工作流回滚到特定步骤
- **步骤并行化**：可以并行执行多个步骤
- **步骤依赖**：定义步骤间的依赖关系

### 2.4 开发体验优化
- **本地开发**：支持本地开发和测试
- **类型安全**：完整的 TypeScript 支持
- **调试工具**：内置的可视化调试界面
- **版本控制**：工作流版本管理和部署

---

## 3. 安装和配置

### 3.1 安装依赖
```bash
npm install inngest
# 或者
yarn add inngest
# 或者
pnpm add inngest
```

### 3.2 环境变量配置
```bash
# .env.local
INNGEST_EVENT_KEY=your_event_key_here
INNGEST_SIGNING_KEY=your_signing_key_here
INNGEST_DEV_SERVER_URL=http://localhost:8288
```

### 3.3 创建 Inngest 客户端
```typescript
// lib/inngest.ts
import { Inngest } from "inngest";

export const inngest = new Inngest({ 
  name: "My Application",
  signingKey: process.env.INNGEST_SIGNING_KEY 
});
```

---

## 4. 基础使用方法

### 4.1 定义函数
```typescript
// functions/send-welcome-email.ts
import { inngest } from "../lib/inngest";

export const sendWelcomeEmail = inngest.createFunction(
  { 
    name: "Send Welcome Email",
    id: "send-welcome-email" 
  },
  { 
    event: "user/signed-up" 
  },
  async ({ event, step }) => {
    console.log(`用户注册: ${event.data.email}`);
    
    // 发送欢迎邮件
    const emailResult = await step.run("send-email", async () => {
      return await sendEmail({
        to: event.data.email,
        subject: "欢迎加入我们！",
        body: "感谢您的注册..."
      });
    });
    
    console.log("邮件发送结果:", emailResult);
    return emailResult;
  }
);
```

### 4.2 创建 API 端点
```typescript
// pages/api/inngest/[[...path]].ts (Next.js)
import { serve } from "inngest/next";
import { inngest } from "../../../lib/inngest";
import { sendWelcomeEmail } from "../../../functions/send-welcome-email";

export default serve(inngest, [sendWelcomeEmail]);
```

### 4.3 触发事件
```typescript
// 在你的应用代码中触发事件
import { inngest } from "../lib/inngest";

export async function handleUserSignup(userData: any) {
  // 保存用户到数据库
  const user = await saveUserToDatabase(userData);
  
  // 触发 Inngest 事件
  await inngest.send({
    name: "user/signed-up",
    data: {
      userId: user.id,
      email: user.email,
      signupDate: new Date().toISOString()
    }
  });
}
```

---

## 5. 高级功能

### 5.1 定时任务
```typescript
// functions/daily-report.ts
export const dailyReport = inngest.createFunction(
  { name: "Daily Report" },
  { 
    cron: "0 9 * * *" // 每天早上9点执行
  },
  async ({ step }) => {
    const report = await step.run("generate-report", async () => {
      return await generateDailyReport();
    });
    
    await step.run("send-report", async () => {
      return await sendReport(report);
    });
  }
);
```

### 5.2 多步骤工作流
```typescript
// functions/order-processing.ts
export const processOrder = inngest.createFunction(
  { name: "Process Order" },
  { event: "order/created" },
  async ({ event, step }) => {
    const orderId = event.data.orderId;
    
    // 步骤1：验证订单
    const validatedOrder = await step.run("validate-order", async () => {
      return await validateOrder(orderId);
    });
    
    // 步骤2：检查库存
    const inventoryCheck = await step.run("check-inventory", async () => {
      return await checkInventory(validatedOrder.items);
    });
    
    if (!inventoryCheck.available) {
      // 步骤3a：处理库存不足
      await step.run("handle-out-of-stock", async () => {
        return await handleOutOfStock(validatedOrder);
      });
      return { status: "out_of_stock" };
    }
    
    // 步骤3b：处理支付
    const payment = await step.run("process-payment", async () => {
      return await processPayment(validatedOrder);
    });
    
    // 步骤4：安排发货
    const shipping = await step.run("arrange-shipping", async () => {
      return await arrangeShipping(validatedOrder);
    });
    
    // 步骤5：发送确认
    await step.run("send-confirmation", async () => {
      return await sendOrderConfirmation(validatedOrder, payment, shipping);
    });
    
    return { 
      status: "completed", 
      orderId, 
      paymentId: payment.id, 
      trackingNumber: shipping.trackingNumber 
    };
  }
);
```

### 5.3 条件执行和错误处理
```typescript
// functions/smart-notification.ts
export const smartNotification = inngest.createFunction(
  { name: "Smart Notification" },
  { event: "notification/triggered" },
  async ({ event, step }) => {
    const { userId, type, priority } = event.data;
    
    try {
      // 根据优先级选择通知方式
      if (priority === "high") {
        // 高优先级：短信 + 邮件 + 推送
        await step.run("send-sms", async () => {
          return await sendSMS(userId, event.data.message);
        });
        
        await step.run("send-email", async () => {
          return await sendEmail(userId, event.data.message);
        });
        
        await step.run("send-push", async () => {
          return await sendPushNotification(userId, event.data.message);
        });
      } else {
        // 普通优先级：只发送邮件
        await step.run("send-email", async () => {
          return await sendEmail(userId, event.data.message);
        });
      }
      
      // 记录通知发送状态
      await step.run("log-notification", async () => {
        return await logNotificationStatus(userId, type, "sent");
      });
      
    } catch (error) {
      // 错误处理
      await step.run("handle-error", async () => {
        await logNotificationStatus(userId, type, "failed", error.message);
      });
      
      throw error; // 重新抛出错误，让 Inngest 处理重试
    }
  }
);
```

---

## 6. 架构和部署

### 6.1 分布式服务架构
Inngest 采用现代化的分布式架构：

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   你的应用      │    │   Inngest      │    │   数据库/存储   │
│   (前端/后端)   │◄──►│   云服务       │◄──►│   (PostgreSQL)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │
         │                       │
         ▼                       ▼
┌─────────────────┐    ┌─────────────────┐
│   Inngest      │    │   执行引擎      │
│   本地开发      │    │   (Workers)     │
│   服务器        │    └─────────────────┘
└─────────────────┘
```

### 6.2 混合部署模式
- **本地开发环境**：`inngest dev` 启动本地服务器
- **生产环境**：Inngest Cloud 或自托管
- **混合模式**：部分功能在云端，部分在本地

### 6.3 本地开发
```bash
# 安装 Inngest CLI
npm install -g inngest

# 启动本地开发服务器
inngest dev
```

### 6.4 生产环境部署
```bash
# 部署到 Inngest Cloud
inngest deploy

# 生产环境变量
INNGEST_EVENT_KEY=your_production_event_key
INNGEST_SIGNING_KEY=your_production_signing_key
```

### 6.5 容器化部署
```dockerfile
# Dockerfile 示例
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - INNGEST_EVENT_KEY=${INNGEST_EVENT_KEY}
      - INNGEST_SIGNING_KEY=${INNGEST_SIGNING_KEY}
```

---

## 7. 最佳实践

### 7.1 函数设计原则
1. **单一职责**：每个函数只做一件事
2. **幂等性**：函数可以安全地重复执行
3. **错误处理**：妥善处理各种错误情况
4. **超时设置**：为长时间运行的操作设置合理的超时

### 7.2 性能优化
1. **并行执行**：使用 `step.run` 并行执行独立步骤
2. **批量处理**：一次处理多个数据项
3. **缓存策略**：缓存频繁访问的数据

### 7.3 错误处理策略
```typescript
export const robustFunction = inngest.createFunction(
  { name: "Robust Function" },
  { event: "robust/trigger" },
  async ({ event, step }) => {
    try {
      const result = await step.run("main-operation", async () => {
        return await riskyOperation();
      });
      
      return result;
    } catch (error) {
      // 记录错误
      await step.run("log-error", async () => {
        await logError(error, event);
      });
      
      // 根据错误类型决定是否重试
      if (isRetryableError(error)) {
        throw error; // 让 Inngest 重试
      } else {
        // 不可重试的错误，标记为失败
        await step.run("mark-failed", async () => {
          await markAsFailed(event, error);
        });
      }
    }
  }
);
```

---

## 8. 常见用例

### 8.1 电商订单处理
```typescript
export const orderWorkflow = inngest.createFunction(
  { name: "Order Processing Workflow" },
  { event: "order/placed" },
  async ({ event, step }) => {
    // 库存检查 → 支付处理 → 发货安排 → 通知客户
  }
);
```

### 8.2 用户注册流程
```typescript
export const userOnboarding = inngest.createFunction(
  { name: "User Onboarding" },
  { event: "user/signed-up" },
  async ({ event, step }) => {
    // 欢迎邮件 → 账户验证 → 个性化设置 → 引导教程
  }
);
```

### 8.3 数据处理管道
```typescript
export const dataPipeline = inngest.createFunction(
  { name: "Data Processing Pipeline" },
  { event: "data/uploaded" },
  async ({ event, step }) => {
    // 数据清洗 → 转换 → 分析 → 报告生成
  }
);
```

### 8.4 通知系统
```typescript
export const notificationSystem = inngest.createFunction(
  { name: "Notification System" },
  { event: "notification/send" },
  async ({ event, step }) => {
    const { userId, type, message, channels } = event.data;
    
    // 根据用户偏好和通知类型选择渠道
    for (const channel of channels) {
      await step.run(`send-${channel}`, async () => {
        return await sendNotification(userId, type, message, channel);
      });
    }
  }
);
```

---

## 9. 故障排除

### 9.1 常见问题

#### 函数不执行
- 检查事件名称是否匹配
- 确认函数已正确注册
- 查看 Inngest 控制台日志

#### 步骤失败
- 检查错误日志
- 确认重试策略配置
- 验证外部服务连接

#### 性能问题
- 使用步骤并行化
- 优化数据库查询
- 实施缓存策略

### 9.2 调试技巧
```typescript
// 添加详细的日志记录
export const debugFunction = inngest.createFunction(
  { name: "Debug Function" },
  { event: "debug/trigger" },
  async ({ event, step }) => {
    console.log("事件数据:", JSON.stringify(event, null, 2));
    
    const result = await step.run("debug-step", async () => {
      console.log("步骤开始执行");
      const data = await someAsyncOperation();
      console.log("步骤执行结果:", data);
      return data;
    });
    
    console.log("函数执行完成:", result);
    return result;
  }
);
```

### 9.3 监控和告警
- 设置函数执行时间告警
- 监控失败率
- 跟踪关键业务指标

---

## 10. 总结

### 10.1 Inngest 的优势
1. **简单易用**：直观的 API 和优秀的开发体验
2. **功能强大**：支持复杂的工作流编排
3. **可靠性高**：自动重试、故障恢复、状态持久化
4. **可扩展性**：支持大规模部署和负载均衡
5. **类型安全**：完整的 TypeScript 支持

### 10.2 适用场景
- 需要可靠异步任务处理的应用
- 复杂业务流程编排的场景
- 事件驱动架构的系统
- 快速开发和部署的团队

### 10.3 与其他工具的比较

| 特性 | Inngest | Temporal | AWS Step Functions | Airflow |
|------|---------|-----------|-------------------|---------|
| 学习曲线 | 简单 | 中等 | 复杂 | 复杂 |
| 本地开发 | 优秀 | 良好 | 有限 | 良好 |
| 类型安全 | 完整 | 部分 | 有限 | 无 |
| 部署复杂度 | 低 | 中等 | 高 | 高 |

### 10.4 未来发展方向
- 更多的事件源集成
- 增强的可视化工作流编辑器
- 更丰富的监控和分析功能
- 更多的部署选项

---

## 附录

### A. 环境变量参考
```bash
INNGEST_EVENT_KEY          # 事件发送密钥
INNGEST_SIGNING_KEY        # 签名验证密钥
INNGEST_DEV_SERVER_URL     # 本地开发服务器URL
INNGEST_BASE_URL          # Inngest 服务基础URL
```

### B. 常用命令
```bash
inngest dev               # 启动本地开发服务器
inngest deploy            # 部署到生产环境
inngest list              # 列出所有函数
inngest logs              # 查看执行日志
```

### C. 相关资源
- [官方文档](https://www.inngest.com/docs)
- [GitHub 仓库](https://github.com/inngest/inngest)
- [社区论坛](https://community.inngest.com)
- [示例项目](https://github.com/inngest/inngest/tree/main/examples)

---

## 结语

Inngest 是一个强大的现代化工作流编排平台，它通过事件驱动的方式简化了复杂业务流程的管理。无论是简单的邮件发送还是复杂的订单处理流程，Inngest 都能提供可靠、可扩展的解决方案。

通过本指南，您应该能够：
- 理解 Inngest 的核心概念和架构
- 快速上手并开始使用 Inngest
- 构建复杂的工作流和业务流程
- 部署和维护生产环境的 Inngest 应用

---

*文档版本: 1.0*
*最后更新: 2025.8.21*
*维护者: ln*

