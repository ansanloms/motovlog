---
status: accepted
date: 2026-12-22T07:56:20Z
refs: [7, 12, 15, 18]
tags: [tooling, lint, format, oxlint, oxfmt, modules]
---

# ADR-0023: lint を oxlint、整形を oxfmt で行う

## Context

[ADR-0018](./0018-return-runtime-and-tooling-to-node.md) は、lint に ESLint、整形に prettier を使い、module の境界を ESLint の規則で検査すると定めている。同じ作者の score-video と motovlog-project は oxlint と oxfmt を使っており、本リポジトリとは lint と CI の構成が異なる。

ESLint の設定は、次の検査を持つ。

- 日付の `Date` の禁止 ([ADR-0007](./0007-use-temporal-for-dates-and-times.md))
- 相対 import の拡張子の必須化 (`no-restricted-syntax` の selector)
- lib と利用側の境界 ([ADR-0012](./0012-split-template-library-from-consumer.md))
- 層と module の境界 ([ADR-0015](./0015-split-components-into-modules.md))
- `@remotion/eslint-config-flat` のルール

oxlint 1.98.0 には `no-restricted-syntax` が無い。`import/extensions` が検査するのは、`require()` と静的な import/export である。

## Decision Drivers

1. score-video・motovlog-project と lint と CI の構成を揃える
2. 境界の検査を失わない

## Considered Options

1. oxlint と oxfmt に移し、oxlint の組み込みルールで検査する。組み込みルールで検査できない形は許容する — 採用。3 リポジトリの構成が揃う。
2. oxlint の JS plugin で ESLint と同じ selector を再現する — 却下。selector を再現できることは確認したが、公式ドキュメントが JS plugin を alpha で semver の対象外としている。
3. ESLint と prettier を使い続ける — 却下。score-video・motovlog-project と構成が揃わない。

## Decision

- lint は oxlint、整形は oxfmt で行う。`npm run lint` は `oxlint --deny-warnings`・`tsc`・`oxfmt --check` を実行し、`npm run fix` は `oxlint --fix`・`oxfmt` を実行する。
- 本 ADR は、[ADR-0018](./0018-return-runtime-and-tooling-to-node.md) の「lint は ESLint、整形は prettier」「module の境界は ESLint の規則で検査する」「CI は module ごとに ESLint を実行する」の条項を置き換える。型検査の `tsc`、テストの vitest、実行環境の Node と npm は変えない。
- oxlint の設定は `oxlint.config.mts` に書く。`modules/` のディレクトリ名を `fs` で列挙して module ごとの `overrides` を生成するためである。
- 境界は oxlint の `no-restricted-imports` と `overrides` で検査する。
- 相対 import の拡張子は、`import/extensions` と `no-restricted-imports` の `regex` で検査する。
- `Date` は `no-restricted-globals` と `typescript/no-restricted-types` で禁じる。
- oxlint の JS plugin (`jsPlugins`) は使わない。
- CI は module ごとに `oxlint --deny-warnings "modules/<name>"` を実行する。
- `typescript` は 5.9.3 のままにする。`scripts/voice/extract.ts` が compiler API を使うためである。

## Consequences

### 利点

- score-video・motovlog-project と lint と整形の構成が揃う。
- 動的 `import()` にも `no-restricted-imports` が適用される。ESLint の同名ルールは動的 `import()` を検査しない。
- `import "remotion"` のような副作用 import も、`allowImportNames` を指定した `paths` でエラーになる。
- lint の対象がリポジトリ全体 (`ignorePatterns` を除く) になり、`remotion.config.ts` と `oxlint.config.mts` も検査される。
- `import` plugin の correctness ルールが有効になる。

### 代償

- 次の 2 つの形は、拡張子が無くても検査されない。
  - テンプレートリテラルの動的 import。該当するのは `app/index.ts` と `test/setup.ts` の 2 箇所で、どちらも拡張子が付いている。
  - 型の `import("./x").T`。該当する箇所は無い。
- `@remotion/eslint-config-flat` 4.0.529 で有効だったルールのうち、下表のものを失う。`@remotion/*` は oxlint に移植先が無い。ESLint と typescript-eslint の行は、本リポジトリの oxlint の設定では有効にならないものである。

| ルールの由来        | ルール                                                                                                                                                                                                                                                                                               |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@remotion` (error) | `warn-native-media-tag`・`deterministic-randomness`・`no-string-assets`・`even-dimensions`・`duration-in-frames`・`from-0`・`volume-callback`・`use-gif-component`・`staticfile-no-relative`・`staticfile-no-remote`・`no-background-image`・`v4-config-import`・`valid-composition-and-folder-name` |
| `@remotion` (warn)  | `non-pure-animation`・`no-object-fit-on-media-video`                                                                                                                                                                                                                                                 |
| ESLint              | `no-case-declarations`・`no-empty`・`no-fallthrough`・`no-octal`・`no-prototype-builtins`・`no-regex-spaces`・`no-unexpected-multiline`・`no-var`・`prefer-const`・`prefer-rest-params`・`prefer-spread`                                                                                             |
| typescript-eslint   | `ban-ts-comment`・`no-array-constructor`・`no-explicit-any`・`no-namespace`・`no-require-imports`・`no-unnecessary-type-constraint`・`no-unsafe-function-type`                                                                                                                                       |

- `overrides` は同じルールのオプションを置き換えるため、`no-restricted-imports` を設定する全ブロックに拡張子の `regex` を含める必要がある。

### 禁止事項

- ESLint・prettier の設定と依存を置くこと。
- oxlint の設定で `jsPlugins` を使うこと。
- 拡張子の `regex` を含めずに、`no-restricted-imports` のブロックを足すこと。

## Assumptions

依頼に記載なし。

## References

- 2026-12-22 のユーザの決定: score-video・motovlog-project と lint と CI を揃えるため oxlint と oxfmt に移す。ESLint は外し、組み込みルールで検査できる分を移して、残る漏れは許容する。JS plugin は使わない。
- `oxlint.config.mts`
- oxlint の設定のドキュメント: https://oxc.rs/docs/guide/usage/linter/config.md
- oxlint の JS plugin のドキュメント: https://oxc.rs/docs/guide/usage/linter/js-plugins.md
- oxlint 1.98.0 の `import/extensions` の実装: https://github.com/oxc-project/oxc/blob/oxlint_v1.98.0/crates/oxc_linter/src/rules/import/extensions.rs
