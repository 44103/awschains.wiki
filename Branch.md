# Branch Strategy

```mermaid
%%{init: {
   'theme': 'base',
   'gitGraph': {
      'mainBranchOrder': 1,
      'showCommitLabel': false
   }
} }%%

gitGraph
   commit
   branch production order:0
   checkout production
   commit tag: "v1.0.0"
   checkout main
   branch feature order:2
   commit
   commit
   commit
   checkout main
   merge feature
   checkout production
   merge main tag: "v1.1.0"
   checkout main
   branch hotfix order:3
   commit
   checkout main
   merge hotfix
   checkout production
   merge main tag: "v1.1.1"
```

## Agreement

- GitLab Flow をベースに開発を進める
- バージョン管理は Semantic Versioning を使用する
- `main` ブランチは直接 push できない
