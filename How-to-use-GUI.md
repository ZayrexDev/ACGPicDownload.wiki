### Contents
- [Launching](#Launching)
- [Fetching pixiv](#Fetching-pixiv)
- [Fetching API](#Fetching-API)
- [Custom Background](#Custom-Background)

### Launching

You can launch the GUI without any arguments...

```shell
java -jar ACGPicDownload.jar
```

### Fetching pixiv

![image](https://user-images.githubusercontent.com/73475219/205307566-360f5ab4-ceb3-4d43-8efb-fabd28a78975.png)

There're these functions that are available now, they ann require `Cookie` to run. See [Get Cookie](https://github.com/zxzxy/ACGPicDownload/wiki/Get-cookie) to get to know how to get them.

When you got the cookie, you can paste it into the `Cookie` field, the program will save it temporarily. You can also click the button beside to save the cookie on your computer, but this may put your account under [risk](https://github.com/zxzxy/ACGPicDownload/wiki/Get-cookie#attention)

![image](https://user-images.githubusercontent.com/73475219/205308224-23d17fee-77a6-4cbd-a553-1cd3c4c9ee76.png)

After fetching, you can click `Send to Download` to send them to download page

![image](https://user-images.githubusercontent.com/73475219/205308549-32296a5f-4ed2-4986-9d82-f15b853e8953.png)

In the download page, you can save the artworks

![image](https://user-images.githubusercontent.com/73475219/205308755-66b8eb2c-fa8a-4b42-b876-5a0d6709dd29.png)

### Fetching API

Enter `Fetch Pictures` page to fetch picture APIs. See [Add custom sources](https://github.com/zxzxy/ACGPicDownload/wiki/Add-custom-sources) to add your own source.

### Custom Background

The program will randomly choose one of the pictures satisty these conditions below:
- 1.6 < width \ length  < 3.2
- `*.png` or `*.jpg`
- In the `bg` folder

If there isn't any pictures, the program will use its default background.

如果没有任何一张满足，那么会使用默认背景




