# 通用图库投递 1.0.2

通用图库投递是可和旧版「图库投递」并存的 SillyTavern / Luker 扩展。从魔法棒打开「通用图库投递」，选择要发送的图片，再选 Discord 帖子。新扩展拥有独立的数据和跨设备同步口令，第一次使用需要在本扩展里配置帖子和 Webhook。

## 安装

- [安装或更新 VPS 服务端](#vps-服务端)
- [下载 VPS 服务端 ZIP（1.0.1）](https://github.com/jxi94099-blip/ST-Universal-Gallery-Delivery/releases/download/v1.0.1/universal-gallery-delivery-vps-1.0.1.zip)

### 前端扩展

在酒馆打开「扩展 → 安装扩展」，粘贴下面的仓库地址。安装后刷新页面，从魔法棒打开「通用图库投递」。已安装的用户在扩展列表点「更新」。

```text
https://github.com/jxi94099-blip/ST-Universal-Gallery-Delivery
```

浏览器直连发送装前端就够了。使用 VPS 发送、监听服务器成品目录或关页后按规则发送时，再安装配套的 VPS 服务端。

### VPS 服务端

1.0.2 修复星绘在图库里的显示，只更新前端。已安装的 1.0.1 服务端可继续使用。

**Luker 用 Git 安装（推荐）**

1. 用管理员账号打开「账户 → 用户管理 → 服务端插件」。
2. 在「Git 仓库地址」粘贴下面的链接，点「安装」。如果已经通过 Git 安装了通用图库投递，在对应条目点「更新」即可。

   ```text
   https://github.com/jxi94099-blip/ST-Universal-Gallery-Delivery
   ```

3. 确认酒馆的 `config.yaml` 中已设置 `enableServerPlugins: true`，然后重启 Luker 后端。Docker 部署时重启 Luker 容器即可。
4. 刷新酒馆页面，打开「魔法棒 → 通用图库投递 → 发送网络」，选择「经 VPS 发送」并保存。之后可以在插件里用自己的 Webhook 添加或新建 Discord 帖子。

**原生 SillyTavern 或手动安装**

1. 下载 [1.0.1 VPS 服务端 ZIP](https://github.com/jxi94099-blip/ST-Universal-Gallery-Delivery/releases/download/v1.0.1/universal-gallery-delivery-vps-1.0.1.zip)，将里面的 `universal-gallery-delivery` 文件夹放进酒馆根目录的 `plugins/`。
2. 手动更新时，用解压出来的程序文件覆盖同名插件目录里的文件，并保留 `data/`。
3. 确认 `config.yaml` 中已设置 `enableServerPlugins: true`，重启酒馆后端。在通用图库投递里选择「经 VPS 发送」。

也可以下载完整项目，在 VPS 上运行 `node install-server.cjs "/酒馆根目录"`。Windows 可以双击 `Install-Server.cmd`。有管理员统一维护目标帖子的需求时，安装器支持 `--managed`。

### 安装包

- [前端扩展 ZIP](https://github.com/jxi94099-blip/ST-Universal-Gallery-Delivery/releases/download/v1.0.2/universal-gallery-delivery-extension-1.0.2.zip)适合支持导入本地扩展包的客户端，也可以将包内文件夹放进第三方扩展目录。
- [VPS 服务端 ZIP](https://github.com/jxi94099-blip/ST-Universal-Gallery-Delivery/releases/download/v1.0.1/universal-gallery-delivery-vps-1.0.1.zip)用于手动安装或更新服务端。
- [完整项目与服务端安装器](https://github.com/jxi94099-blip/ST-Universal-Gallery-Delivery/releases/download/v1.0.1/universal-gallery-delivery-1.0.1.zip)

转发沿用当前酒馆的地址和端口。通过 HTTP 使用个人 VPS 发送时，扩展使用配套的加密接口提交 Webhook。VPS 需要能连接 Discord。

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
