yarnを入れる  
```
yarn init -y
yarn add -D @google/clasp
yarn add -D @types/google-apps-script
```
プロジェクトをclone  
```
node_modules/.bin/clasp login 
node_modules/.bin/clasp clone スクリプトのID
```
Cloneしたソースとappscript.jsonを一旦削除  
プロジェクト直下にdist, srcフォルダを作成  
.clasp.jsonを下記のように修正  
```
{"scriptId":"スクリプトのID","rootDir":"./dist"}
```
もう一度pull  
```
node_modules/.bin/clasp pull
```
その他パッケージインストール  
```
yarn add -D webpack
yarn add -D watch
yarn add -D gas-webpack-plugin
yarn add -D webpack-cli
yarn add -D ts-loader
```
research_managementからWebpack.config.js、tsconfig.jsonをコピー  
package.jsonに下記記載追加  
```
  ,
  "scripts": {
    "start": "watch 'webpack && clasp push' ./src",
    "push": "webpack && clasp push",
    "test": "ts-mocha tests/*.test.ts"
  }
```
srcフォルダにindex.ts作成し適当にプログラムを書く    
yarn start　で動作すればOK  
