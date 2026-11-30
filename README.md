# 时光大爆炸 · iOS 全内置壳子

把 H5 客户端全部打进 App 内，启动时用本地 HTTP 服务加载，不依赖在线缓存。

- 页面地址：`http://127.0.0.1:<随机端口>/index.html`
- 静态资源：App 包内 `client/` 目录
- 登录 / 区服接口：本地服务转发到 `http://43.143.67.119`
- WebSocket：由登录响应中的 `wsAddress` 直连 `ws://43.143.67.119/ws`

## 构建

仓库本身不含 1.6G 资源，构建时从部署服务器拉取 `client-assets.zip`，然后：

1. `xcodebuild` 编译未签名 App
2. 把 `client/` 拷进 `.app`
3. 打包成 `ShiguangDabaozha.ipa`
4. 作为 GitHub Actions artifact 上传

触发方式：推送 `main` 分支，或手动运行 `Build unsigned IPA` workflow。

## 本地构建（macOS）

```bash
curl -L -o client-assets.zip http://43.143.67.119/download/client-assets.zip
unzip -q client-assets.zip
xcodebuild -project ShiguangApp.xcodeproj -target ShiguangApp \
  -configuration Release -sdk iphoneos SYMROOT="$PWD/build" \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="" build
APP=build/Release-iphoneos/ShiguangApp.app
cp -R client "$APP/client"
mkdir -p Payload && cp -R "$APP" Payload/ShiguangApp.app
zip -qry ShiguangDabaozha.ipa Payload
```

产物是**未签名 IPA**，用轻松签 / 爱思助手 / 企业签自行签名后安装。
