### 内容目录
- [启动](#启动)
- [爬取P站](#爬取P站)
- [爬取API](#爬取API)

### 启动

不使用任何参数启动程序，即可开启GUI...

```shell
java -jar ACGPicDownload.jar
```

或者，你也可以直接双击运行下载的release中的`run.cmd`或`run.sh`

### 爬取P站

>由于某些众所周知的原因，在国内大陆可能无法正常访问pixiv，所以可能需要在设置页面设置代理。一般来说，代理为 `IP:端口` 的形式，`IP`一般为本机IP，即 `127.0.0.1`，而 `端口` 则需要去你的代理软件设置中寻找。

>关于如何获取代理，这里不做赘述(\*/ω＼\*)

![image](https://user-images.githubusercontent.com/73475219/210714553-e6a36dfb-3c7d-442f-9f6e-2c10f4a19cfd.png)

目前有以上的爬取功能，它们均需要 `Cookie` 才能使用，关于如何获取它们，请参见[获取Cookie](https://github.com/zxzxy/ACGPicDownload/wiki/%E8%8E%B7%E5%8F%96Cookie)

在获取完成后，点击账户旁边的 `>` ,将获取到的Cookie粘贴到 `Cookie` 文本框即可并点击添加账号即可
![image](https://user-images.githubusercontent.com/73475219/210714511-30260559-9c5b-4a90-a482-2f2a2574d5c6.png)

接下来，你可以选择需要的功能爬取。在爬取完成后，你可以选择需要的作品，并将它们 `发送到下载`

![image](https://user-images.githubusercontent.com/73475219/210714672-a35ba1bf-6f2d-484e-99b9-945af41eb0a0.png)

在 `下载` 页面，你可以以收藏数过滤作品，自定义命名方式，并将方才的作品下载保存。

![image](https://user-images.githubusercontent.com/73475219/210715016-77122afb-84bb-4cb7-8efc-e21a28fb0c30.png)

### 爬取API

进入 `抓取图片` 页面，即可开始对图片API的抓取，你可以参见[添加自定义下载源](https://github.com/zxzxy/ACGPicDownload/wiki/%E6%B7%BB%E5%8A%A0%E8%87%AA%E5%AE%9A%E4%B9%89%E4%B8%8B%E8%BD%BD%E6%BA%90)来添加自己的下载源

>若在使用时出现了问题，请先重试几次，阅读[常见问题](https://github.com/zxzxy/ACGPicDownload/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)页面。如果还是无法解决，请提交一个issue并附上你的日志文件~
