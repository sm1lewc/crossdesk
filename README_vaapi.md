# GitHub Actions 在线编译 VAAPI 版 CrossDesk

把耗时的编译放到 GitHub 云端，本地只需下载产物安装。同时这一步会真正编译我写的
VAAPI H.265 解码器代码——编译通过 = 代码至少在语法/接口层面是对的。

## 原理

- Fork 官方 `kunkundi/crossdesk` 仓库，加两个文件，触发一个 workflow。
- Workflow 用官方 Docker 构建镜像（Ubuntu 20.04，依赖齐全，glibc 2.31 基线），
  把 VAAPI 改造 patch 打到 minirtc 子模块上，静态编译 FFmpeg 6.1 + VAAPI，
  产出 `.deb`。
- 静态 FFmpeg 是关键：产物不依赖构建机的 `libavcodec.so`（CI 是 4.2，你的
  UOS 25 是 6.1，动态链接会 ABI 不匹配）。运行时解码走目标机的 libva + XDX130。

## 一次性准备（约 3 分钟）

1. GitHub 上 Fork <https://github.com/kunkundi/crossdesk> 到你自己的账号。

2. 在你的 fork 里，把本目录的两个文件放进去（可以用网页上传，或 clone 后复制）：

   ```
   VAAPI_H265.patch        ->  仓库根目录
   build-vaapi.yml         ->  .github/workflows/build-vaapi.yml
   ```

3. 确认 fork 里 `.github/actions/ensure-xmake` 目录存在（官方仓库自带）。

4. Commit & push。

## 触发编译

1. 打开你的 fork 页面 -> **Actions** 标签。
2. 左侧选 **Build CrossDesk with VAAPI H.265 (Linux amd64)**。
3. 点 **Run workflow**，版本号可用默认 `1.7.8-vaapi`，点绿色按钮。
4. 等待完成（首次约 30–60 分钟；GitHub Actions 免费额度，Linux runner 够用）。

## 下载与安装

1. 编译成功后，在 workflow 运行页面底部 **Artifacts** 下载
   `crossdesk-vaapi-amd64`（个 zip，内含 `.deb`）。
   - 注意：需登录 GitHub 才能下载 artifact；用手机或另一台浏览器也行。

2. 传到 UOS 25 机器，安装：

   ```bash
   sudo dpkg -i crossdesk-linux-amd64-1.7.8-vaapi.deb
   # 若提示缺依赖
   sudo apt -f install
   ```

3. 确认 VAAPI 设备权限（否则解码器探测不到，会回退 H.264）：

   ```bash
   ls -l /dev/dri/renderD*
   sudo usermod -aG render,video $USER   # 重新登录生效
   vainfo | grep -i HEVC                 # 应见 VAProfileHEVCMain ... VAEntrypointVLD
   ```

4. 启动 CrossDesk，连接 Win11，在统计面板观察：

   - 控制端解码器显示为 **VAAPI (H.265)**
   - 视频编码 H.265，目标 144fps 下帧率接近 144，延迟稳定

## 可能遇到的问题

- **编译失败**：把 workflow 的日志（红色报错那段）贴给我，我直接改 patch。
  注意静态 FFmpeg 6.1 在 Ubuntu 20.04 上编译需要 `libva-dev`，workflow 已安装；
  若报缺其它头文件，按报错补 apt 包即可。
- **download artifact 要登录**：GitHub 限制，正常现象。
- **装了但解码器还是 OpenH264**：先查 render node 权限和 `vainfo`；再确认
  被控端（Win11）编码设为 H.265 优先。
- **版本协商失败**：控制端改了版本字符串，若两端握手异常，把版本号改回官方的
  `1.7.8-1-20261201` 再编一次。

## 为什么不用原版 build.yml

原版 Linux job 强制 `--USE_CUDA=true`，且用系统 FFmpeg 4.2。我们需要关掉 CUDA、
静态编译 FFmpeg 6.1 并注入 patch，所以单独写了一个 workflow，不动官方流程。
