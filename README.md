# nas-packages-luci
luci for [nas-packages](https://github.com/linkease/nas-packages)

## PR HERE
有新插件则 PR 插件源码到这里： https://github.com/istoreos/istoreos-app-hub/tree/main/apps
我会一并帮大家打包为 IPK/APK 并一并提交 meta，提交插件更简单些。

其他问题到论坛：https://www.koolcenter.com

## 使用方法

### 增加feed源

```shell
echo >> feeds.conf.default
echo 'src-git nas https://github.com/linkease/nas-packages.git;master' >> feeds.conf.default
echo 'src-git nas_luci https://github.com/linkease/nas-packages-luci.git;main' >> feeds.conf.default
./scripts/feeds update nas nas_luci
./scripts/feeds install -a -p nas
./scripts/feeds install -a -p nas_luci
```

### 集成软件包

```shell
make menuconfig
```

选择软件包
```plain
LuCI --->
3. Applications --->
<*> luci-app-ddnsto.................................. LuCI support for ddnsto
<*> luci-app-linkease.................................. LuCI support for linkease
```

### 构建固件
```shell
make
```
