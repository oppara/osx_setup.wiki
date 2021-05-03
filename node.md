http://nodejs.org/

## anyenv + ndenv

install

```
% anyenv install nodenv
% exec $SHELL -l
```

list all available versions

```
% nodenv install -l
```

install node

```
% nodenv install 11.15.0
% nodenv global 11.15.0
% nodenv rehash
% node --version
% nodenv versions
```

## npm

```
% npm i -g npm
```

更新

```
% npm up -g
```

## npm-check-updates

`package.json` に書かれている npm のバージョンを、一括で最新に書き変える。

```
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

## TypeScript

```
% npm i -g typescript
% npm up -g typescript
```

## [ngryman/cz-emoji: Commitizen adapter formatting commit messages using emojis.](https://github.com/ngryman/cz-emoji)

```
% npm install --global cz-emoji
```

~/.czrc

```
{ "path": "cz-emoji" }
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
    @typescript-eslint/parser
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
  textlint-rule-prh \
  textlint-rule-preset-japanese \
  textlint-rule-preset-ja-spacing \
  textlint-rule-spellcheck-tech-word \ 
  textlint-rule-no-mix-dearu-desumasu \
  textlint-rule-max-ten \
  textlint-rule-ja-no-abusage \
  textlint-rule-no-mixed-zenkaku-and-hankaku-alphabet \
  @textlint-ja/textlint-rule-no-insert-dropping-sa \
  textlint-rule-ja-unnatural-alphabet \
  textlint-rule-ja-hiragana-hojodoushi \
  textlint-rule-ja-hiragana-fukushi \
  textlint-rule-ja-no-mixed-period \
  textlint-rule-no-doubled-conjunction \
  textlint-rule-no-doubled-conjunctive-particle-ga \
  textlint-rule-no-dropping-the-ra \
  textlint-rule-no-double-negative-ja \
  textlint-rule-no-hankaku-kana 
```

## Vue

```
% npm install -g @vue/cli @vue/cli-service-global 
```