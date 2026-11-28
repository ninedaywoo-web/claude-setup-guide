# Google 账号准备与两步验证

本阶段位于**手机网络验收与美区 Apple ID 准备之后、下载官方 Claude App 之前**。此时手机独享节点与美区 App Store 均已就绪，客户缺号时优先推荐直接下载美区 **Gmail App** 免费新建注册账号，同时保留买现成号作为省时／兜底方案。

**默认配图带做：**购买分支收到账号资料时按「账号字段 → 2FA 取码 → Google 回填」一次展示三张原图并给出 `https://2fa.run/`。客户后续说不会或没看懂，运行 `python3 scripts/workflow.py guide --topic google_register`、`--topic google_materials` 或 `--topic google_2fa` 重发对应指引。

## 1. 先确认是否有可用 Google 账号

进入 `google` 阶段先单独问一句原话：**「您有一个现在能正常登录的 Google／Gmail 账号吗？」**
- **已有可用账号**（含从未使用过 Claude 的自有 Gmail）：提交 `account_origin=self_used`、`google_account_status=available` 直接复用，进入 `app` 下载官方 Claude App（如该号关联的 Claude 曾被封，先确认是否另有可用 Google 账号）。
- **没有可用账号**：按客户原话提交 `google_account_status=unavailable`，同条回复并列给出「**方案一：手机 Gmail App 自己免费注册（推荐）**」与「**方案二：直接购买现成号（相对省时但风控可能比较多）**」并询问客户选择：

> **方案一（推荐）：手机下载美区 Gmail App 自己免费注册**
> 现在手机独享网络和美区 Apple ID 都已经配好了，在配好网络的手机端直接注册通常不需要多余验证，零成本、账号完全归您本人掌控，风控风险相对更低。操作步骤：
> 1. 确认手机小火箭保持连接且处于「全局代理」状态；
> 2. 打开已登录美区 Apple ID 的 App Store，搜索并下载 **Gmail**（谷歌邮箱官方 App，认准开发者 Google）；
> 3. 打开 Gmail App，点击「登录」→「Google」→「创建账号（个人用途）」；
> 4. 按页面填写信息新建注册账号，注册完成后请妥善保存自己的邮箱和密码。
> （安卓用户保持手机节点全局连接后，直接打开手机里的 Gmail App 或系统设置添加 Google 账号新建注册。如现场万一弹出手机号或二维码验证过不去，随时改走方案二买现成号即可。）
>
> **方案二（相对省时）：直接购买现成 Google 账号**
> 买现成谷歌账号相对省时间，但**外购谷歌账号的风控情况可能比较多**，商家库存与验证也存在不确定性，下单前以您现场打开页面的实际价格、库存和售后说明为准：
> - 首选 [GmailBuy](https://gmailbuy.com/)：推荐 **[【新号】全新美国谷歌账号(首登不弹二维码验证，推荐，不支持GV)](https://gmailbuy.com/home/goods.html?id=18&sid=18)**。
> - 备选 [出海91](https://chuhai91.cc/)：也有谷歌精品老号等套餐可选。
>
> **买完先保存资料，等下一步下载好官方 Claude App 后，把宝贵的“第一次登录”直接留给手机 Claude App**（因为谷歌风控不确定，新号第一次登录往往最顺畅、最容易直接登进去）。

- **客户在手机自己注册完成**：提交 `account_origin=newly_registered` 与 `google_account_status=available`，无需展示买号 2FA 资料图，直接进入 `app` 下载官方 Claude App。
- **客户选择购买渠道**：记录 `purchase_channel=gmailbuy` 或 `chuhai91` 并沿用。Google 账号用于登录 Claude，美区 Apple 账号用于 App Store 下载与内购；电脑端日后沿用同一个 Google 账号。

## 2. 手机 Gmail App 自己免费注册（推荐）

在已配好手机独享节点和美区 Apple ID 的情况下，按下面四步直接注册自己的全新 Google 账号：
1. **确认手机代理在线**：检查 iPhone／iPad 上的 Shadowrocket（小火箭）保持开启，且「全局路由」为「代理」（安卓保持全局代理连接）。
2. **下载美区 Gmail App**：打开已登录美区 Apple ID 的 App Store，搜索 **Gmail**（开发者为 Google），免费下载安装（美区 Apple ID 养号期间正常下载免费软件完全没问题，不付款即可）。
3. **点击新建注册账号**：打开 Gmail App，点「登录」→「Google」→「创建账号」→「个人用途」。
4. **填写并保存账号资料**：按页面提示填写姓名、生日、邮箱地址与密码，完成后记好自己的邮箱地址、密码与备用信息。注册完成后告知 AI，直接进入下一步下载官方 Claude App。

如果现场偶发弹出手机号或二维码验证且当前无法通过，直接切换下方第 3 节（GmailBuy）或第 4 节（出海91）购买现成账号即可。

## 3. GmailBuy：从商品列表到查订单（购买首选）

打开 [GmailBuy](https://gmailbuy.com/) 或直达 **[【新号】全新美国谷歌账号(首登不弹二维码验证，推荐，不支持GV)](https://gmailbuy.com/home/goods.html?id=18&sid=18)**（认准 `id=18&sid=18` 本页，区分相邻带 `2FA,` 的档位），点「购买」核对现场价格、库存与售后，自行设置并记好查单用的「查询密码」。客户找不到图时用 `guide --topic gmailbuy` 重发。

![GmailBuy 商品列表、详情和查单操作示意](../assets/step-guides/gmailbuy-shop.png)

## 4. 出海91：三步购买（购买备选）

客户选定出海91时，首次回复一次给齐下面三张原图和链接（找图用 `guide --topic chuhai_purchase`），按客户当前页实时价格与库存挑选：

1. **注册出海91购物网站账号**：打开[出海91注册页](https://chuhai91.cc/auth/register)，填写自己能收信的常用邮箱（QQ 邮箱也可以）与网站密码，完成邮箱验证登录（已有账号直接登录）。
   ![出海91注册页：填写自己的邮箱与网站登录密码](../assets/chuhai91/01-register.png)
2. **进入分类**：左侧展开 **「Google 谷歌账户」→「谷歌精品老号」**，或直达[谷歌精品老号分类](https://chuhai91.cc/categories/premium-aged-google-accounts)。
   ![商品分类：Google 谷歌账户下面选择谷歌精品老号](../assets/chuhai91/02-google-aged-category.png)
3. **优先选「美国 IP 创建／注册」的老号**：查看商品详情说明，按当前在售价格与库存选标注清晰、有货的档位完成付款并保存订单资料。
   ![商品详情：核对美国IP创建说明，再看当前价格、库存和数量](../assets/chuhai91/03-us-ip-product.png)

## 5. 购买渠道收到账号资料后：看懂字段与 2FA 取码

客户选择购买并收到资料时，提交 `account_origin=purchased` 与 `google_account_status=available`，同条回复完整展示：
- **首登时机原因**：先把邮箱、密码、恢复邮箱、2FA 密钥（如有）保存好，不要先去普通网页登邮箱，把第一次登录留给下一步的手机官方 Claude App。
- **2FA 大白话科普与入口**：2FA 验证码是每 30 秒刷新一次的 6 位动态数字密码，「2FA 密钥」是生成它的种子；推荐使用 **[2FA 取码工具：https://2fa.run/](https://2fa.run/)** 照图取码（手机本机身份验证器导入密钥后面有条件再配即可）。
- **嵌入下方三张原图**（展示后提交 `materials_explained=true` 与 `materials_images_shown` 继续进入 `app` 下载官方 Claude App）。

![原订单字段与2FA密钥位置图解](../assets/google-account/01-order-original.png)

| 字段 | 用途 |
| --- | --- |
| Google 邮箱 / 登录密码 | 登录 Google 时填写的账号与密码 |
| 恢复邮箱／密保邮箱 | Google 要求恢复邮箱核验时使用 |
| 2FA 密钥 | 一长串字母数字，用于生成 6 位动态两步验证码（按商家字段标注识别，字段顺序因商品而异） |

## 6. 手机登录出现两步验证时怎么操作

![原2FA取码网页图解](../assets/google-account/02-2fa-original.png)

![原Google验证码回填示意](../assets/google-account/03-google-code-original.png)

手机网络验收完成后，在官方 Claude App 点 Google 登录输入账号密码；若弹出身份验证器验证码：
1. 在已配好的电脑 AdsPower 环境打开 [2FA 取码工具：https://2fa.run/](https://2fa.run/)。
2. 在上方 **JS实现** 区域由客户本人粘贴订单标注的 **2FA 密钥**（去掉分组空格，保留完整字母数字）。
3. 点击 **「点击获取验证码」** 读取 **「当前验证码」**，在倒计时结束前填回手机 Google 页面（快过期等下一组）。
4. 若页面要求短信、恢复邮箱或备用码，按页面实际验证方式完成。账号串、密码、密钥与验证码均由客户自己保管与填写，进度仅记录账号准备和验证状态。
