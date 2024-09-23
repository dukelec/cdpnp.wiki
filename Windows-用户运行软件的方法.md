1. 使用下面的 git 命令下载 cdpnp 软件，不带 `--recurse-submodules` 参数会漏下载 pycdnet 子目录的内容。

`git clone --recurse-submodules https://github.com/dukelec/cdpnp.git`

也可以在网页上打包下载 cdpnp 项目，另外再通过网页下载 pycdnet 项目，手动把下载的 pycdnet 替换掉 cdpnp 目录下的同名空目录。

之所以这么繁琐，是因为 github 有毛病，网页下载不知道自动把子库也打包下载。

2. 没有安装 python 的话，需要安装一下，然后通过 pip 命令安装依赖包。

要确保安装 python 3.8 以上版本，下载地址： https://www.python.org/downloads/

打开 windows cmd 窗口（非 python 窗口），输入以下命令安装依赖库：

`pip install pythoncrc websockets pyserial u-msgpack-python aiohttp opencv-python scipy`

![Screenshot_2024-09-23_13-11-36](https://github.com/user-attachments/assets/3f221a5f-e125-4a4d-97a1-d41befd31498)


3. 打开下载好的 cdpnp 目录：

![Screenshot_2024-09-23_12-57-46](https://github.com/user-attachments/assets/19d21e2b-a7af-4912-8bff-dbc01d125b16)


4. 在路径输入框输入 cmd 然后敲回车：

![Screenshot_2024-09-23_12-58-10](https://github.com/user-attachments/assets/a74443a3-17c7-454c-a318-a04cccb4d5b3)


5. 在弹出的命令行窗口执行以下命令，然后敲回车：

`python pnp_main.py -d`

![Screenshot_2024-09-23_12-59-26](https://github.com/user-attachments/assets/0c9fd06d-ad3b-4803-ab9f-b873343ea892)


6. 然后按照提示在浏览器中打开 http://localhost:8900 网址（请使用主流浏览器）。

![Screenshot_2024-09-23_13-07-09](https://github.com/user-attachments/assets/0a307753-553b-4522-b92e-2f0d77fe4ffe)

 摄像头窗口要点这个 Enable 选框才会打开。
