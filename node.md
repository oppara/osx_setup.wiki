http://nodejs.org/

## anyenv + ndenv

install

```shell
% anyenv install nodenv
% exec $SHELL -l
```

list all available versions

```shell
% nodenv install -l
```

install node

```shell
% nodenv install 11.15.0
% nodenv global 11.15.0
% nodenv rehash
% node --version
% nodenv versions
```

## npm

```shell
% npm i -g npm
```

更新確認

```shell
% npm outdated -g
```

更新

```shell
% npm up -g
```

確認

```shell
% npm list -g
```

## npm-check-updates

`package.json` に書かれている npm のバージョンを、一括で最新に書き変える。

```shell
% npm i -g npm-check-updates
% npm up -g npm-check-updates

% tsc -v
```

使い方

dry-run
```
% ncu
```

実際に書き換える
```
% ncu -u
```

## cdk + eslint + typescript

```
% npx cdk init --language typescript

% npm i -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
% npm i -D eslint prettier eslint-config-prettier
```

```yaml:.eslint.yaml
root: true
env:
  browser: true
  es2021: true
parser: '@typescript-eslint/parser'
parserOptions:
  ecmaVersion: 2021
  project: ./tsconfig.json
plugins:
  - '@typescript-eslint'
extends:
  - eslint:recommended
  - plugin:@typescript-eslint/recommended
  - plugin:@typescript-eslint/recommended-requiring-type-checking
  - prettier
  - prettier/@typescript-eslint
```

## Jest

```
% npm i -D jest @types/jest ts-jest eslint eslint-plugin-jest
```
- [TypeScrip + ESLint + Prettier + Jest のプロジェクト設定にハマる - かもメモ](https://chaika.hatenablog.com/entry/2021/07/10/083000)

## TypeScript

```
% npm i -g typescript
% npm up -g typescript
```


## Eslint

```
% npm i -g eslint \
    eslint-cli \
    eslint_d \
    eslint-config-airbnb \
    eslint-plugin-import \
    eslint-plugin-node \
    eslint-plugin-react \
    eslint-plugin-jsx-a11y \
    eslint-plugin-vue \
    vue-eslint-parser \
    @typescript-eslint/parser \
    textlinttextlint-rule-preset-ai-words-ja
```

## Prettier

```
% npm install --save-dev --save-exact prettier
```

.prettierrc  

```yaml
singleQuote = true
```

.prettierignore 

```
node_modules
package.json
package-lock.json
```

## Stylelint

```
% npm i -g stylelint \
    stylelint-config-standard
```

.stylelintrc

```yaml
extends: stylelint-config-standard
# vim: expandtab ft=yaml
```

```
% export NODE_PATH=$(npm root -g)
% stylelint hoi.css
```

## Other

```
% npm i -g htmlhint \
  jsonlint \
  hicat \
  mocha \
  fixpack
```

## yarn

```
% brew install yarn --without-node
# or
% brew install yarn
```

## [textlint](https://github.com/textlint/textlint)

```
% npm i -g textlint \
  prh \
  @textlint-ja/textlint-rule-no-insert-dropping-sa \
  textlint-filter-rule-comments \
  textlint-filter-rule-allowlist \
  textlint-rule-ja-hiragana-fukushi \
  textlint-rule-ja-hiragana-hojodoushi \
  textlint-rule-ja-no-abusage \
  textlint-rule-ja-no-mixed-period \
  textlint-rule-ja-space-around-code \
  textlint-rule-ja-space-between-half-and-full-width \
  textlint-rule-ja-unnatural-alphabet \
  textlint-rule-max-ten \
  textlint-rule-no-double-negative-ja \
  textlint-rule-no-doubled-conjunction \
  textlint-rule-no-doubled-conjunctive-particle-ga \
  textlint-rule-no-doubled-joshi \
  textlint-rule-no-dropping-the-ra \
  textlint-rule-no-hankaku-kana \
  textlint-rule-no-kangxi-radicals \
  textlint-rule-no-mix-dearu-desumasu \
  textlint-rule-no-mixed-zenkaku-and-hankaku-alphabet \
  textlint-rule-no-nfd \
  textlint-rule-no-zero-width-spaces \
  textlint-rule-prefer-tari-tari \
  textlint-rule-preset-ja-spacing \
  textlint-rule-preset-japanese \
  textlint-rule-prh \
  textlint-rule-spellcheck-tech-word \
  textlint-rule-aws-service-name \
  textlint-rule-preset-ja-technical-writing \
  @textlint-ja/textlint-rule-preset-ai-writing
```

## Vue

```
% npm install -g @vue/cli @vue/cli-service-global 
```

## [Intelephense](https://intelephense.com/)

```
% npm install -g intelephense
```

```json:coc-settings.json
{
    "languageserver": {
        "intelephense": {
            "command": "intelephense",
            "args": ["--stdio"],
            "filetypes": ["php"],
            "initializationOptions": {
                "storagePath": "/tmp/intelephense"
            }
        }
    }
}
```