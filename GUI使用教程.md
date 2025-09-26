### 内容目录
- [启动](#启动)
- [爬取P站](#爬取P站)
- [爬取API](#爬取API)

### 启动

不使用任何参数启动程序，即可开启GUI...

```shell
java -jar ACGPicDownload.jar
```

在启动时可能会出现一些红字，忽略即可。

### 爬取P站

>由于某些众所周知的原因，在国内大陆可能无法正常访问pixiv，所以可能需要在设置页面设置代理。一般来说，代理为 `IP:端口` 的形式，`IP`一般为本机IP，即 `127.0.0.1`，而 `端口` 则需要去你的代理软件设置中寻找。

>关于如何获取代理，这里不做赘述(\*/ω＼\*)

![image](https://user-images.githubusercontent.com/73475219/210714553-e6a36dfb-3c7d-442f-9f6e-2c10f4a19cfd.png)

目前有以上的爬取功能，它们均需要登录Pixiv账户才能使用。点击账户右边的按钮即可打开 账户选择/添加账户 页面，在下侧可以选择登录方式。
目前支持两种登录方式，它们分别是：
- 通过内置浏览器登录

  点击按钮，在接下来的对话框中确定，之后将会打开一个程序提供的浏览器窗口。
  在这个窗口中通过任意方式登录成功后，窗口将自动关闭，同时程序将尝试自动使用获取的数据登录。

  > 若在登录过程中出现问题，请尝试使用其他方法登录。
  > 使用这个方法登录可能会让你在其他地方的登录掉线。

- 手动输入Cookie登录

  手动输入Cookie后点击添加账号按钮即可登录。Cookie的获取方法请参见Wiki中的另外一篇文章。

<img width="1000" height="625" alt="PixPin_2025-09-26_23-11-50" src="https://github.com/user-attachments/assets/130a0f26-c434-4189-8f8f-a7191a4ea14c" />

接下来，你可以选择需要的功能爬取。在爬取完成后，你可以选择需要的作品，并将它们 `发送到下载`

![image](https://user-images.githubusercontent.com/73475219/210714672-a35ba1bf-6f2d-484e-99b9-945af41eb0a0.png)

在 `下载` 页面，你可以以收藏数过滤作品，自定义命名方式，并将方才的作品下载保存。

![image](https://user-images.githubusercontent.com/73475219/210715016-77122afb-84bb-4cb7-8efc-e21a28fb0c30.png)

### 爬取API

进入 `抓取图片` 页面，即可开始对图片API的抓取，你可以参见[添加自定义下载源](https://github.com/zxzxy/ACGPicDownload/wiki/%E6%B7%BB%E5%8A%A0%E8%87%AA%E5%AE%9A%E4%B9%89%E4%B8%8B%E8%BD%BD%E6%BA%90)来添加自己的下载源

>若在使用时出现了问题，请先重试几次，阅读[常见问题](https://github.com/zxzxy/ACGPicDownload/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)页面。如果还是无法解决，请提交一个issue并附上你的日志文件~
