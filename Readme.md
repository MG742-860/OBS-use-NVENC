# OBS does not have NVENC 
to solve the problem of incompatibility of NVENC API in low driver versions.

Operation steps: 
1. Download and install the latest version of OBS Studio. 
2. Make sure you have installed the driver, as long as it works properly. 
3. Check the API of your driver version, for example, mine is 12.0. 
4. Find the corresponding SDK package. 
   1. Visit web to download: [https:developer.nvidia.comvideo-codec-sdk-archive](https:developer.nvidia.comvideo-codec-sdk-archive) 
   2. Select the SDK package corresponding to your driver version for download (you can ask AI about the maximum API supported by your driver version). 
   3. Unzip the downloaded SDK package 
5. find the nvEncodeAPI.h file in the "\interface" folder. Replace the nvEncodeAPI.h of this project with the nvEncodeAPI.h you need. 
6. Compile to obtain OBs-nvenc-test.exe.
7. Copy it and replace OBs-nvenc-test.exe in the obs directory (in ~\ OBs-studio \bin\ 64-bit \)


# OBS没有NVENC
解决了在低驱动版本下NVENC API不兼容的问题：

操作步骤：

1. 下载并安装最新版本的OBS Studio。
2. 确保你安装了驱动，只要能正常用
3. 查询你驱动版本的API，比如我的是12.0
4. 找到对应的SDK包
   1. 访问![https://developer.nvidia.com/video-codec-sdk-archive](https://developer.nvidia.com/video-codec-sdk-archive)
   2. 选择你驱动版本对应的SDK包下载(你可以问ai你的驱动版本最高支持的API)
   3. 解压下载的SDK包，在interface文件夹下找到nvEncodeAPI.h文件
5. 将你需要的nvEncodeAPI.h替换此项目的nvEncodeAPI.h
6. 编译获取obs-nvenc-test.exe
7. 将其复制并替换obs目录下的obs-nvenc-test.exe（在~\obs-studio\bin\64bit\）