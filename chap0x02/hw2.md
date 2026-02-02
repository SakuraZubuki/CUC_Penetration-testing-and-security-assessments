# 第二次作业

## 实验一：使用 Hashcat 进行 Hash 破解

### 1. 构建 md5 hash 样本

#### 1.1 为"12345678"⽣成⼀个hash值，并存储在passwd.hash⽂件中
```
echo -n "12345678" | md5sum | awk '{print $1}' > passwd.hash
```
![](屏幕截图%202024-03-13%20185346.png)
#### 1.2 查看 passwd.hash ⽂件内容
```
cat passwd.hash
```
![](屏幕截图%202024-03-14%20150131.png)
### 2. 准备⼀个常用字典
```
cp /usr/share/wordlists/rockyou.txt.gz .
```
```
gzip -dk rockyou.txt.gz
```
![](屏幕截图%202024-03-13%20185548.png)
### 3. 使用hashcat 破解哈希值。-m 0 指定 MD5 算法。 -a 0 指定攻击模式为字典。
```
hashcat -m 0 -a 0 passwd.hash rockyou.txt
```
![](屏幕截图%202024-03-13%20185629.png)

## 思考一

### 1. 在Hashcat 的⼀些常见使用示例一节中，每一种攻击模式（Attack-Mode）的含义是什么？分别可以处理什么情况下的问题？

#### Wordlist（字典）：
字典是一种包含大量可能的密码或密码片段的文本文件。通常，字典由用户收集或生成，其中包含了常见密码、常见单词、名字、日期、数字组合等。在字典攻击中，破解程序会逐个尝试字典中的每个密码，直到找到正确的密码或者遍历完整个字典。

#### Wordlist + Rules（字典 + 规则）：
这种方法是在字典攻击的基础上引入了规则，通过对字典中的每个密码应用一系列规则来生成更多可能的密码组合。这些规则可以是大小写转换、字符替换、字符添加等。通过应用规则，可以扩展字典攻击的范围，提高破解的成功率。

#### Brute-Force（暴力破解）：
这是一种基于穷举法的破解方法，它尝试所有可能的密码组合，直到找到正确的密码或者达到指定的尝试次数或时间限制。暴力破解不依赖于密码的推测或者预先准备的字典，而是通过穷尽所有可能的组合来进行破解。由于尝试的组合数量巨大，暴力破解往往效率较低，但在某些情况下可能是唯一可行的选择。

#### Combinator（组合攻击）：
组合攻击是将两个或多个字典中的密码片段组合在一起，形成新的密码组合进行尝试。这种方法可以扩展密码破解的范围，尤其是当密码由多个单词或短语组成时。组合攻击常常与字典攻击结合使用，通过对不同字典的组合进行尝试，增加破解的可能性。

### 2. 对于Brute-Force这种攻击模式，当知道目标密码的特定格式后，应该如何构建 Hashcat 的参数和语法？请给出一个合理的示例格式，并针对这种示例格式给出对应的 Hashcat 命令。
例如：密码的格式为八位，其中第一二位是数字，第三四位是小写字母，第五六位是大写字母，最后两位是已知的字符pd。
请首先自行构造一个符合自定义密码格式的密码样例，然后使用hash函数计算其哈希值，并使用Hashcat的Brute-Force攻击模式完成对于获得的哈希值的破解。

**1.构建密码'11aaAApd'并进行哈希**
```
echo -n "11aaAApd" | md5sum
```
![](屏幕截图%202024-03-14%20145830.png)
获得哈希值为fe52adaaa46b73283e1865249444a600  -

**2.使用 Hashcat 进行 Brute-Force 攻击来尝试破解**
```
hashcat -m 0 -a 3 fe52adaaa46b73283e1865249444a600 ?d?d?l?l?u?upd
```
![](屏幕截图%202024-03-14%20145956.png)
成功破解出密码为'11aaAApd'
## 实验二：使用 John the Ripper 进行实战破解

### 1. 破解加密的 ZIP 文件

#### 1. 创建目录及其中的⽂件
```
mkdir dir_for_zip && echo "a secret password" >dir_for_zip/password.txt
```
![](屏幕截图%202024-03-13%20194337.png)
#### 2. 创建⼀个带密码的压缩包
```
zip --password password12345 -r zip_with_passwd.zip dir_for_zip/
```
![](屏幕截图%202024-03-13%20194337.png)
#### 3. 计算 ZIP ⽂件密码的哈希值，并将其存储在 zip.hashes ⽂件中。
```
zip2john zip_with_passwd.zip > zip.hashes
```
![](屏幕截图%202024-03-13%20194423.png)
#### 4. 使⽤ Single Crack Mode 破解密码
```
john zip.hashes
```
![](屏幕截图%202024-03-13%20194456.png)
#### 5. 清除john破解历史记录
```
rm ~/.john/john.pot
```
![](屏幕截图%202024-03-13%20194539.png)
#### 6. 使⽤ RockYou 字典破解密码
```
john --wordlist=rockyou.txt zip.hashes
```
![](屏幕截图%202024-03-13%20194604.png)

### 2. 破解 Linux 密码

#### 1. 在 Kali Linux 上创建⼀个新⽤户
```
sudo useradd user1
```
![](屏幕截图%202024-03-13%20201159.png)
#### 2. 给新⽤户⼀个弱密码，例如 password123
```
sudo passwd user1
```
![](屏幕截图%202024-03-13%20201249.png)
#### 3. 为所有⽤户 Unshadow Linux系统的密码哈希，存储到lin.txt⽂件中
```
unshadow /etc/passwd /etc/shadow > lin.txt
```
![](屏幕截图%202024-03-13%20201327.png)
#### 4. 仅将新⽤户的⽤户名和密码导出到新⽂件 (lin1.txt)
```
tail -n -1 lin.txt > lin1.txt
```
![](屏幕截图%202024-03-13%20201357.png)
#### 5. 使⽤john破解密码
```
john --format=crypt --wordlist=rockyou.txt lin1.txt
```
![](屏幕截图%202024-03-13%20201434.png)
#### 6. 清理新⽤户user1
```
sudo userdel user1
```
![](屏幕截图%202024-03-13%20201458.png)

### 思考二

#### 1. 在实验破解加密的 ZIP ⽂件中，如果知道密码是8位数字，应该如何使用John the Ripper 进行破解？

可以使用--mask='?d?d?d?d?d?d?d?d'这样的密码模式从而要求John the Ripper只尝试这种特定的格式

#### 2. 如何使用 John the Ripper 破解加密的 PDF 文件?

**1.安装pdfcrack**
```
sudo apt-get install pdfcrack
```
![](屏幕截图%202024-03-13%20204646.png)

**2.执行pdfcrack命令**
```
pdfcrack -f pdf_path.pdf
```
pdf_path为pdf文件路径
**3.等待破解查看结果**

#### 3. 扩展：使用 John the Ripper 完成 n00bzCTF2023 的题目 Crack & Crack:
Tips: 官方 Writeup 中使用了 pdfcrack，本次作业需要使用 John the Ripper 完成。

**1.下载相关文件到本地**
![](屏幕截图%202024-03-13%20211848.png)

**2.使用 fcrackzip 破解 ZIP 文件**
```
fcrackzip -v -u -D -p /usr/share/wordlists/rockyou.txt flag.zip
```
找到密码 '1337h4x0r'
![](屏幕截图%202024-03-14%20133510.png)
**3.使用找到的密码 '1337h4x0r' 解压缩 pdf.zip 文件**
```
unzip -P 1337h4x0r flag.zip
```
![](屏幕截图%202024-03-14%20133538.png)
**4.使用 pdfcrack 破解 PDF 文件**
```
pdfcrack -f flag.pdf -w /usr/share/wordlists/rockyou.txt
```
获得pdf密码 'noobmaster'
![](屏幕截图%202024-03-14%20133939.png)
**5.使用找到的密码 打开 PDF 文件**
![](屏幕截图%202024-03-14%20134015.png)
![](屏幕截图%202024-03-14%20134056.png)