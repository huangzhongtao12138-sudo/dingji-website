# 旧官网迁移接手

准备日期：2026-10-19。旧后台无法登录后，用户选择先只维护新官网。以下保留作将来恢复旧站权限时的迁移方案，尚未实施。

## 目标与现状

- 用户先授权迁移，随后确认旧后台目前无法登录，并选择先只维护新官网；旧站停用与迁移均未执行。
- 百度搜索“鼎基装饰”第一页仍展示旧官网 `https://www.nj-dingji.com/`，旧站标题为“连锁店铺装修-餐饮饭店装修报价-办公室装修公司-南京鼎基装饰工程有限公司”。
- 新官网主域名继续为 `https://www.djzhuangshi.com/`，不因旧站被收录而擅自更换 canonical。
- 旧站使用 Marketingforce/珍岛建站服务；管理入口由用户在 Safari 打开，需登录后检查实际开放的重定向功能。
- 旧站 Safari 可读取正文；本机 curl HEAD 首页返回 404。切勿将 HEAD 结果单独当作旧站已下线的依据。

## 页面对应关系

下列旧路径来自 2026-10-19 Safari 中旧官网实际导航；新路径均已存在于当前生产目录。

| 旧路径 | 新网址 | 对应内容 |
| --- | --- | --- |
| `/` | `https://www.djzhuangshi.com/` | 官网首页 |
| `/p-about.html` | `https://www.djzhuangshi.com/dingji-about.html` | 关于我们 |
| `/p-a.html` | `https://www.djzhuangshi.com/dingji-about.html#capabilities` | 工厂与制造体系 |
| `/product.html` | `https://www.djzhuangshi.com/dingji-cases.html` | 业务领域 |
| `/case.html` | `https://www.djzhuangshi.com/dingji-cases.html` | 案例展示 |
| `/p-service.html` | `https://www.djzhuangshi.com/dingji-service.html` | 客户服务 |
| `/p-join.html` | `https://www.djzhuangshi.com/dingji-careers.html` | 加入我们 |
| `/p-contact.html` | `https://www.djzhuangshi.com/dingji-contact.html` | 联系我们 |
| `/p-zixun.html` | `https://www.djzhuangshi.com/dingji-consulting.html` | 咨询服务 |
| `/p-cjwt.html` | `https://www.djzhuangshi.com/dingji-faq.html` | 常见问题 |
| `/p-shfw.html` | `https://www.djzhuangshi.com/dingji-service.html` | 维修服务 |

旧新闻中心 `/article.html`、资料下载 `/p-down.html` 以及尚未核对的详情页没有确定的等价新页面，需保留或逐页核实，不批量跳到新首页。

## 实施顺序与验收

1. 优先解决新域名在百度抓取诊断中的 DNS 故障；新目标必须可被真实百度节点抓取。
2. 在旧站后台检查服务器端 301 配置能力、现有 HTTPS 与可回滚配置；先核对实际页面及路径，补齐仍有访问的旧详情页。
3. 首页及已对应旧页逐条配置到等价新页的永久重定向。旧域名的 HTTP/HTTPS、www/裸域名均须检查，避免环路。不要只通过 JavaScript 或 meta refresh 跳转。
4. 若只能通过 DNS 迁移托管，先在目标托管平台绑定并验证旧域名、准备证书与完整重定向，再调整 DNS。DNS 本身不提供按页面的 HTTP 301。
5. 保留旧站和 DNS 原始配置以便回滚；不要移除邮件 MX/TXT 等无关记录。不要把旧站备案号直接复制给新域名。
6. 实测旧首页与内页返回 301，Location 指向等价新页，新页返回 200；不存在的旧地址不得全量伪装成首页 200。
7. 在百度平台验证旧站所有权后，按实际支持的“网站改版”方式提交已上线且可抓取的对应关系，保存脱敏回执。
8. 分开记录重定向上线、百度改版接受、目标抓取、索引与品牌词展现，不把其中一步当作全部完成。

尚未完成旧站登录、配置上线及百度改版回执核验前，不得对外宣称迁移成功。
