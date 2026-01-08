# Privacy Controls

Claude-Mem provides privacy control features that allow you to exclude sensitive content from storage.

## `<private>` Tag

Use the `<private>` tag to wrap sensitive information:

```xml
<private>
Content here will not be stored by Claude-Mem
API Key: sk-1234567890abcdef
</private>
```

## How It Works

When the Claude-Mem capture tool uses observations, it automatically detects and removes content wrapped in `<private>` tags:

1. PostToolUse hook captures tool output
2. Detects `<private>` tags
3. Removes content within the tags
4. Stores the cleaned observation

## Use Cases

- API keys and tokens
- Passwords and credentials
- Personally Identifiable Information (PII)
- Sensitive business data
- Temporary test data

## Best Practices

1. **Proactive Use**: Develop the habit of wrapping sensitive information
2. **Early Use**: Apply tags before tool output
3. **Nesting Support**: Tags can be nested
4. **Verification**: Verify content is properly filtered through the Web viewer

## Example

```xml
User Configuration:
- Username: john_doe
- Email: john@example.com
<private>
- Password: super_secret_123
- API Key: sk-1234567890abcdef
</private>
```

The stored content will not include information within the `<private>` tags.

## Next Steps

- [Context Configuration](/usage/context-configuration) - Customize context injection
- [Configuration Reference](/configuration) - Complete configuration options