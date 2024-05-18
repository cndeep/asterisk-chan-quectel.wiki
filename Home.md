一.编译安装<br>
  1.依赖<br>
  1.安装<br>
  <pre><code>$ ./bootstrap
  $ ./configure --with-astversion=16.20
  $ make
  $ make install
  copy quectel.conf to /etc/asterisk</code></pre>
***
二.4G dongle测试<br>
|厂商    |型号        |固件 |接口                                    |中国移动|中国联通|中国电信|备注|
|:----: |:----:|:----:|:----:|:----:|:----:|:----:|:----:|
|Quectel|EC20 CEFAG  |    |audio=/dev/ttyUSB1<br>data=/dev/ttyUSB2|Yes|Yes|?|电信4G不能收发短信|
|Quectel|EC20 CEFDG  |    |audio=/dev/ttyUSB1<br>data=/dev/ttyUSB2|Yes|Yes|?|电信4G不能收发短信|
|Yuga   |CLM920_CN3  |    |audio=/dev/ttyUSB1<br>data=/dev/ttyUSB2|Yes|Yes|?|电信4G不能收发短信|
|Simcom |sim7600     |    | | | | |缺少模块测试|
|Fibocom|NL668_CN   |    | | | | |无语音|
<br>
注：
  1、只有CLM920_CN3支持三网，CLM920_CN2只支持移动联通，CLM920_CN只支持移动. 

  2、据测试EC20某些型号需刷入语音固件才支持语言  
<br>
三.模块配置<br>
四.短信转发<br>
五.常见问题<br>