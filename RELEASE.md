# 发版流程（每次出新版本照这个走）

## 1. 打包

```
cd 排班日历源码
./build.sh <versionCode> <versionName>
```

versionCode 必须比上一版大（当前 43 / 5.1）。

## 2. 核对包

```
export PATH="$PWD/jdk-17.0.13+11/bin:$PWD/bt/android-14:$PATH"
apksigner verify --print-certs 排班日历.apk | grep SHA-256
# 期望 89736d2fd0edec336c724c3776e0e8700b9a02dcb6dc73784f3bd2061745fd4e
cp 排班日历.apk ../排班日历_v<版本>.apk
python3 ../release_check.py
```

## 3. 拿 APK 公网直链

把 APK 发进对话或传到对象存储，拿到直链。

## 4. 改 version.json（本仓库 main 分支）

- versionCode：等于第 1 步的数字（关键）
- versionName：等于第 1 步的名字
- size：release_check.py 打印的 size
- urls[0]：新的直链，旧的必须换掉
- notes：这次改了什么

## 5. 刷缓存

```
curl "https://purge.jsdelivr.net/gh/ALHK7/paiban-update@main"
```

## 6. 自测

```
curl -s "https://raw.githubusercontent.com/ALHK7/paiban-update/main/version.json?t=$(date +%s)" | head -5
curl -sL -o /tmp/x.apk "<新直链>" && md5sum /tmp/x.apk
```

json 的 versionCode 要等于包里的，md5 要和本地一致。

## 7. 手机验证

旧版本 App → 设置 → 检查更新 → 应弹「有新版本 vX.X」→ 下载安装。

## 防线

- App 下载完会读包内 versionCode 与 json 比对，不一致直接拒绝安装（5.1 起）
- 本文件 + 工程里的《发版流程.md》是外部记录，不依赖记忆
- release_check.py 打印 versionCode / versionName / size / md5，照着填

## 同步用的私有仓库

`ALHK7/paiban-backup`，备份文件 `backup.txt`，App 走 GitHub Contents API 读写。
