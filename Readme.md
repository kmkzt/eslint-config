> [!WARNING]
> **This repository is no longer maintained and has been archived (2026-11).**
> The published npm package(s) remain available, but no further updates, bug fixes or security patches will be made.
> Feel free to fork it. / このリポジトリはメンテナンスを終了し、アーカイブしました。npm パッケージはそのまま使えますが、今後の更新はありません。

# @kmkzt/eslint-config

## install

```shell
yarn add -D @kmkzt/eslint-config
```

## How to use

### For JavaScript

```js
module.exports = {
  extends: ['@kmkzt'],
}
```

### For Node

```js
module.exports = {
  extends: ['@kmkzt/eslint-config/node'],
}
```

### For TypeScript

```js
module.exports = {
  extends: ['@kmkzt/eslint-config/react'],
}
```

### For React

```js
module.exports = {
  extends: ['@kmkzt/eslint-config/react'],
}
```

### Custom Settings

```js
module.exports = {
  extends: ['@kmkzt/eslint-config/lib/javascript'],
  overrides: [
    {
      files: ['*.tsx', '*.jsx'],
      extends: ['@kmkzt/eslint-config/lib/react'],
    },
    {
      files: ['*.ts', '*.tsx'],
      extends: ['@kmkzt/eslint-config/lib/typescript'],
    },
    {
      files: ['*.test.*', '*.spec.*'],
      extends: ['@kmkzt/eslint-config/lib/jest'],
    },
    {
      files: ['scripts/**'],
      extends: ['@kmkzt/eslint-config/lib/node'],
    },
  ],
}
```
