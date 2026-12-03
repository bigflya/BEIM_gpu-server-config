# BEIM_gpu-server-config
GPU Server Configuration


1. TrtConvertTools.exe为前端的转换页面，可以两步完成onnxx 到engine的转换；



添加不同显卡的GPU流程：
1. 下载仓库的GpuTrtService.exe和GpuTrtServiceManagerUI.exe程序；
2. 在含有显卡且链接局域网的设备上，找到TenserRT的所在目录，在TenserRT/bin/目录保存    GpuTrtService.exe 和GpuTrtServiceManagerUI.exe。
3. 打开GpuTrtServiceManagerUI.exe  并启动服务，此时就会将服务GPU服务增加进来；
4. 查看电脑ip，并告知bigfly进行ip更新；
