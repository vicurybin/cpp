# Hello World C++项目

这是一个简单的C++ Hello World项目，已配置好CMake构建系统和VSCode调试环境。

## 构建和运行

### 使用VSCode

1. 打开项目文件夹
2. 按F5开始调试（这将自动构建并运行程序）

### 手动构建

```bash
mkdir -p build
cd build
cmake ..
make
./HelloWorld