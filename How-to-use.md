## GUI

Launch the program without any parameter to open GUI...

```shell
java -jar ACGPicDownload.jar
```

Or you can also use `run.cmd` or `run.sh` in the releases to run.

## Command line

### Subcommand fetch

Download picture from specific source.

#### Usage

```shell
java -jar ACGPicDownload.jar fetch [参数]
```

#### Arguments

|             Argument              |                                                   Description                                                    |
| :-------------------------------: | :--------------------------------------------------------------------------------------------------------------: |
|          --list-sources           |                                               List all the sources                                               |
|     -s, --source source_name      |        Set the source to use. If it's not set, then the program will use the first source in the config.         |
|  -o, --output output_dictionary   |         Set the output dictionary. If it's not set, the program will use the dictionary of the program.          |
| --arg key1=value1,key2=value2,... |                              custom the argument in the url. Please see[url](#url)                               |
|      -m, --max-thread count       | The the max count of download progress at the same time. If count is not given then the count will be unlimited. |
|         -t, --times times         |                         Set times to fetch(**Not Recommended**, may trigger API limits)                          |
|             -f,--full             |        Download and save the image's json file to the json file that has the same name as the image file         |
|     -p, --proxy address:port      |                                    Set the proxy of fetching and downloading                                     |

### Subcommand schedule

Schedule commands.

#### Usage

- Enter `schedule` mode with initial command

  ```shell
  >java -jar ACGPicDownload.jar schedule [arguments] [fetch command to run]
  Schedule>
  ```

- Only enter `schedule` mode

  ```shell
  >java -jar ACGPicDownload.jar schedule
  Schedule>
  ```

In `schedule` mode, you can use the commands below:

| Command                    |              Description               |
| -------------------------- | :------------------------------------: |
| add \<argument> \<command> |            Add fetch event             |
| del \<EventID>             |             Delete a event             |
| list                       |            List all events             |
| start                      | Exit `schedule` mode and start running |

Arguments in `schedule` mode

|               Argument               |                         Description                          |
| :----------------------------------: | :----------------------------------------------------------: |
|      --interval,-i \<interval\>      | Set the interval between running, for example `10s` and `2m` |
| --max-times, -m \<max times to run\> |                   Set the max time to run                    |

## <span id="simple-tutorial">...to be more specific?</span>

### Run directly

You can run ACGPicDownload.jar directly, in this case, program will use default `Lolicon` source...

```shell
>java -jar ACGPicDownload.jar

[Fetch] Fetching pictures from https://api.lolicon.app/setu/v2?r18=0&num=1 ...
[Fetch] Got 1 pictures!
[Fetch] Downloading (FileName) to (OutputDir) from (Link) ...
```

When the program is done, you should be able to find the picture under the program's folder.

### <span id="add-argument">Add arguments</span>

If you want to add some customize argument, then you can follow these steps...

1. First, use `--list-sources` to see all the sources...

    ```shell
    >java -jar ACGPicDownload.jar --list-sources

    [Fetch] Name      |  Description                                                |  URL

    [Fetch] lolicon   |  Picture from Lolicon API (api.lolicon.app)                 |  https://api.lolicon.app/setu/v2?{r18=$r18}{&num=$num}{&keyword=$keyword}{&tag=$tag}

    [Fetch] dmoe      |  Picture from Dmoe API (dmoe.cc)                            |  https://www.dmoe.cc/random.php

    [Fetch] mirlkoi   |  Picture from MirlKoiAPI (api.iw233.cn)                     |  https://iw233.cn/api.php?sort=random&type=json{&num=$num}

    [Fetch] yande     |  Picture from Yande (yande.re)                              |  https://yande.re/post.json?{limit=$limit}{&tag=$tag}{&page=$page}

    [Fetch] konachan  |  Picture from Konachan (konachan.com)                       |  https://konachan.com/post.json?{limit=$limit}{&tag=$tag}{&page=$page}

    [Fetch] btstu     |  Picture from btstu (api.btstu.cn)                          |  https://api.btstu.cn/sjbz/api.php?lx=dongman&format=images

    [Fetch] r10086    |  Picture from r10086 (img.r10086.com)                       |  https://api.r10086.com/img-api.php?type=%E5%8A%A8%E6%BC%AB%E7%BB%BC%E5%90%881

    [Fetch] mtyqx     |  Picture from mtyqx (api.mtyqx.cn)                          |  https://api.mtyqx.cn/tapi/random.php

    [Fetch] eee.dog   |  Picture from eee.dog (www.eee.dog/tech/rand-pic-api.html)  |  https://api.yimian.xyz/img?type=moe{&r18=$r18}

    [Fetch] xiaowai   |  Picture from xiaowai (api.ixiaowai.cn)                     |  https://api.ixiaowai.cn/api/api.php

    [Fetch] vvhan     |  Picture from vvhan (api.vvhan.com)                         |  https://api.vvhan.com/api/acgimg

    [Fetch] tenapi    |  Picture from tenapi (tenapi.cn)                            |  https://tenapi.cn/acg
    ```

   ...As you can see, there's twelve sources available.

   > If it's the first time running, or you haven't config `sources.json` yet, then the program will copy default `sources.json` to its path.

2. Add custom arguments

    1. First, choose a source

       We'll use `lolicon` source in this case.

    2. Custom arguments

       In the `lolicon` source, the `{num=$num}` and other variable is arguments. As for them, you can see the source's page
       to know more. We are setting `num` to 5 in this case.
       What's more, we want the program to download to `pic` folder ...

    3. Run

       According to our choices, the source is `lolicon`, `num` is 5, download to `pic` folder, the arguments should be
       like:`-s lolicon`,`-o pic`,`--arg num=5`
       So, we need to run like this:

         ```shell
         >java -jar ACGPicDownload.jar -s lolicon -o pic --arg num=5

         [Fetch] Fetching pictures from https://api.lolicon.app/setu/v2?r18=0&num=5 ...
         [Fetch] Got 5 pictures!
         [Fetch] Downloading (FileName1) to (OutputDir) from (Link1) ...
         [Fetch] Downloading (FileName2) to (OutputDir) from (Link2) ...
         [Fetch] Downloading (FileName3) to (OutputDir) from (Link3) ...
         [Fetch] Downloading (FileName4) to (OutputDir) from (Link4) ...
         [Fetch] Downloading (FileName5) to (OutputDir) from (Link5) ...
         ```

       When it's done, you should be able to see 5 images under the `pic` folder.

### Schedule command

1. If you want to schedule command, then please see [`Add arguments`](#add-argument) to get your command first.

2. Next, enter `schedule` mode

    ```shell
    >java -jar ACGPicDownload.jar schedule
    Schedule>
    ```

3. If we want to run our command every 10m, run 20 times in total, then we should add `-i 10m` and `-m 20` . So, our
   event should be like `-i 10m -m 20 -s lolicon -o pic --arg num=5`

4. Last add `add` in front of the event to add a event, then use `start` to run.

  ```shell
  >java -jar ACGPicDownload.jar schedule
  Schedule>add -i 10m -m 20 -s lolicon -o pic --arg num=5
  [Schedule] Event added. ID = 0
  Schedule>start
  [Schedule|0|114514] Fetching pictures from https://api.lolicon.app/setu/v2?r18=0&num=5 ...
  [Schedule|0|114514] Got 5 pictures!
  [Schedule|0|114514] Downloading (FileName1) to (OutpuDir) from (Link1) ...
  [Schedule|0|114514] Downloading (FileName2) to (OutpuDir) from (Link2) ...
  [Schedule|0|114514] Downloading (FileName3) to (OutpuDir) from (Link3) ...
  [Schedule|0|114514] Downloading (FileName4) to (OutpuDir) from (Link4) ...
  [Schedule|0|114514] Downloading (FileName5) to (OutpuDir) from (Link5) ...
  [Schedule|0|114514] [Event end]
  ```