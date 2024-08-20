# 1. Project
## 1.1. 新規プロジェクトの作成
```
コマンド: npm create astro@latest

OK to proceed? (y)

・ Where should we create your new project? プロジェクト名: ./quick-astro
・ How would you like to start your new project? プロジェクトの構成： Include sample files
・ Do you plan to write TypeScript? TypeScriptを使用するか: TypeScript
・ How strict should TypeScript be? Strictモードを有効にするか： Strict
・ Install dependencies? 依存ライブラリをインストールするか： Yes
・ Initialize a new git repository? Gitリポジトリを初期化するか: Yes
```

## 1.2. プロジェクトの実行
```
コマンド: npm start
```

## 1.3. SCSSを利用する
SCSS(Sassy CSS)は、いわゆるalt CSSというべきスタイルシート言語で、大雑把には「スタイルシートをより簡単に記述するための言語」と捉えておけば良い。   
import 命令を利用する場合には、Astroが内部的にコンパイルまで賄ってくれるので、scssファイルも最低限の準備で利用できる。   
具体的には以下のコマンドでプロジェクトにSCSS(Sass)をインストールするだけです。    
```
npm install sass
```

## 1.4. Tailwind CSSの導入
AstroではTailwindをプロジェクトに導入(統合)するためのしくみを標準的に備えている。　　　
@astrojs/tailwindインテグレーションです。インテグレーションとは大雑把に動作に必要な パッケージを   
まとめて導入すると共に関連する設定まで提供してくれるAstroプラグインです。

```
[導入コマンド]
npx astro add tailwind
```
```
[コマンド結果]
shusuke@DESKTOP-B5NDNS0:~/work_js/quick-astro$ npx astro add tailwind
✔ Resolving packages...

  Astro will run the following command:
  If you skip this step, you can always run it yourself later

 ╭───────────────────────────────────────────────────────────╮
 │ npm install @astrojs/tailwind@^5.1.0 tailwindcss@^3.4.10  │
 ╰───────────────────────────────────────────────────────────╯

✔ Continue? … yes
✔ Installing dependencies...

  Astro will generate a minimal ./tailwind.config.mjs file.

✔ Continue? … yes

  Astro will make the following changes to your config file:

 ╭ astro.config.mjs ─────────────────────────────╮
 │ import { defineConfig } from 'astro/config';  │
 │                                               │
 │ import tailwind from "@astrojs/tailwind";     │
 │                                               │
 │ // https://astro.build/config                 │
 │ export default defineConfig({                 │
 │   integrations: [tailwind()]                  │
 │ });                                           │
 ╰───────────────────────────────────────────────╯

✔ Continue? … yes
  
   success  Added the following integration to your project:
  - @astrojs/tailwind
```

## 1.5. Reactとの連携
```
[導入コマンド]
npx astro add react
```
```
[実行結果]
shusuke@DESKTOP-B5NDNS0:~/work_js/quick-astro$ npx astro add react
✔ Resolving packages...

  Astro will run the following command:
  If you skip this step, you can always run it yourself later

 ╭──────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
 │ npm install @astrojs/react@^3.6.2 @types/react@^18.3.3 @types/react-dom@^18.3.0 react@^18.3.1 react-dom@^18.3.1  │
 ╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯

✔ Continue? … yes
✔ Installing dependencies...

  Astro will make the following changes to your config file:

 ╭ astro.config.mjs ─────────────────────────────╮
 │ import { defineConfig } from 'astro/config';  │
 │ import tailwind from "@astrojs/tailwind";     │
 │                                               │
 │ import react from "@astrojs/react";           │
 │                                               │
 │ // https://astro.build/config                 │
 │ export default defineConfig({                 │
 │   integrations: [tailwind(), react()]         │
 │ });                                           │
 ╰───────────────────────────────────────────────╯

✔ Continue? … yes
  
   success  Added the following integration to your project:
  - @astrojs/react

  Astro will make the following changes to your tsconfig.json:

 ╭ tsconfig.json ──────────────────────────╮
 │ {                                       │
 │   "extends": "astro/tsconfigs/strict",  │
 │   "compilerOptions": {                  │
 │     "baseUrl": ".",                     │
 │     "paths": {                          │
 │       "@layouts/*": [                   │
 │         "src/layouts/*"                 │
 │       ],                                │
 │       "@components/*": [                │
 │         "src/components/*"              │
 │       ],                                │
 │       "@assets/*": [                    │
 │         "src/assets/*"                  │
 │       ]                                 │
 │     },                                  │
 │     "jsx": "react-jsx",                 │
 │     "jsxImportSource": "react"          │
 │   }                                     │
 │ }                                       │
 ╰─────────────────────────────────────────╯

✔ Continue? … yes
  
   success  Successfully updated TypeScript settings
```

### 1.5.1. Astro アイランド
Astroでは最大限ページを静的に生成(表示)することで、パフォーマンスを確保しつつ、必要な領域でのクライアントコードを有効にすることができる。   
このようなAstroの性質を**Astro アイランド**という。   
そのAstroアイランドを有効にするのが、client:xxxxx属性の役割です。  

|属性|意味|
|:---|:---|
|client:load|ページロード時に即座に|
|client:idle|ページロードが終了し、アイドル状態になったとき|
|client:visible|コンポーネントが表示領域に入ったとき|

コンポーネントの優先順位(=即座に有効にする必要があるか)に応じて、    
load > idle > visibleの順で利用する。   
