### 内容目录
- [启动](#启动)
- [爬取P站](#爬取P站)
- [爬取API](#爬取API)
- [自定义背景](#自定义背景)

### 启动

不使用任何参数启动程序，即可开启GUI...

```shell
java -jar ACGPicDownload.jar
```

或者，你也可以直接双击运行下载的release中的`run.cmd`或`run.sh`

### 爬取P站

![image](https://user-images.githubusercontent.com/73475219/205305771-0e4f2ee2-7be8-4e7a-987e-dd04b1078096.png)

目前有以上的爬取功能，它们均需要 `Cookie` 才能使用，关于如何获取它们，请参见[获取Cookie](https://github.com/zxzxy/ACGPicDownload/wiki/%E8%8E%B7%E5%8F%96Cookie)

在获取完成后，将获取到的Cookie粘贴到某一功能的 `Cookie` 文本框即可，程序会自动临时保存你的 `Cookie` 并在关闭后删除, 你也可以选择直接永久保存到本地，但是会有[一定的安全风险](https://github.com/zxzxy/ACGPicDownload/wiki/%E8%8E%B7%E5%8F%96Cookie#%E6%B3%A8%E6%84%8F)

![image](https://user-images.githubusercontent.com/73475219/205306610-aa4ee2a4-9d15-4299-9e79-1568705614c8.png)

在爬取完成后，你可以选择需要的作品，并将它们 `发送到下载`

![image](https://user-images.githubusercontent.com/73475219/205306931-106e48d4-694f-49e9-9fc5-e2caab2dd975.png)

在 `下载` 页面，你可以将方才的作品下载保存

![image](https://user-images.githubusercontent.com/73475219/205307158-1fa528cd-d05d-4b6a-8999-c6420d15d698.png)

### 爬取API

进入 `抓取图片` 页面，即可开始对图片API的抓取，你可以参见[添加自定义下载源](https://github.com/zxzxy/ACGPicDownload/wiki/%E6%B7%BB%E5%8A%A0%E8%87%AA%E5%AE%9A%E4%B9%89%E4%B8%8B%E8%BD%BD%E6%BA%90)来添加自己的下载源

### 自定义背景

程序会从满足以下条件的图片中选取一张作为背景：
- 长宽比应在 `1.6 ~ 3.2` 之间
- `*.png` 或 `*.jpg`
- 放在 `bg` 文件夹中

如果没有任何一张满足，那么会使用默认背景


