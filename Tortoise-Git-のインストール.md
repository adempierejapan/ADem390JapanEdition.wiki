# Tortoise Git のインストール
「Tortoise Git」をインストールします。  
「Tortoise Git」は、Windowsエクスプローラ上で右クリックして、Git操作ができるツールです。  

## 1.ダウンロード
こちらのサイトから、ダウンロードが可能です。  
https://tortoisegit.org/download/

2018年5月30日 現在時点での安定バージョン（stable)は、2.6.0のバージョンです。  

<img src="https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitIDL.png" width="772" height="600" alt="tortoisedl">

---

また、日本語化したい場合は、上記ページの下のほうにあるLanguagePackもダウンロードしておきます。

<img src="https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitIDL2.png" width="772" height="600" alt="tortoisedl2">


## 2.インストールの実行
ダウンロードした「TortoiseGit-2.6.0.0-64bit.msi」のファイルを実行します。  
(64ビットの場合）

![instimage1](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_01.png)

Nextボタンをクリックします。

---

![instimage2](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_02.png)

ライセンスに同意して、Nextボタンをクリックします。

----
  
![instimage3](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_03.png)

OpenSSHのほうを選択して、Nextボタンをクリックします。  
（後でも変更できます。）

---  
  
![instimage4](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_04.png)

Nextボタンをクリックします。

---

![instimage5](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_05.png)

Installボタンをクリックします。

---

![instimage6](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_06.png)

処理が終わるまで待ちます。

---

![instimage7](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_07.png)

Finishボタンをクリックします。

---

![instimage8](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_08.png)

Nextボタンをクリックします。

---

![instimage9](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_09.png)

Nextボタンをクリックします。

---

![instimage10](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_10.png)

Nextボタンをクリックします。

---

![instimage11](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_11.png)

コミット時に使用されるNameとEmailを入力して、Nextボタンをクリックします。

---

![instimage12](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_12.png)

完了ボタンをクリックします。

---

## 3.Language Pack のインストールの実行
ダウンロードした「TortoiseGit-LanguagePack-2.6.0.0-64bit-ja.msi」のファイルを実行します。  
(64ビットの場合）

---

![instimage13](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_13.png)

Nextボタンをクリックします。

----
  
![instimage14](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstall_14.png)

「configure TortoiseGit to use this language」を選択して、Finishボタンをクリックします。  

---  

## 4.SSH設定の確認
SSHに、OpenSSLが使用されているか確認します。   
Windowsエクスプローラ上を右クリックして、TortoiseGit => Settings をクリックします。

設定画面の左側で、Networkを選択します。  

![instimage1](https://github.com/adempierejapan/ADem390JapanEdition/wiki/images/gitenv/TortoiseGitInstallSettings.png)

右側の「SSH」のところで、GitBashの「ssh.exe」が設定されていることを確認します。   
（この設定で、OpenSSLが使用されます。）  

---
