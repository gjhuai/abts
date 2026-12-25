## 一、启动trojan代理

从 docker hub 下载 flutter-aio 镜像太慢，需要在linux主机上启动trojan代理。

下载trojan代理：https://github.com/p4gefau1t/trojan-go

trojan-go：在同一1080端口同时启动socks5和http代理

需要把 `client.json` 中的 `local_addr` 改为 `0.0.0.0`

```bash
docker run -d \
  --add-host=host.docker.internal:host-gateway \
  -e HTTP_PROXY=http://host.docker.internal:1080 \
  -e HTTPS_PROXY=http://host.docker.internal:1080 \
  -e NO_PROXY=localhost,127.0.0.1 \
  你的镜像名
```

`host.docker.internal` 是宿主机的地址，单有时不被docker容器识别。可用宿主机网关 IP 替代。

```bash
# 在容器内先查网关：
ip route show default

# 通常默认网桥网关是 172.17.0.1
# 测试代理是否生效
curl -x http://172.17.0.1:1080 https://www.google.com
```

## 二、开启docker代理

```bash
# 1. 创建配置目录
sudo mkdir -p /etc/systemd/system/docker.service.d

# 2. 写入代理配置文件(http)
sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf <<EOF
[Service]
Environment=HTTP_PROXY=http://127.0.0.1:1080
Environment=HTTPS_PROXY=http://127.0.0.1:1080
Environment="NO_PROXY=localhost,127.0.0.1,::1"
EOF

# 2. 写入代理配置文件(socks5)
sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf <<-'EOF'
[Service]
Environment="HTTP_PROXY=socks5://127.0.0.1:1080"
Environment="HTTPS_PROXY=socks5://127.0.0.1:1080"
Environment="NO_PROXY=localhost,127.0.0.1,::1"
EOF

# 3. 重载并重启 Docker
sudo systemctl daemon-reload
sudo systemctl restart docker

# 4. 验证配置是否生效
docker info | grep HTTP_PROXY
docker info | grep HTTPS_PROXY
docker info | grep NO_PROXY
# 或
sudo systemctl show --property=Environment docker

```

## 三、安装docker编译环境、编译apk文件

```bash
# 下载flutter-aio镜像
docker pull chiragji/flutter-aio:3.38.9

cd ~/code/github/abts-1.2.2

# 启动容器
# -it: 交互式模式运行容器
# -v $PWD:/app: 挂载当前目录到容器的/app目录
# -w /app: 设置工作目录为/app
docker run -it -v "$PWD:/app" -w /app \
  --add-host=host.docker.internal:host-gateway \
  -e HTTP_PROXY=http://host.docker.internal:1080 \
  -e HTTPS_PROXY=http://host.docker.internal:1080 \
  -e NO_PROXY=localhost,127.0.0.1 \
  chiragji/flutter-aio:3.38.9

# 编译多个平台的apk文件。且此命令生成的apk最小。
# 生成的apk文件在：/app/build/app/outputs/flutter-apk/
# app-arm64-v8a-release.apk
# app-armeabi-v7a-release.apk
# app-x86_64-release.apk
flutter build apk --release --split-per-abi

# 指定arm64平台，编译生成apk更大
flutter build apk --release --target-platform=android-arm64

```

启动并进入该容器的命令：`docker start -ai 3b9fba47a70d`

## 四、Gradle下载不完整

```bash
# 查看项目中的 Gradle 版本配置：
cat /app/android/gradle/wrapper/gradle-wrapper.properties

#手动下载gradle：
https://mirrors.cloud.tencent.com/gradle/gradle-8.14.9-all.zip

# 解压gradle：
unzip gradle-8.14.9-all.zip -d ~/.gradle/wrapper/dists/
```

## 五、flutter、gradle 网络代理

在 `docker run` 时传入 `HTTP_PROXY` 环境变量，Flutter 阶段通常可以识别，但 Gradle 阶段大概率不会自动生效，仍需单独配置。

`flutter build apk` 在执行依赖解析（`flutter pub get`）时，会读取标准的环境变量HTTP_PROXY、HTTPS_PROXY、NO_PROXY。

**Gradle代理设置：**

**方式一**：在项目的 android/gradle.properties 中写入代理配置。
如果代理是 SOCKS 类型，则用 `systemProp.socksProxyHost` 和 `systemProp.socksProxyPort`。

```ini
systemProp.http.proxyHost=127.0.0.1
systemProp.http.proxyPort=你的HTTP代理端口
systemProp.https.proxyHost=127.0.0.1
systemProp.https.proxyPort=你的HTTP代理端口
```

**方式二**：通过 docker run 传入 JVM 参数

```bash
docker run ... \
  -e GRADLE_OPTS="-Dhttp.proxyHost=127.0.0.1 -Dhttp.proxyPort=端口 -Dhttps.proxyHost=127.0.0.1 -Dhttps.proxyPort=端口" \
  ...
```
