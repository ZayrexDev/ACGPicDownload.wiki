>The naming rules are similar to the one in [Add custom sources](https://github.com/zxzxy/ACGPicDownload/wiki/Add-custom-sources#namerule). What differs from which is that you don't have to give a extension name.

You can use `{sometext$varname}` to use values from the artwork (You can trun on `Download full result`and check in the json file) to name the files and folders.

Here's some common values to use
|   Name   |   Description   |
|:--------:|:---------------:|
|    id    |   Artwork PID   |
|   title  |  Artwork title  |
|     p    |   Current page  |
|pageCount |    Total page   |
|uploadDate|   Upload date   |
| userName |   Author name   |
|  userId  |   Author UID    |

Here's some examples:
|       File naming rule       |Multi page rule|   Folder naming rule   |Result|
|:----------------------------:|:-------------:|:----------------------:|:-------:|
|         {$id}{_p$p}          |   Separated   |          {$id}         |![image](https://user-images.githubusercontent.com/73475219/206080387-63dc5dd6-7c56-4799-a75f-6d2b7b88c54e.png)|
|         {$id}{_p$p}          |    Together   |           None         |![image](https://user-images.githubusercontent.com/73475219/206080450-01f944cb-adb8-4128-b4b4-8d515e39326b.png)|
|{PID-$id}{ by $userName}{-p$p}|   Separated   |{PID-$id}{ by $userName}|![image](https://user-images.githubusercontent.com/73475219/206080847-f32d82d7-87fd-48e1-aa7b-ae728b0fb29e.png)|