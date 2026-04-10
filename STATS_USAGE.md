# XrayR Cloudflare 轻量级安装量统计服务部署指南

> **说明**：本教程用于指导您如何利用 Cloudflare Workers + KV 搭建属于您自己的 **“零成本、全时可用”** XrayR 安装量统计平台。并且考虑到 `.workers.dev` 域名在国内不互通，教程也介绍了绑定自定义防墙域名的步骤。

## 1. 在 Cloudflare 创建数据库（KV 名字空间）

1. 登录 [Cloudflare 控制台](https://dash.cloudflare.com/)
2. 在左侧菜单往下滚动到底部，找到 **【存储和数据库 / Storage & Databases】** 大类，展开后点击 **【KV】**。
3. 点击页面右上角的蓝色按钮 **【创建命名空间 / Create a namespace】**。
4. 给空间起个名字：填入 `INSTALL_COUNTER`，点击 **添加**。

## 2. 创建并部署统计代码 (Workers)

1. 回到左栏菜单找到 **【计算 / Compute】**，点击进入 **【Workers 和 Pages】**，点击创建进入创建页面后点击 **【创建 Worker】**。
2. 名字随便起（例如 `xrayr-counter`），点击右下角 **部署 (Deploy)**。
3. 部署完成后，点击 **编辑代码 (Edit Code)**，将右侧代码框内容全选删除，然后粘贴以下代码：

```javascript
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    const path = url.pathname;
    
    // 监听特定路径进行递增计数
    if (path === '/counter_xrayr') {
      const key = `count_xrayr`;
      let currentCount = await env.INSTALL_COUNTER.get(key);
      currentCount = parseInt(currentCount) || 0;
      currentCount += 1;
      
      await env.INSTALL_COUNTER.put(key, currentCount.toString());
      return new Response("OK", { status: 200 }); // 返回OK，隐藏具体数值
    }
    
    // 查询总装机量的后门路由
    if (path === '/show_my_stats') {
       const xrayrCount = await env.INSTALL_COUNTER.get("count_xrayr") || 0;
       return new Response(`XrayR 脚本累计安装量: ${xrayrCount} 次`);
    }

    return new Response('Not Found', { status: 404 }); // 其它路由拉黑
  },
};
```
4. 点击右上方蓝色 **部署 (Deploy)** 保存代码。

## 3. 将数据库授权给刚写的代码

1. 退出代码编辑器，回到该 Worker 的设置主页。
2. 点击上方的 **设置 (Settings)** 选项卡，然后点击侧面的 **变量和机密 (Variables and Secrets)**。
3. 页面**向下滚动**，直到看到 **【KV 命名空间绑定 (KV Namespace Bindings)】**。
4. 点击 **添加绑定 (Add binding)**：
   - **变量名称 (Variable name)**：必须**精确填入大写的** `INSTALL_COUNTER`
   - **KV 命名空间 (KV namespace)**：在下拉列表中选中您第一步创建的数据库名称。
5. 点击 **保存并部署 (Save and deploy)**。

---

## 4. 解决国内访问超时报错 (绑定独立域名)

由于 `workers.dev` 提供的默认子域名在大陆早已被防火长城全面封锁，国内用户调用安装脚本时发请很容易报错 `curl: (28) Operation timed out`（虽然不会挂掉脚本，但统计功能会失效）。

**防封锁的办法就是绑定您自己未被墙的域名：**
1. 确保您在 Cloudflare 里托管了一个可用域名。
2. 在该 Worker 的配置主页面中找到 **触发器 (Triggers)** 选项卡。
3. 找到第一个区块 **【自定义域 / Custom Domains】**，点击 **添加自定义域**。
4. 填入您自己想要的二级子域名（例如：`tongji.你的域名.com`）。点击确认添加。
5. 等待几十秒，Cloudflare 会自动为您生成域名证书和解析即可生效。

## 5. 最后工作：修改 XrayR 源码！

当一切准备就绪后，直接进入您的 `install.sh` 安装脚本的底层，在最末尾更改您的网络请求代码。
（在您的域名生效后，请把下方 `[换成您的二级防墙域名URL]` 删除并填入新网址）。

请注意，结尾加上了 `> /dev/null 2>&1`。这样不管将来发生什么不可抗拒的恶劣网络条件，它都不会在 SSH 端给客户冒红字报错。可以说是最专业的处理办法。

```diff
- curl -fsS --max-time 10 "https://api.v-50.me/counter_xrayr" || true
+ curl -sS --max-time 10 "https://[换成您的二级防墙域名URL]/counter_xrayr" > /dev/null 2>&1 || true
```
