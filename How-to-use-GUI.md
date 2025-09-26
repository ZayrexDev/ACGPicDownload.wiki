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

There're these functions that are available now, they require you to login to Pixiv account to run. Click the button on the
right side of account area to open account manager, where you can add and change Pixiv accounts.

We currently support 2 ways to login, which are:
- Login via built-in browser

  By clicking the button on the left, the program will open a built-in browser page, where you should login to your
  Pixiv account in any methods. After logged in, the browser will close and the program will try to login automatically.

  > If you encountered any issue logging in, please try another way to login.
  > Login through this method may cause your login sessions elsewhere to be deleted.

- Manully enter cookie

  Enter the cookie and click the button next to it to login. Please see another page in wiki for steps to get cookie.

<img width="1000" height="625" alt="PixPin_2025-09-26_23-19-03" src="https://github.com/user-attachments/assets/73fd4bc1-ff47-4d4e-9923-491d0173eaa1" />

After fetching, you can click `Send to Download` to send them to download page

<img width="1000" height="625" alt="PixPin_2025-09-26_23-23-16" src="https://github.com/user-attachments/assets/f07ed522-bbee-4fb2-b5fa-fadc9f277dc7" />

In the download page, you can save the artworks

<img width="1000" height="625" alt="PixPin_2025-09-26_23-23-30" src="https://github.com/user-attachments/assets/1c6abe4e-94fa-4cc3-b283-8cfbcc3cd5e5" />

### Fetching API

Enter `Fetch Pictures` page to fetch picture APIs. See [Add custom sources](https://github.com/zxzxy/ACGPicDownload/wiki/Add-custom-sources) to add your own source.




