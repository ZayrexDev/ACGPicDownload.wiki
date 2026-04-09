## 爬取Pixiv

Pixiv 相关的命令还正在制作中。

目前可以在[这里](https://deepwiki.com/ZayrexDev/ACGPicDownload/3.2-pixiv-command-and-sub-commands#pixiv-command-sub-commands)查看已经完成功能的用法。

## 爬取API

要爬取API，需要使用 fetch 指令。

#### 用法:

```shell
java -jar ACGPicDownload.jar fetch [参数]
```

#### 参数列表:

|              参数名               |                          描述                           |
| :-------------------------------: | :-----------------------------------------------------: |
|          --list-sources           |                 列出所有已配置的下载源                  |
|       -s, --source 下载源名       |   设置需要使用的源，若为空，使用配置下的第一个下载源    |
|       -o, --output 保存路径       |         设置下载目录，若为空，则默认为当前目录          |
| --arg key1=value1,key2=value2,... |      自定义URL里的某些参数。 详细请参见[url](#url)      |
|      -m, --max-thread 线程数      | 设置同时下载的最大文件数,如果不给出线程数，则视为无限制 |
|         -t, --times 次数          |   指定抓取的次数(不建议设置，可能会触发api的数量限制)   |
|             -f,--full             | 同时下载图片的返回json，会保存为与图片同名的json文件下  |
|     -p,--proxy 代理地址:端口      |                设置下载与抓取使用的代理                 |

## 再具体些...?

### 直接运行
你可以直接使用命令行运行 ACGPicDownload.jar ，这会使用默认的 lolicon 源...

```
>java -jar ACGPicDownload.jar

[Fetch] Fetching pictures from https://api.lolicon.app/setu/v2?r18=0&num=1 ...
[Fetch] Got 1 pictures!
[Fetch] Downloading (文件名) to (保存目录) from (下载连接) ...
```

当运行完成后，你就可以在程序目录下找到下载完成的图片。

### 添加参数

1. 首先，使用 `--list-sources` 查看可用的下载源...

    ```shell
    >java -jar ACGPicDownload.jar --list-sources

    [Fetch] Name      |  Description                                                |  URL

    [Fetch] lolicon   |  Picture from Lolicon API (api.lolicon.app)                 |  https://api.lolicon.app/setu/v2?{r18=$r18}{&num=$num}{&keyword=$keyword}{&tag=$tag}

    [Fetch] dmoe      |  Picture from Dmoe API (dmoe.cc)                            |  https://www.dmoe.cc/random.php

    [Fetch] mirlkoi   |  Picture from MirlKoiAPI (api.iw233.cn)                     |  https://iw233.cn/api.php?sort=random&type=json{&num=$num}
    ......
    ```

   > 如果你是第一次运行并且没有配置 `sources.json`
   >，那么在执行一次与下载源有关的操作时，程序将会自动复制默认的 `sources.json` 到程序目录。

2. 设置自定义参数

    1. 首先，确定下载源

       我们将会在这个例子中使用 `lolicon` 下载源。

    2. 自定义参数

       在 `lolicon` 下载源中，url里面包含的 `{&num=$num}` 等即为参数块。具体配置可见图源的地址。 我们暂且决定将 `num` 设置为 5。
       并且，我们希望程序下载到程序目录下的 `pic` 文件夹...

    3. 运行

       根据我们的选择，图源使用 `lolicon`，将 `num` 设置为 5，下载到程序目录下的 `pic`
       文件夹，则应该分别加上如下的参数:`-s lolicon`,`-o pic`,`--arg num=5`
       那么我们应该这样运行：

         ```shell
         >java -jar ACGPicDownload.jar -s lolicon -o pic --arg num=5

         [Fetch] Fetching pictures from https://api.lolicon.app/setu/v2?r18=0&num=5 ...
         [Fetch] Got 5 pictures!
         [Fetch] Downloading (文件名1) to (保存目录) from (下载连接1) ...
         [Fetch] Downloading (文件名2) to (保存目录) from (下载连接2) ...
         [Fetch] Downloading (文件名3) to (保存目录) from (下载连接3) ...
         [Fetch] Downloading (文件名4) to (保存目录) from (下载连接4) ...
         [Fetch] Downloading (文件名5) to (保存目录) from (下载连接5) ...
         ```

       当程序运行完成后，你将会看到在程序目录下新增了5张新下载的图片~