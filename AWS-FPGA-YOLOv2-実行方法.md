AWS F2インスタンスにSSH接続し、接続しているFPGA上でYOLOv2を動作させます。  
VSCodeを使うと、FPGA上にあるソースコードファイルをリモート編集したり、画像ファイルを直接確認できます。  

## 0. SSHキーを保存する
提供した`agileX-test1.pem`を自PCに保存します。どこでもいいですが、`C:\Users\(ユーザ名)\.ssh\`に置くのがおすすめです。  
他の場所に保存した場合は`C:\Users\(ユーザ名)\.ssh\agileX-test1.pem`の箇所を自分のファイルパスに読み替えてください。  

## 1. VSCodeを起動する
タスクバーまたはスタートメニューからVSCode（Visual Studio Code）を立ち上げます。  
![スクリーンショット 2024-05-14 175228](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/d38f564a-52ed-4e9e-af23-2d8e09e87d44)  
VSCodeの左下の青いマーク![unnamed](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/7a881419-d21e-43d6-b892-3bbcd89e6129)をクリックして、以下のような画面を出します。  

![image](https://github.com/yutyan0119/utokyo-chipathon2023/assets/78634880/acd1aaa8-7504-4b53-bfc2-11a7925e308b)

ホストに接続する、を押します。
## 1. ターミナルを起動する
タスクバーかスタートメニューから以下のアイコンをクリックします。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/5884d8eb-89c6-4039-99f4-0052a23e7a7b)  

vim等でファイル編集ができる方、結果の画像ファイルを自PCに転送する等して確認する方は、以下のコマンドをターミナルに打ち込んでSSH接続してください。  

```bash
ssh -i C:\Users\(ユーザ名)\.ssh\agileX-test1.pem ubuntu@(提供のIPアドレス)
```

VSCodeを使うと、ソースコードファイルをリモート編集したり、画像ファイルを直接確認できます。  
以下の方法で、ssh/configファイルを編集する方法です。  

## 1. 

## 0. ターミナルを起動する
タスクバーかスタートメニューから以下のアイコンをクリックします。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/5884d8eb-89c6-4039-99f4-0052a23e7a7b)  

