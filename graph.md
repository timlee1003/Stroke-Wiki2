# Workflow

```mermaid
flowchart TD
 A[討論] --> B[取得來源]
 B --> C{來源檢查}
 C -->|失敗| B
 C -->|通過| D[Ingest 摘要]
 D --> E[Wiki 整理與在地化]
 E --> F{引用與安全檢查}
 F -->|失敗| E
 F -->|通過| G[讀取 Wiki 生成 HTML]
 G --> H{結構檢查}
 H -->|失敗| G
 H -->|通過| I[完成與反思]
```
