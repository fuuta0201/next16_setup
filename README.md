# next16_setup

Next.js v16 のプロジェクトを始めるためのベースリポジトリです。

`create-next-app` で作成した Next.js プロジェクトに、開発時によく使う
Prettier、ESLint、Husky、lint-staged、Dependabot、GitHub Actions の
Build workflow をセットアップしています。

新しい Next.js プロジェクトを作るときに、このリポジトリを土台として使うことを想定しています。

## セットアップ済みの内容

- Next.js v16
- React v19
- TypeScript
- Tailwind CSS v4
- ESLint v9
- `eslint-config-next`
- `eslint-config-prettier`
- Prettier
- `prettier-plugin-tailwindcss`
- Husky
- lint-staged
- Dependabot
- GitHub Actions build workflow
- pinact による GitHub Actions の SHA ピン留め

## 使い始める

依存関係をインストールします。

```bash
npm ci
```

開発サーバーを起動します。

```bash
npm run dev
```

ブラウザで http://localhost:3000 を開きます。

## コマンド

```bash
npm run dev
```

開発サーバーを起動します。

```bash
npm run build
```

本番ビルドを実行します。

```bash
npm run start
```

ビルド済みアプリケーションを起動します。

```bash
npm run lint
```

ESLint を実行します。

## フォーマットと Lint

Prettier の設定は `.prettierrc` にあります。

- `printWidth`: `80`
- `singleQuote`: `false`
- `semi`: `true`
- `trailingComma`: `es5`
- `prettier-plugin-tailwindcss` を使用

ESLint の設定は `eslint.config.mjs` にあります。

- `eslint-config-next/core-web-vitals`
- `eslint-config-next/typescript`
- `eslint-config-prettier`

Prettier と ESLint の競合を避けるため、`eslint-config-prettier` を最後に適用しています。

## pre-commit hook

Husky の pre-commit hook で lint-staged を実行します。

```bash
npx lint-staged
```

lint-staged の設定は `package.json` にあります。

- `*.{js,jsx,ts,tsx,mjs,cjs}`: `eslint --fix` と `prettier --write`
- `*.{json,md,mdx,css,scss,yml,yaml}`: `prettier --write`

コミット時に staged file だけを対象に自動修正します。

## GitHub Actions

`.github/workflows/build.yml` で Pull Request 向けの Build workflow を設定しています。

実行タイミング:

- Pull Request opened
- Pull Request synchronize
- Pull Request reopened

実行内容:

1. repository checkout
2. Node.js setup
3. `npm ci`
4. `npm run lint`
5. `npm run build`

Node.js のバージョンは workflow 上で `node-version-file: .node-version` を参照します。
このテンプレートを使うプロジェクトでは、利用する Node.js バージョンを書いた
`.node-version` を用意してください。

例:

```text
24
```

## Dependabot

`.github/dependabot.yml` で npm dependency の更新を週次で確認します。

現在の cooldown:

- patch: 2 日
- minor: 7 日
- major: 14 日

GitHub Actions も Dependabot で更新したい場合は、以下を追加します。

```yaml
- package-ecosystem: "github-actions"
  directory: "/"
  schedule:
    interval: "weekly"
```

## GitHub Actions の SHA ピン留め

このリポジトリでは GitHub Actions を tag ではなく commit SHA でピン留めします。

例:

```yaml
uses: actions/checkout@df4cb1c069e1874edd31b4311f1884172cec0e10 # v6.0.3
```

`@` の後ろは実際に実行する commit SHA です。
コメントには対応する tag を残します。

この形式にしておくと、tag の差し替えリスクを避けつつ、人間が見たときにどのバージョンを使っているか分かります。

## pinact

GitHub Actions のピン留めと更新には pinact を使います。

インストール例:

```bash
brew install pinact
```

Go で入れる場合:

```bash
go install github.com/suzuki-shunsuke/pinact/v4/cmd/pinact@latest
```

workflow 内の Actions を SHA にピン留めします。

```bash
pinact run
```

特定の workflow だけを対象にする場合:

```bash
pinact run .github/workflows/build.yml
```

ピン留め済みの Actions を最新バージョンに更新します。

```bash
pinact run -update
```

特定の workflow だけ更新する場合:

```bash
pinact run -update .github/workflows/build.yml
```

新しすぎる release を避けたい場合は、最低経過日数を指定します。

```bash
pinact run -update -min-age 7
```

CI などでピン留め状態だけを検証したい場合:

```bash
pinact run -check
```

コメントの tag が SHA と一致しているか検証したい場合:

```bash
pinact run -verify-comment
```

GitHub API rate limit を避けるため、必要に応じて GitHub token を渡します。

```bash
export GITHUB_TOKEN=...
pinact run -update
```

## このテンプレートから新しいプロジェクトを始める

1. このリポジトリをコピーします。
2. `package.json` の `name` を新しいプロジェクト名に変更します。
3. 必要な Node.js バージョンを `.node-version` に書きます。
4. `npm ci` を実行します。
5. `npm run lint` と `npm run build` が通ることを確認します。
6. 必要に応じて `.github/dependabot.yml` と `.github/workflows/build.yml` を調整します。

## 参考

- [Next.js Documentation](https://nextjs.org/docs)
- [pinact](https://github.com/suzuki-shunsuke/pinact)
