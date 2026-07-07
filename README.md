# Writing Vocabulary Builder

FCE / IELTS 写作话题词汇训练网页。单文件静态网页，练习记录通过 Firebase Firestore 同步。

## 文件

- `index.html`：GitHub Pages 首页文件
- `outputs/fce_ielts_vocab_builder.html`：同一份网页的输出备份

## GitHub Pages 上线步骤

1. 在 GitHub 新建一个仓库。
2. 上传 `index.html` 和 `README.md`。
3. 打开仓库的 `Settings`。
4. 进入 `Pages`。
5. `Build and deployment` 选择：
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
6. 保存后等待 GitHub 生成网址。

## Firebase Firestore 规则

单人使用、无邮箱登录版本可以使用：

```js
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /vocabBuilderUsers/{userId} {
      allow read, write: if
        userId.matches('^[A-Za-z0-9_@.-]{3,80}$')
        && request.resource.data.keys().hasOnly([
          'dailyReports',
          'wrongQuestions',
          'updatedAt'
        ])
        && request.resource.data.wrongQuestions is list
        && request.resource.data.dailyReports is map
        && request.resource.data.updatedAt is string;
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

如果 Firebase 规则编辑器提示类型检查不通过，可以先用更宽一点的版本：

```js
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /vocabBuilderUsers/{userId} {
      allow read, write: if
        userId.matches('^[A-Za-z0-9_@.-]{3,80}$')
        && request.resource.data.keys().hasOnly([
          'dailyReports',
          'wrongQuestions',
          'updatedAt'
        ]);
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```
