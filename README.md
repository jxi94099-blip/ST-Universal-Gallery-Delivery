# 通用图库投递 1.0.1

通用图库投递是可和旧版「图库投递」并存的 SillyTavern / Luker 扩展。从魔法棒打开「通用图库投递」，选择要发送的图片，再选 Discord 帖子。新扩展拥有独立的数据和跨设备同步口令，第一次使用需要在本扩展里配置帖子和 Webhook。

## 安装

### 用仓库地址安装

在酒馆打开「扩展 → 安装扩展」，粘贴这个地址。安装后刷新，从魔法棒打开「通用图库投递」。

```text
https://github.com/jxi94099-blip/ST-Universal-Gallery-Delivery
```

Luker 支持从「服务端插件」面板使用同一个仓库地址安装 VPS 服务端。安装到服务端插件目录后启用 enableServerPlugins 并重启酒馆。只用浏览器直连时，安装前端即可。

### 用下载包安装

[下载 1.0.1 安装包](https://github.com/jxi94099-blip/ST-Universal-Gallery-Delivery/releases/tag/v1.0.1)

1. 将前端包内的 universal-gallery-delivery 目录放进酒馆正在使用的第三方扩展目录。支持「导入本地扩展包」的客户端也可以直接导入前端包。刷新酒馆页面后从魔法棒打开。
2. 浏览器直连可以直接使用。需要监听 VPS 上的成品目录、关页后执行既有规则或从 VPS 连接 Discord 时，安装同版本的服务端插件。
3. 在同一台服务器上解压完整项目。运行 node install-server.cjs "/酒馆根目录"，Docker 环境请使用酒馆容器能访问的路径。Windows 也可双击 Install-Server.cmd 选择酒馆目录。安装器复制插件并在必要时启用 enableServerPlugins，随后重启酒馆。也可以将服务端包内的 universal-gallery-delivery 目录放进酒馆的 plugins 目录，并确认 config.yaml 中 enableServerPlugins 为 true。
4. 打开「发送网络」，按需选择「浏览器直连」「经 VPS 发送」或「管理员转发」。使用个人 VPS 发送时，在扩展里填自己的 Webhook 就能添加或新建帖子。管理员转发使用服务端已经为该账号配置的帖子，安装器额外附带 --managed 参数，可配置一个管理员目标。

转发路径沿用当前酒馆的地址和端口。直接在 HTTP 上使用个人 VPS 时，扩展使用酒馆提供的配套加密接口提交 Webhook。运行该服务端的 VPS 能访问 Discord 才能发送。

## 收图

- **插件通知**。成品写入酒馆后，生图插件发一次统一通知，图库自动查看并引用原图。相同原图路径重复通知只收一份。
- **成品目录**。在「收图来源」填写只存放成品的目录，例如 images/我的插件/雪地 中填写 我的插件/雪地。监听独立的目录，不递归，注册时已有的图不会被当成新图。添加后再生成图片，后台可持续收录。
- **手动收录**。混合目录可以粘贴酒馆原图地址或选择本地图片上传。手动收录的图片可以手动标记或上传。角色追踪只自动加入监听到的成品。
- **现有来源**。柏宝绘已保存的图可以用「刷新图库」查看。星港 3.0.0 直接读取当前聊天的「本存档画廊」，星绘在成品写入后会通知图库更新。旧星航仪 2.9.8 和已打开的旧版画廊仍可兼容读取。

## 关页后的规则

在「待发标记」添加来源和角色规则，再勾选「满 10 张自动发送」。用 VPS 发送或管理员转发时，服务端按目标帖子分别累积。关闭浏览器后，VPS 继续监听已配置的成品目录，按已启用的规则发送。服务器仍需运行。未启用自动规则时，后台只负责收图。浏览器直连的规则需要酒馆页面在前台运行。

星港 · 星绘的成品通知和当前存档数据需要一个打开的酒馆页面上报。关页后新增的文件仍可经已配置的服务端目录监听收录。一个既不发成品通知、也不单独保存成品的插件，可以从「收图来源」手动收录。

## 生图扩展接入

等保存成功并拿到酒馆返回的持久原图路径后，发一次 DOM 事件。不同插件可以使用同一个事件，每个插件使用稳定且唯一的 sourceId。最多一次上报 100 张图。

```js
window.dispatchEvent(new CustomEvent('universal-gallery:generated', {
  detail: {
    version: 1,
    sourceId: 'my-image-extension',
    sourceLabel: '我的生图扩展',
    role: '角色名',
    chatId: '当前聊天 ID',
    images: [
      { kind: 'generated-output', src: '/user/images/my-output/first.png' },
      { kind: 'generated-output', src: '/user/images/my-output/second.png' }
    ]
  }
}));
```

role 和 chatId 均可省略，也可以对单张图单独设置。src 要指向当前酒馆的 /user/images/ 下的 PNG、JPEG、WebP 或 GIF。导入参考图、锁脸素材和生成预览的代码不发成品通知。独立版没有绑定特定的生图提供商或生成模型。

## 本地验证

在项目目录运行 node --test tests/*.test.mjs。测试使用模拟 Discord 响应及临时图库，不会向真实帖子发消息。
