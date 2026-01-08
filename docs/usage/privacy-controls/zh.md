# 隐私控制

Claude-Mem 提供隐私控制功能，使您可以排除敏感内容的存储。

## `<private>` 标签

使用 `<private>` 标签包裹敏感信息：

```xml
<private>
这里的内容不会被 Claude-Mem 存储
API 密钥: sk-1234567890abcdef
</private>
```

## 工作原理

当 Claude-Mem 捕获工具使用观察时，会自动检测并移除 `<private>` 标签包裹的内容：

1. PostToolUse 钩子捕获工具输出
2. 检测 `<private>` 标签
3. 移除标签内的内容
4. 存储清理后的观察

## 使用场景

- API 密钥和令牌
- 密码和凭据
- 个人身份信息（PII）
- 敏感业务数据
- 临时测试数据

## 最佳实践

1. **主动使用**：养成包裹敏感信息的习惯
2. **早期使用**：在工具输出前使用标签
3. **嵌套支持**：标签可以嵌套使用
4. **验证**：通过 Web 查看器验证内容是否被正确过滤

## 示例

```xml
用户配置:
- 用户名: john_doe
- 邮箱: john@example.com
<private>
- 密码: super_secret_123
- API 密钥: sk-1234567890abcdef
</private>
```

存储的内容将不包含 `<private>` 标签内的信息。

## 下一步

- [上下文配置](/usage/context-configuration) - 自定义上下文注入
- [配置参考](/configuration) - 完整配置选项
