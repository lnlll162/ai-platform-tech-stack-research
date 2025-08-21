# TypeScript 技术栈完整指南

## 文档概述

### 技术定位
TypeScript 是 JavaScript 的超集，为 JavaScript 添加了静态类型检查、面向对象编程特性和现代语言功能。在 AI 助手平台项目中，TypeScript 作为核心开发语言，提供类型安全、更好的开发体验和代码可维护性。

### 版本选择
- **推荐版本**: TypeScript 5.x
- **核心特性**: 静态类型检查、装饰器、泛型、模块系统
- **兼容性**: Node.js 16+、现代浏览器、主流框架支持

### 学习目标
- 掌握 TypeScript 类型系统核心概念
- 理解面向对象编程和设计模式
- 熟练使用高级类型和泛型
- 掌握工程化配置和最佳实践

---

## 核心类型系统

### 基础类型

#### 基本数据类型
```typescript
// 数字类型
let age: number = 25;
let price: number = 99.99;

// 字符串类型
let name: string = "John Doe";
let message: string = `Hello, ${name}!`;

// 布尔类型
let isActive: boolean = true;
let hasPermission: boolean = false;

// 数组类型
let numbers: number[] = [1, 2, 3, 4, 5];
let names: Array<string> = ["Alice", "Bob", "Charlie"];

// 元组类型
let coordinates: [number, number] = [10, 20];
let userInfo: [string, number, boolean] = ["John", 25, true];

// 枚举类型
enum UserRole {
  ADMIN = "admin",
  USER = "user",
  GUEST = "guest"
}

let role: UserRole = UserRole.ADMIN;
```

#### 特殊类型
```typescript
// 联合类型
let status: "loading" | "success" | "error" = "loading";
let id: string | number = "user123";

// 交叉类型
interface User {
  id: string;
  name: string;
}

interface Profile {
  email: string;
  avatar: string;
}

type UserProfile = User & Profile;

// 字面量类型
let direction: "north" | "south" | "east" | "west" = "north";
let size: 8 | 16 | 32 | 64 = 32;
```

### 高级类型

#### 泛型
```typescript
// 基础泛型
function identity<T>(arg: T): T {
  return arg;
}

let result = identity<string>("Hello");
let numberResult = identity(42); // 类型推断

// 泛型接口
interface Container<T> {
  value: T;
  getValue(): T;
}

class NumberContainer implements Container<number> {
  constructor(public value: number) {}
  
  getValue(): number {
    return this.value;
  }
}

// 泛型约束
interface Lengthwise {
  length: number;
}

function logLength<T extends Lengthwise>(arg: T): T {
  console.log(arg.length);
  return arg;
}

logLength("Hello");     // 字符串有 length 属性
logLength([1, 2, 3]);  // 数组有 length 属性
```

#### 条件类型
```typescript
// 基础条件类型
type NonNullable<T> = T extends null | undefined ? never : T;

type User = {
  id: string;
  name: string | null;
  email: string | undefined;
};

type RequiredUser = {
  id: NonNullable<User["id"]>;
  name: NonNullable<User["name"]>;
  email: NonNullable<User["email"]>;
};

// 映射类型
type Readonly<T> = {
  readonly [P in keyof T]: T[P];
};

type Partial<T> = {
  [P in keyof T]?: T[P];
};

type Pick<T, K extends keyof T> = {
  [P in K]: T[P];
};

type Omit<T, K extends keyof T> = Pick<T, Exclude<keyof T, K>>;
```

---

## 面向对象编程

### 类和接口

#### 类定义
```typescript
// 基础类
class User {
  // 属性
  private id: string;
  protected name: string;
  public email: string;
  
  // 构造函数
  constructor(id: string, name: string, email: string) {
    this.id = id;
    this.name = name;
    this.email = email;
  }
  
  // 方法
  public getName(): string {
    return this.name;
  }
  
  protected updateName(newName: string): void {
    this.name = newName;
  }
  
  // 静态方法
  static createGuest(): User {
    return new User("guest", "Guest User", "guest@example.com");
  }
  
  // 访问器
  get userId(): string {
    return this.id;
  }
  
  set userName(value: string) {
    if (value.length > 0) {
      this.name = value;
    }
  }
}

// 继承
class AdminUser extends User {
  private permissions: string[];
  
  constructor(id: string, name: string, email: string, permissions: string[]) {
    super(id, name, email);
    this.permissions = permissions;
  }
  
  public hasPermission(permission: string): boolean {
    return this.permissions.includes(permission);
  }
  
  // 重写方法
  public getName(): string {
    return `Admin: ${super.getName()}`;
  }
}
```

#### 接口定义
```typescript
// 基础接口
interface UserService {
  getUser(id: string): Promise<User>;
  createUser(userData: CreateUserInput): Promise<User>;
  updateUser(id: string, userData: UpdateUserInput): Promise<User>;
  deleteUser(id: string): Promise<void>;
}

// 实现接口
class UserServiceImpl implements UserService {
  async getUser(id: string): Promise<User> {
    // 实现逻辑
    return {} as User;
  }
  
  async createUser(userData: CreateUserInput): Promise<User> {
    // 实现逻辑
    return {} as User;
  }
  
  async updateUser(id: string, userData: UpdateUserInput): Promise<User> {
    // 实现逻辑
    return {} as User;
  }
  
  async deleteUser(id: string): Promise<void> {
    // 实现逻辑
  }
}

// 函数接口
interface SearchFunction {
  (query: string, limit?: number): Promise<SearchResult[]>;
}

// 索引签名
interface StringArray {
  [index: number]: string;
  length: number;
}
```

### 设计模式

#### 单例模式
```typescript
class DatabaseConnection {
  private static instance: DatabaseConnection;
  private connection: any;
  
  private constructor() {
    this.connection = this.createConnection();
  }
  
  public static getInstance(): DatabaseConnection {
    if (!DatabaseConnection.instance) {
      DatabaseConnection.instance = new DatabaseConnection();
    }
    return DatabaseConnection.instance;
  }
  
  private createConnection() {
    // 创建数据库连接
    return {};
  }
  
  public query(sql: string): any {
    // 执行查询
    return {};
  }
}

// 使用单例
const db = DatabaseConnection.getInstance();
```

#### 工厂模式
```typescript
interface Agent {
  name: string;
  type: string;
  execute(task: string): Promise<string>;
}

class ChatAgent implements Agent {
  constructor(public name: string) {}
  
  get type(): string {
    return "chat";
  }
  
  async execute(task: string): Promise<string> {
    return `Chat agent ${this.name} processing: ${task}`;
  }
}

class CodingAgent implements Agent {
  constructor(public name: string) {}
  
  get type(): string {
    return "coding";
  }
  
  async execute(task: string): Promise<string> {
    return `Coding agent ${this.name} processing: ${task}`;
  }
}

class AgentFactory {
  static createAgent(type: string, name: string): Agent {
    switch (type) {
      case "chat":
        return new ChatAgent(name);
      case "coding":
        return new CodingAgent(name);
      default:
        throw new Error(`Unknown agent type: ${type}`);
    }
  }
}

// 使用工厂
const chatAgent = AgentFactory.createAgent("chat", "Alice");
const codingAgent = AgentFactory.createAgent("coding", "Bob");
```

---

## 函数式编程

### 高阶函数

#### 函数组合
```typescript
// 函数类型定义
type Function<T, R> = (arg: T) => R;

// 函数组合
function compose<T, U, V>(f: Function<U, V>, g: Function<T, U>): Function<T, V> {
  return (x: T) => f(g(x));
}

// 使用示例
const addOne = (x: number): number => x + 1;
const multiplyByTwo = (x: number): number => x * 2;
const addOneThenMultiply = compose(multiplyByTwo, addOne);

console.log(addOneThenMultiply(5)); // 12

// 管道操作
function pipe<T>(...functions: Function<any, any>[]): Function<T, any> {
  return (value: T) => functions.reduce((acc, fn) => fn(acc), value);
}

const processNumber = pipe(
  addOne,
  multiplyByTwo,
  (x: number) => x.toString()
);

console.log(processNumber(5)); // "12"
```

#### 柯里化
```typescript
// 柯里化函数
function curry<T, U, V>(fn: (x: T, y: U) => V): (x: T) => (y: U) => V {
  return (x: T) => (y: U) => fn(x, y);
}

// 使用示例
const add = (x: number, y: number): number => x + y;
const curriedAdd = curry(add);
const addFive = curriedAdd(5);

console.log(addFive(3)); // 8

// 部分应用
function partial<T, U, V>(fn: (x: T, y: U) => V, x: T): (y: U) => V {
  return (y: U) => fn(x, y);
}

const addTen = partial(add, 10);
console.log(addTen(5)); // 15
```

### 不可变数据

#### 不可变更新
```typescript
// 对象不可变更新
interface User {
  id: string;
  name: string;
  profile: {
    email: string;
    avatar: string;
  };
}

const user: User = {
  id: "1",
  name: "John",
  profile: {
    email: "john@example.com",
    avatar: "avatar.jpg"
  }
};

// 更新用户信息
const updatedUser: User = {
  ...user,
  name: "Jane",
  profile: {
    ...user.profile,
    email: "jane@example.com"
  }
};

// 数组不可变更新
const users: User[] = [
  { id: "1", name: "Alice", profile: { email: "alice@example.com", avatar: "" } },
  { id: "2", name: "Bob", profile: { email: "bob@example.com", avatar: "" } }
];

// 添加用户
const newUsers = [...users, {
  id: "3",
  name: "Charlie",
  profile: { email: "charlie@example.com", avatar: "" }
}];

// 更新用户
const updatedUsers = users.map(user =>
  user.id === "1"
    ? { ...user, name: "Alice Updated" }
    : user
);

// 删除用户
const filteredUsers = users.filter(user => user.id !== "1");
```

---

## 异步编程

### Promise 和 Async/Await

#### Promise 基础
```typescript
// 创建 Promise
function fetchUser(id: string): Promise<User> {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (id === "1") {
        resolve({ id, name: "John", profile: { email: "", avatar: "" } });
      } else {
        reject(new Error("User not found"));
      }
    }, 1000);
  });
}

// 使用 Promise
fetchUser("1")
  .then(user => console.log("User:", user))
  .catch(error => console.error("Error:", error));

// Promise 链
fetchUser("1")
  .then(user => fetchUserProfile(user.id))
  .then(profile => console.log("Profile:", profile))
  .catch(error => console.error("Error:", error));
```

#### Async/Await
```typescript
// 异步函数
async function getUserWithProfile(id: string): Promise<UserWithProfile> {
  try {
    const user = await fetchUser(id);
    const profile = await fetchUserProfile(user.id);
    
    return {
      ...user,
      profile
    };
  } catch (error) {
    console.error("Failed to fetch user:", error);
    throw error;
  }
}

// 并行执行
async function fetchMultipleUsers(ids: string[]): Promise<User[]> {
  const promises = ids.map(id => fetchUser(id));
  return Promise.all(promises);
}

// 错误处理
async function safeFetchUser(id: string): Promise<User | null> {
  try {
    return await fetchUser(id);
  } catch (error) {
    console.error(`Failed to fetch user ${id}:`, error);
    return null;
  }
}
```

### 错误处理

#### 自定义错误类型
```typescript
// 基础错误类
class AppError extends Error {
  constructor(
    message: string,
    public statusCode: number = 500,
    public isOperational: boolean = true
  ) {
    super(message);
    this.name = this.constructor.name;
    
    Error.captureStackTrace(this, this.constructor);
  }
}

// 特定错误类型
class ValidationError extends AppError {
  constructor(message: string) {
    super(message, 400, true);
  }
}

class NotFoundError extends AppError {
  constructor(resource: string) {
    super(`${resource} not found`, 404, true);
  }
}

// 错误处理函数
function handleError(error: Error): void {
  if (error instanceof AppError) {
    console.error(`[${error.statusCode}] ${error.message}`);
  } else {
    console.error("Unexpected error:", error);
  }
}
```

---

## 工程化配置

### TypeScript 配置

#### tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "allowJs": true,
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "baseUrl": "./src",
    "paths": {
      "@/*": ["*"],
      "@/components/*": ["components/*"],
      "@/lib/*": ["lib/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

#### 路径映射
```typescript
// 使用路径映射
import { UserService } from '@/services/UserService';
import { User } from '@/types/User';
import { utils } from '@/lib/utils';

// 而不是
import { UserService } from '../../../services/UserService';
import { User } from '../../../types/User';
import { utils } from '../../../lib/utils';
```

### 代码质量工具

#### ESLint 配置
```json
{
  "extends": [
    "@typescript-eslint/recommended",
    "@typescript-eslint/recommended-requiring-type-checking"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": 2020,
    "sourceType": "module",
    "project": "./tsconfig.json"
  },
  "plugins": ["@typescript-eslint"],
  "rules": {
    "@typescript-eslint/no-unused-vars": "error",
    "@typescript-eslint/explicit-function-return-type": "warn",
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/prefer-const": "error"
  }
}
```

#### Prettier 配置
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false
}
```

---

## 学习路径规划

### 基础阶段 (1-2周)

#### 第1周：TypeScript 基础
**学习内容**
- 基础类型和变量声明
- 函数和接口定义
- 类和继承基础
- 模块系统使用

**实践项目**
- 创建简单的类型定义
- 实现基础的类和接口
- 使用模块组织代码

#### 第2周：高级类型
**学习内容**
- 联合类型和交叉类型
- 泛型基础使用
- 类型别名和接口
- 类型断言和守卫

**实践项目**
- 设计复杂的数据类型
- 实现泛型函数和类
- 使用类型守卫优化代码

### 进阶阶段 (3-4周)

#### 第3周：面向对象编程
**学习内容**
- 设计模式实现
- 抽象类和接口
- 装饰器和元数据
- 错误处理机制

**实践项目**
- 实现常见设计模式
- 创建可扩展的类层次
- 建立错误处理体系

#### 第4周：函数式编程
**学习内容**
- 高阶函数和闭包
- 函数组合和柯里化
- 不可变数据处理
- 异步编程模式

**实践项目**
- 实现函数式工具库
- 创建不可变数据结构
- 优化异步代码

---

## 常见问题与解决方案

### 类型问题

#### 问题：类型推断不准确
**原因分析**
- 类型注解不完整
- 泛型约束不当
- 联合类型过于宽泛

**解决方案**
- 明确类型注解
- 优化泛型约束
- 使用类型守卫缩小类型范围

#### 问题：第三方库类型缺失
**原因分析**
- 库没有提供类型定义
- 类型定义版本不匹配
- 类型定义质量差

**解决方案**
- 安装 @types 包
- 创建自定义类型定义
- 使用类型断言

### 性能问题

#### 问题：编译速度慢
**原因分析**
- 项目规模过大
- 类型检查过于严格
- 配置不当

**解决方案**
- 启用增量编译
- 调整类型检查策略
- 使用项目引用

---

## 学习资源推荐

### 官方资源
- **TypeScript 官方文档**: https://www.typescriptlang.org/docs
- **TypeScript 博客**: https://devblogs.microsoft.com/typescript
- **GitHub 仓库**: https://github.com/microsoft/TypeScript

### 社区资源
- **TypeScript 社区**: https://www.typescriptlang.org/community
- **Stack Overflow**: TypeScript 相关问题
- **Reddit**: r/typescript 社区

### 实践项目
- **TypeScript 示例**: https://github.com/microsoft/TypeScript-Node-Starter
- **全栈应用模板**: https://github.com/vercel/nextjs-starter
- **类型定义库**: https://github.com/DefinitelyTyped/DefinitelyTyped

---

## 总结

TypeScript 作为现代 JavaScript 开发的核心工具，为 AI 助手平台提供了强大的类型安全和开发体验。通过掌握类型系统、面向对象编程、函数式编程等核心概念，开发者可以构建出高质量、可维护的代码。

### 关键成功因素
1. **类型安全**: 充分利用类型系统提高代码质量
2. **设计模式**: 合理使用设计模式解决复杂问题
3. **工程化**: 建立完善的开发工具链和规范
4. **持续学习**: 关注语言特性和最佳实践

### 后续发展方向
- **装饰器**: 利用装饰器实现元编程
- **类型体操**: 掌握高级类型操作技巧
- **性能优化**: 优化编译和运行时性能
- **工具集成**: 深度集成开发工具链

---

*文档版本: 1.0*
*最后更新: 2025.8.21*
*维护者: ln*
