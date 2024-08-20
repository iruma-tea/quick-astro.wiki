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