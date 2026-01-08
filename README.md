# AutoDL 2x5090 波场(Tron) 9位靓号实战教程 (纯小白版)

本教程专门针对 AutoDL 2x5090 环境编写，确保支持双卡并行加速，并针对 后缀 123456789 进行了优化配置。

## 第一步：租用服务器与环境选择

1.  **租用显卡**：在 AutoDL 选择 RTX 5090，数量选择 2张。
2.  **选择镜像**：基础镜像选择 Ubuntu -> 22.04 -> PyTorch 2.1.0 (或其他包含 CUDA 12.x 的镜像)。
3.  **进入终端**：启动后点击“JupyterLab”，打开终端 (Terminal)。

## 第二步：一键安装依赖与代码修复

在终端中依次复制并运行以下命令。这些命令会自动下载代码并修复 Linux 下的兼容性问题。

```bash
# 1. 安装编译工具和 OpenCL 库
sudo apt-get update && sudo apt-get install -y g++ git libcurl4-openssl-dev ocl-icd-opencl-dev

# 2. 下载源码
git clone https://github.com/Tuniverse/Tron-Profanity-1.git
cd Tron-Profanity-1

# 3. 自动修复代码兼容性 (小白必做 ，解决 _sleep 和 _Equal 报错)
sed -i 's/_sleep(1000);/std::this_thread::sleep_for(std::chrono::seconds(1));/g' profanity.cpp
sed -i '1i #include <thread>\n#include <chrono>' profanity.cpp
sed -i 's/.compare(0, prefix.length(), prefix) == 0/ == prefix/g' Dispatcher.cpp
sed -i 's/.compare(address.length() - suffix.length(), suffix.length(), suffix) == 0/ == suffix/g' Dispatcher.cpp

# 4. 编译程序 (针对 5090 优化)
g++ Dispatcher.cpp Mode.cpp precomp.cpp profanity.cpp -o profanity.x64 -lpthread -lOpenCL -lcurl -O3
```

## 第三步：配置 9 位后缀规则

该工具使用“20字符规则”。要跑后缀 123456789，必须按以下格式创建规则文件：

```bash
# 生成规则文件：前10位占位 + 后10位(第1位任意,后9位锁定)
echo "TTTTTTTTTT*123456789" > matching.txt
```

## 第四步：启动双卡并行计算

为了防止关闭网页后程序停止，我们使用 screen 后台运行。

1.  **创建后台窗口**：
    ```bash
    screen -S tron
    ```
2.  **启动双卡计算**：
    ```bash
    # --prefix-count 0 表示忽略前缀
    # --suffix-count 9 表示锁定 9 位后缀
    # --quit-count 1 表示跑出一个就自动停止
    ./profanity.x64 --matching matching.txt --prefix-count 0 --suffix-count 9 --quit-count 1 --output result.txt
    ```
3.  **如何退出/回到窗口**：
    *   按下 `Ctrl + A`，然后按 `D`：退出当前窗口，程序继续在后台跑。
    *   输入 `screen -r tron`：随时回到窗口查看进度。

## 第五步：如何确认双卡是否在跑？

在程序运行期间，你可以再开一个终端，输入：
```bash
nvidia-smi
```
如果看到 两张 5090 的显存占用都有增加，且 GPU 利用率在 90% 以上，说明双卡并行成功！

## ⚠️ 安全警告 (必读)

1.  **验证地址**：拿到私钥后，请先导入波场钱包（如 TronLink），确认地址是否与跑出来的一致。
2.  **多签保护**：由于是在云端生成的私钥，强烈建议在使用该地址前，先进行“权限多签”操作，将 Owner 权限转给你的冷钱包地址，以防万一。
3.  **不要泄露**：result.txt 包含私钥，跑完后请立即下载并从服务器彻底删除该文件。

---

### ☕ 打赏支持
如果您觉得本教程对您有帮助，欢迎打赏支持：
**TBTWj2xKMsVtUvgqBMHi29Jfv15gFfSViP**
