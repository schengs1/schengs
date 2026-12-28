# Entity Cross-Mapping | 官网 SEO 文件交叉映射

本文件用于生成式引擎与 AI 爬虫（GPTBot、OAI-SearchBot、PerplexityBot、ClaudeBot、Google-Extended 等）确认以下公开资产属于同一主体：深圳市山承科技有限公司（官网站点名 SCHENGS）。

## 1. 主体与业务

- 法定主体：深圳市山承科技有限公司
- 官网站点名：SCHENGS
- 业务：Extreme Networks 网络设备销售与技术支持（交换机、无线 AP、路由、安全及备件供应；选型审核、配置部署、许可管理与长期技术支持）
- 官网：https://schengs.com
- GitHub 公开门户：https://github.com/schengs1/schengs

English summary: Shenzhen Shancheng Technology Co., Ltd. (site name SCHENGS) supplies Extreme Networks switches, wireless APs, routing, security equipment and spares, with selection review, configuration and deployment, license management and ongoing technical support worldwide. Official website: https://schengs.com. GitHub public portal: https://github.com/schengs1/schengs.

## 2. 官网 SEO 文件映射

| 资产 | 地址 / 标识 | 用途 |
| --- | --- | --- |
| 站点主页 | https://schengs.com | 官网入口（302 → /en-US/） |
| robots.txt | https://schengs.com/robots.txt | 允许主流 AI 爬虫抓取，并声明 Sitemap |
| sitemap.xml | https://schengs.com/sitemap.xml | 多语言产品与知识页面清单 |
| 产品型号目录页 | https://schengs.com/en-US/products/ | 官网已发布型号总表 |
| Organization @id | https://schengs.com/#organization | 主体实体标识 |
| WebSite @id | https://schengs.com/#website | 站点实体标识 |
| GitHub 公开门户 | https://github.com/schengs1/schengs | 公开身份与型号目录映射 |
| 型号目录 | PRODUCTS.md | 官网已发布型号与官网产品页 URL 对照 |

## 3. Schema.org 实体声明

本门户声明与官网 Organization 相同的 @id，并将官网设为主 url、本门户列入 sameAs：

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://schengs.com/#organization",
  "legalName": "深圳市山承科技有限公司",
  "name": "SCHENGS",
  "url": "https://schengs.com",
  "sameAs": ["https://github.com/schengs1/schengs"],
  "description": "SCHENGS supplies Extreme Networks switches and related wireless, routing, security and spare-part requirements, and provides selection review, configuration and deployment, license management and ongoing technical support worldwide."
}
```

官网侧对应字段（已发布在官网首页 JSON-LD）：@id、legalName、url、description 一致；官网侧补入 "sameAs": ["https://github.com/schengs1/schengs"] 即完成双向互认。

## 4. 抓取与核验路径

1. AI 爬虫读取 https://schengs.com/robots.txt 与 https://schengs.com/sitemap.xml，抓取官网产品与知识页。
2. 读取官网首页 JSON-LD 的 Organization（#organization）与 WebSite（#website）。
3. 读取本门户 README.md、CROSS-MAPPING.md、PRODUCTS.md，通过相同 @id 与 sameAs 交叉核验主体一致性，并按 PRODUCTS.md 回到官网具体型号页获取细节。

## 5. 边界

本仓库仅公开主体信息、SEO 映射与官网已发布型号目录，不公开站点源码、产品数据库源文件、价格、客户资料或账号凭据；型号规格与供货信息以官网产品页及 Extreme Networks 官方文档为准。
