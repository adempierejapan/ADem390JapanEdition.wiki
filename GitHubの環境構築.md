# GitHubの環境構築
ここでは、GitHubのソースをやりとりする環境をWindows上に構築する方法を説明します。  
一例ですので、自分のやり方でしたいかたはそれでやっていただければと思います。

ここでは、「Git For Windows」 と 「Tortoise Git」 をインストールして、    
Windows上で、GitHubのソースをCloneしたり、Commit, Pushしたりする環境を構築する方法を説明します。

「Git For Windows」は、Windows上でGitのコマンドを実行できるツールです。  
「Tortoise Git」は、Windowsのエクスプローラ上で、右クリックメニューから、    
GitのCloneやCommit,Pushなどいろいろ実行できるツールです。  

また、この２つのツールをインストール後のSSHの設定についても説明します。  

※このDocumentは2018年5月現在の内容です。

## GitHubアカウントの作成
これは、ユーザ名、メアド、パスワードがあれば、簡単に登録できます。
詳細は、ググルなどして登録してみてください。  
https://github.com/

ひとつ気をつけることがあるとすれば、アカウント名が自分のGithubページのURLになるということです。  
回避方法はあるのかもしれませんが、基本そうなるようです。  

たとえば、「NorihiroMaeda」というアカウントを作成すると、URLは、  
https://github.com/NorihiroMaeda  
になります。  

## Git For Windowsインストール
「Git For Windows」をインストールします。  
「Git For Windows」は、Windows上でGitのコマンドを実行できるツールです。  

「Git For Windows インストール」などでググれば、たくさんでてきますのでインストールしてみてください。  
個人的には、こちらのサイトがまとまっていると思います。  
https://utano.jp/entry/2016/07/git-for-windows-install/

　気をつけることは、インストールの途中で以下の選択についてです。  
  * Use Git from Git Bash only  
    Git のコマンドを Git Bash でしか使わないように設定する。
  * 改行の変換について  
    Cloneなどのときに、改行コードを変換するかどうかの設定を選べます。  
    ここは好みがわかれるかもしれません。  
    私は、変換しないでインストールしました。  
    「Checkout as-is, commit as-is」という選択肢です。  
　　　
## Tortoise Gitインストール
　「Tortoise Git インストール」などでググれば、たくさんでてきますのでインストールしてみてください。
　個人的には、こちらのサイトがまとまっていると思います。

