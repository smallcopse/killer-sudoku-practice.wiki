Welcome to the react-practice wiki!
## react + typescript + github pages のセットアップ

参考
* https://typescript-jp.gitbook.io/deep-dive/tsx/react
* https://qiita.com/yuitnnn/items/11375ea29ec023d19fdf

1. create new typescript + react app

```cmd
npx create-react-app killer-sudoku-practice --template typescript
```

2. install gh-pages
```cmd
cd killer-sudoku-practice
npm install gh-pages --save-dev
```

3. add homepage to package.json
```json
  "homepage": "https://smallcopse.github.io/killer-sudoku-practice/",
  "devDependencies": {
    "gh-pages": "^3.2.3"
  }
```

4. build
```
npm run build
```

5. deploy
```
npm run deploy
```

```
npm install react-color --save
npm install @types/react-color
npm install reactcss --save
npm install @types/reactcss --save

npm install react-konva konva --save
```

https://smallcopse.github.io/react-practice/