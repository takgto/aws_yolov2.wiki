AWS F2インスタンスにSSH接続し、接続しているFPGA上でYOLOv2を動作させます。  
VSCodeを使うと、FPGA上にあるソースコードファイルをリモート編集したり、画像ファイルを直接確認できます。  
Vim等、他の方法を使いたい場合は適宜読み替えてください。  
演習用のAWSに接続するためのIPアドレスとSSHキー（.pemファイル）をお渡しいたします。  

このWikiの![image](https://github.com/user-attachments/assets/27906d28-5e13-4fa6-9c61-0bcdd668d80b)このマークがあるところは押すとコピーできます。  

## 0. VSCodeを準備する
Visual Studio Code（VSCode）をインストールし、Remote SSHの拡張機能をインストールします。  
インストール方法は以下のサイト等を参考にしてください。以下のサイトはWindows版のインストールと日本語化の仕方が書いてあります。VSCodeはMACやLinuxでも動きますので、ご自身のPCに合わせてインストールしてください。  
https://qiita.com/mmake/items/2cf2131a0ab5bc431215 (同じウインドウで開きます)  

インストール後、リモートアクセス機能を追加します。拡張機能のボタンをクリックし、Remoteと入力。表示された Remote-SSH をインストールします。  
![image](https://github.com/user-attachments/assets/8d370e7d-216f-4f2b-aaf4-15c1d0e4747c)

すると、左下に><のようなマーク![unnamed](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/7a881419-d21e-43d6-b892-3bbcd89e6129)が表示されます。  

## 1. SSHキーを保存する
**提供した`hackathon_key.pem`を自PCに保存します。`C:\Users\(ユーザ名)\.ssh\`に置きます。**  
Windowsであればこれで2.の作業に移って大丈夫です。  
Mac、Linuxの場合は、パーミッションを変更し、所有者だけが読めるようにする必要があります。  
以下のコマンドを実行してください。  
```bash
chmod 600 ~/.ssh/hackathon_key.pem
```
パーミッションが適切でない場合、sshコマンドでエラーが出て接続できません。  

## 2. VSCodeを起動する
タスクバーまたはスタートメニューからVSCode（Visual Studio Code）を立ち上げます。  
![スクリーンショット 2024-05-14 175228](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/d38f564a-52ed-4e9e-af23-2d8e09e87d44)  
VSCodeの左下のマーク![unnamed](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/7a881419-d21e-43d6-b892-3bbcd89e6129)をクリックして、以下のような画面を出します。  

![image](https://github.com/yutyan0119/utokyo-chipathon2023/assets/78634880/acd1aaa8-7504-4b53-bfc2-11a7925e308b)

ホストに接続する、を押します。  
1番下のSSHホストを構成する...を押します。  
SSH構成ファイルがいくつか出てくるので、1番上のものを選択します。  

または、.sshディレクトリ`C:\Users\(ユーザ名)\.ssh\`にある`config`ファイルを直接開いてください。  

## 3. SSH構成ファイルを編集する
SSH構成ファイル（`config`ファイル）に以下のように追加します。  
  
```bash
Host aws
    HostName (提供のIPアドレス)
    User ubuntu
    Port 22
    IdentityFile C:\Users\(ユーザ名)\.ssh\hackathon_key.pem
```
Macの人は以下のように追加してください。  
```bash
Host aws
    HostName (提供のIPアドレス)
    User ubuntu
    Port 22
    IdentityFile /Users/(ユーザ名)/.ssh/hackathon_key.pem
```
保存したらさっきと同じように、左下の青色矢印からホストに接続するを押し、「aws」を選びます。

「aws」を選択後、OSの選択が出てきたら「Linux」を選択してください。フィンガープリントを確認されたら「続行」を選択してください。  
VSCodeでリモート編集を行うことができます。左に並んでいるアイコンの「エクスプローラー」または上のメニューの「ファイル」から「フォルダーを開く」を選ぶとF2 instanceのディレクトリを開くことができます。  

## 4. ターミナルを起動する
タスクバーかスタートメニューから以下のアイコンをクリックします。  
![image](https://github.com/takgto/utokyo-chipathon2023/assets/133295016/5884d8eb-89c6-4039-99f4-0052a23e7a7b)  

以下のコマンドをターミナルに打ち込んでSSH接続してください。  

```bash
ssh aws
```

コンソールに以下のような文字が出てきます。  
![image](https://github.com/user-attachments/assets/8c7d7b7b-a6cb-492f-a542-67a66f32eed8)

これで、AWS F2インスタンスにSSH接続できました。  

## 5. ディレクトリ移動
以下のコマンドをターミナルに打ち込んで、作業ディレクトリに移動します。

```bash
cd ~/fpga_yolo
```

## 6. Shell scriptの実行
次のコマンドでAFIのロードとXDMAの設定を行います。なお、あるAFIをロード済みの状態で別のAFIをロードするときは、AFIのアンロードせずに、shell scriptを再実行すれば良いです。  

```bash
./scripts/prep_fpga.sh
```

AFIのロードとXDMAの設定が正常に完了すると、最下行に “FPGA and XDMA setup complete.” と表示されます。  
NOTE: Shell scriptはAFIのロードを最大3回再試行します。これは、AFIのロードが失敗することがあるためです。  

## 7. プログラムのコンパイル
`~/fpga_yolo`ディレクトリで、プログラムをコンパイルします。  
以下のコマンドを実行してください。  

```bash
make
```

## 8. YOLOv2の実行
次のコマンドでプログラムを実行します。引数は入力画像ディレクトリのパスです。  
２回目以降で実行できない場合は、`results`ディレクトリを削除し忘れているかもしれません。  

```bash
./yolov2 ~/test_image
```

プログラムの処理がすべて完了すると、最後に`The whole process ended in <execution_time> [s]`と表示されます。`<execution_time>`には実際に計算にかかった時間が表示されます。  

## 9. 結果確認
VSCodeで、左に並んでいるアイコンの「エクスプローラー」または上のメニューの「ファイル」から「フォルダーを開く」を選んで、F2 instanceのディレクトリを開きます。  
`/fpga_yolo/results`ディレクトリに出力ファイルが保存されています。画像ファイルをクリックするとVSCodeで開けます。  
以下のような画像ができているはずです。  
![Image](https://github.com/user-attachments/assets/72a5c9fb-4892-44da-94d9-8c32a935bb5f)  
右端のpersonは誤検出しています。  
  

出力ファイルを保存したい場合は、ターミナルの＋をクリックして新しく自PCのコンソールを開き直してから、コピーコマンドで自PCに保存してください。  

コマンド例  
```bash
scp -r ubuntu@aws:~/fpga_yolo/results .
```
F2 instanceのターミナルではなくローカルのターミナルで実行してください。  
![image](https://github.com/user-attachments/assets/9ef38a5a-96bc-4357-8aaf-15bab23575d2)

## 10. 結果ファイルの削除
実験終了後、`results`ディレクトリを削除してください。  
F2 instanceのコンソールに以下のコマンドを入力してください。  
プログラムを再実行する時、`results`ディレクトリがある状態ではエラーとなります。  
```bash
rm -r results
```

## 11. mAP用推論の実行
mAP用の画像ファイルディレクトリを引数にして、YOLOv2を実行します。  
`~/fpga_yolo`ディレクトリで以下のコマンドを実行してください。  
```bash
./yolov2 ~/val_images
```
完了まで10分程かかります。  

## 12. mAPの計算
完了後、まずは`detection-results`ディレクトリのテキストファイルを削除します。  
```bash
rm -r ~/mAP/input/detection-results/*.txt
```
結果のテキストファイルをmAP下の`detection-results`ディレクトリにコピーします。  
```bash
cp results/*.txt ~/mAP/input/detection-results
```

mAPディレクトリに移動します。  
```bash
cd ~/mAP
```

以下のコマンドを実行し、mAPの計算スクリプトを実行します。  
```bash
python3 main.py -na
```

以下のような結果が表示されます。  
![image](https://github.com/user-attachments/assets/aac72ca2-bab8-4880-8c1b-d8d62bd19258)  

## 13. 結果ファイルの削除
実験終了後、必要な場合は`results`ディレクトリをコピーしてください。  
不要になったら、`results`ディレクトリを削除してください。  
`fpga_yolo`ディレクトリに移動します。  
```bash
cd ~/fpga_yolo
```
F2 instanceのコンソールに以下のコマンドを入力してください。  
```bash
rm -r results
```

## 14. 実行ファイルの削除
実行ファイルも削除してください。
```bash
make clean
```

## 15. ソースコードのコピーコマンド
演習の最後に、提出するソースコードを自PCにコピーするコマンドは以下です。  
```bash
scp -r ubuntu@aws:~/fpga_yolo/src/yolov2.cpp .
```