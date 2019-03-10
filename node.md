http://nodejs.org/

## anyenv + ndenv

install

```
% anyenv install ndenv
% exec $SHELL -l
```

list all available versions

```
% ndenv install -l
```

install node

```
% ndenv install v8.8.1
% ndenv global v8.8.1
% ndenv rehash
% node --version
% ndenv versions
```

## npm

```
% npm i -g npm
```

更新

```
% npm up -g
```

### Eslint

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

### Prettier

```
% npm i -g prettier \
    eslint-config-prettier \
    eslint-plugin-prettier
```

.eslintrc

```json
  "env": {
    "es6": true
  },
  "extends": [
    "eslint:recommended",
    "plugin:prettier/recommended"
  ],
  "rules": {
    "prettier/prettier": [
      "error",
      {
        "singleQuote": true,
        "trailingComma": "es5"
      }
    ]
  }
}
```

### Stylelint

```
% npm i -g stylelint \
    stylelint-config-standard
```

.stylelintrc

```yaml
extends: stylelint-config-standard
# vim: expandtab ft=yaml
```

### Other

```
% npm i -g htmlhint
% npm i -g jsonlint
% npm i -g grunt-cli
% npm i -g hicat

% npm i -g mocha

% npm i -g ngrok

```

## yarn

```
% brew install yarn --without-node
# or
% brew install yarn
```

## [textlint](https://github.com/textlint/textlint)

```
% npm i -g textlint textlint-rule-max-ten
% npm i -g textlint-rule-preset-japanese textlint-rule-no-mix-dearu-desumasu
% npm i -g textlint-rule-spellcheck-tech-word textlint-rule-prh
```
