### 实验一：DVWA - Vulnerability: File Upload - Low

#### 步骤一：

##### 1. 尝试上传任意文件，使用其正常功能。
![](尝试上传图像失败.png)

##### 2. 尝试上传一个phpinfo文件，验证上传的phpinfo文件是否可执行。
```php
<?php
// Show all information, defaults to INFO_ALL
phpinfo();
?>
```
![](创建phpinfo文件.png)
![](phpinfo文件上传成功.png)

##### 3. 尝试上传一个 Web Shell 文件
https://github.com/artyuum/simple-php-web-shell/blob/master/index.php
![](创建index文件.png)
![](index文件成功上传.png)

##### 4. 验证是否可以执行任意命令
![](尝试执行命令.png)

#### 步骤二：分析漏洞原因
```php
<?php
if( isset( $_POST[ 'Upload' ] ) ) {
// Where are we going to be writing to?
$target_path = DVWA_WEB_PAGE_TO_ROOT .
"hackable/uploads/";
$target_path .= basename( $_FILES[ 'uploaded' ][ 'name' ]
);
// Can we move the file to the upload folder?
if( !move_uploaded_file( $_FILES[ 'uploaded' ][ 'tmp_name'
], $target_path ) ) {
// No
echo '<pre>Your image was not uploaded.</pre>';
}
else {
// Yes!
echo "<pre>{$target_path} succesfully uploaded!
</pre>";
}
}
?>
```
**不限制文件类型：**
代码中没有对上传的文件类型进行任何检查或限制。这意味着攻击者可以上传任何类型的文件，包括可执行文件、脚本等。

#### 步骤三：使用 Burpsuite 抓包查看通信流量

![](抓包.png)
![](查看通信流量.png)
##### 上传 phpinfo 文件的请求。
```
POST /vulnerabilities/upload/ HTTP/1.1
Host: 127.0.0.1:4090
User-Agent: Mozilla/5.0 (X11; Linux aarch64; rv:102.0) Gecko/20100101
Firefox/102.0
Accept:
text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Referer: http://127.0.0.1:4090/vulnerabilities/upload/
Content-Type: multipart/form-data; boundary=--------------------------
-326578009924940145263255955607
Content-Length: 543
Origin: http://127.0.0.1:4090
Connection: close
Cookie: PHPSESSID=ajc3suv706095nrulesqvom9g3; security=low
Upgrade-Insecure-Requests: 1
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: same-origin
Pragma: no-cache
Cache-Control: no-cache
-----------------------------326578009924940145263255955607
Content-Disposition: form-data; name="MAX_FILE_SIZE"
100000
-----------------------------326578009924940145263255955607
Content-Disposition: form-data; name="uploaded";
filename="phpinfo.php"
Content-Type: application/x-php
<?php
// Show all information, defaults to INFO_ALL
phpinfo();
?>
-----------------------------326578009924940145263255955607
Content-Disposition: form-data; name="Upload"
Upload
-----------------------------326578009924940145263255955607--
```

### 实验二：DVWA - Vulnerability: File Upload - Medium

#### 步骤一

##### 1. 尝试上传 Web Shell，发现上传失败。
![](上传webshell失败.png)
##### 2. 查看源码，查找过滤规则。发现对于文件类型做出了限制，要求必须是"image/jpeg" 或者 "image/png"。
![](查看源码.png)
```php
<?php
if( isset( $_POST[ 'Upload' ] ) ) {
// Where are we going to be writing to?
$target_path = DVWA_WEB_PAGE_TO_ROOT .
"hackable/uploads/";
$target_path .= basename( $_FILES[ 'uploaded' ][ 'name' ]
);
// File information
$uploaded_name = $_FILES[ 'uploaded' ][ 'name' ];
$uploaded_type = $_FILES[ 'uploaded' ][ 'type' ];
$uploaded_size = $_FILES[ 'uploaded' ][ 'size' ];
// Is it an image?
if( ( $uploaded_type == "image/jpeg" || $uploaded_type ==
"image/png" ) &&
( $uploaded_size < 100000 ) ) {
// Can we move the file to the upload folder?
if( !move_uploaded_file( $_FILES[ 'uploaded' ][
'tmp_name' ], $target_path ) ) {
// No
echo '<pre>Your image was not uploaded.</pre>';
}
else {
// Yes!
echo "<pre>{$target_path} succesfully uploaded!
</pre>";
}
}
else {
// Invalid file
echo '<pre>Your image was not uploaded. We can only
accept JPEG or PNG images.</pre>';
}
}
?>
```

##### 3. 在 Burpsuit 的 Repeater 中，将请求头中的 Content-Type: application/x-php修改为 Content-Type: image/png，再次尝试发送上传 Web Shell 的请求。
![](修改类型后send.png)
![](成功.png)

### （扩展）实验三：DVWA - Vulnerability: File Upload - High

#### 1. 尝试上传 Web Shell，发现上传失败。
![](上传失败.png)
#### 2. 查看源码，查找过滤规则。发现对于文件后缀做出了限制，要求必须是jpg、jpeg 或者 png，文件大小必须小于100000字节
```php
File Upload Source
vulnerabilities/upload/source/high.php
<?php
if( isset( $_POST[ 'Upload' ] ) ) {
// Where are we going to be writing to?
$target_path = DVWA_WEB_PAGE_TO_ROOT .
"hackable/uploads/";
$target_path .= basename( $_FILES[ 'uploaded' ][ 'name' ]
);
// File information
$uploaded_name = $_FILES[ 'uploaded' ][ 'name' ];
$uploaded_ext = substr( $uploaded_name, strrpos(
$uploaded_name, '.' ) + 1);
$uploaded_size = $_FILES[ 'uploaded' ][ 'size' ];
$uploaded_tmp = $_FILES[ 'uploaded' ][ 'tmp_name' ];
// Is it an image?
if( ( strtolower( $uploaded_ext ) == "jpg" || strtolower(
$uploaded_ext ) == "jpeg" || strtolower( $uploaded_ext ) == "png" ) &&
( $uploaded_size < 100000 ) &&
getimagesize( $uploaded_tmp ) ) {
// Can we move the file to the upload folder?
if( !move_uploaded_file( $uploaded_tmp, $target_path )
) {
// No
echo '<pre>Your image was not uploaded.</pre>';
}
else {
// Yes!
echo "<pre>{$target_path} succesfully uploaded!
</pre>";
}
}
else {
// Invalid file
echo '<pre>Your image was not uploaded. We can only
accept JPEG or PNG images.</pre>';
}
}
?>
```
#### 3. 代码通过 getimagesize( $uploaded_tmp ) 函数，取了图片文件的大小，也就是说，上传的文件必须符合图片的文件头信息。因此，需要将webshell防止在一个可以正常上传的图片的后面，才能通过校验。

###### 构造一个包含Web Shell的图片

- a. 创建一个图片文件并附加Web Shell代码
现有一个有效的JPEG图片文件，你可以将Web Shell代码附加到该图片文件的末尾。例如，使用一个简单的PHP Web Shell代码：
```php
phpinfo()
```
通过命令行将此代码附加到图片文件末尾：

- b. 确保文件名和扩展名正确
将生成的文件命名为符合上传要求的扩展名，如image.jpg。

#### 4. 当上传成功后，访问上传文件路径，发现显示了一张图片，上传的webshell并没有被执行，请思考这种情况应该如何解决？
![](成功显示图片.png)
可能是因为服务器配置或者文件类型解析的问题。

###### 使用包含代码的文件扩展名

有时，改变文件的扩展名会影响服务器对文件的处理方式。例如，将文件命名为OIP.php.jpg可能会在某些服务器配置中被解析为PHP代码。
```bash
mv OIP.jpg image.php.jpg
```
然后再次上传并访问：
```bash
http://localhost:4090/hackable/uploads/image.php.jpg
```
![](执行shell.png)