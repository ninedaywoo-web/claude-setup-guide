# Apple 账号、礼品卡与内购｜客户交付版

进入阶段时一次展示本阶段适用的全部原图（`workflow.py guide` 主题：`apple_store`、`gift_alipay`、`gift_official`、`gift_redeem`、`claude_app`、`claude_subscribe`），按[统一控制层](17-workflow-controller.md)逐步提交观察；手机订单与当前账号 Pro 权益确认后展示收尾说明完成交付。

## 默认路线：先准备美区 Apple 账户

这套 iPhone 礼品卡订阅路线使用美区 Apple 账户：已有账户直接沿用，核对是长期自用老号，还是新注册／刚接手的账号；没有账户时并列提供自己注册与购买（[出海91](https://chuhai91.cc)／[xintaikeji](https://xintaikeji.eu.org/)，优先选使用时间较长的美区老号），由客户选择并保持当前可用网络。新号拿到后立即展示下方约两天等待提醒，仅在 App Store 登录一次（绝不登 iCloud）；缺小火箭时本组检查提前在手机代理阶段完成并复用同一起点。

## 搞一个外区 Apple ID

按您选择的账号准备方式继续。

### 自己注册美区 Apple 账户

零成本，账号从头到尾都是你自己的，这点最重要。

有个细节很多人不知道：在 appleid.apple.com 注册外区号，经常遇到“此时无法创建你的账户”，怎么试都不行。换成 iCloud.com 的入口，成功率高很多。注册过程中保留 Codex 当前能用的网络。遇到网页错误先按实际提示排查。

步骤很简单：打开 iCloud.com，点“登录”，再点“创建你的 Apple 账户”。

邮箱：准备一个从没绑过 Apple ID 的，163 或 QQ 邮箱都行。

地区选择美国，姓名按本人资料填写。

出生日期按本人真实信息填写；账户可用功能以对应年龄条件为准。

![](../assets/images/apple/01.jpg)

手机号：直接选 +86 填自己的国内号码。一个号码能绑的 Apple ID 数量有限，别拿同一个号反复注册一堆账号。

注册好后我们就是一个 「美国地区」的 Apple ID了🎉

邮箱验证码和短信验证码都过了，号就有了。这些信息自己记好，尤其是密码和注册邮箱，丢了找回会很麻烦。

![](../assets/images/apple/02.jpg)

### 已有闲置账号：按需改区

手上有不用的旧号可以这么干。改区的路径是 App Store → 头像 → 点自己的名字 → 国家/地区 → 更改国家或地区。

![](../assets/images/apple/03.jpg)

![](../assets/images/apple/04.jpg)

最大的难点是付款方式那一栏经常只有信用卡，没有“无”的选项。

![](../assets/images/apple/05.jpg)

我当时是开了加速器（UU 里有 App Store 的专项加速），刷了几次才出现“无”。

![](../assets/images/apple/06.jpg)

选“无”之后要填一个格式正确的地址，美国电话是 3 位区号加 7 位号码。

![](../assets/images/apple/07.jpg)

![](../assets/images/apple/08.jpg)

有两点要提前知道：账户里有剩余余额或者还有生效中的订阅时，是改不了区的，得先把余额花完、订阅取消；另外改区之后，账单地址会影响之后的计税

### 选择购买美区账户

如果您选择购买，使用上面的渠道准备美区账户，拿到后核对密码与恢复方式，按商家说明接手账户，再只在 App Store 登录。

## ⚠️ 最重要的一条：外区号绝对不要登 iCloud

这是我见过后果最严重的坑，必须单独拿出来说。

**外区号只能在 App Store 里登录，千万不要登到“设置 → Apple 账户 / iCloud”里。**

系统级的 iCloud 关系到手机的激活锁。你要是在这里登了一个自己控制不了的号（买来的号尤其危险），哪天这个号被锁、被改密码，你的手机可能连激活锁都解不开，数据也跟着搭进去。

正确的登录方式：

打开 App Store，点右上角头像；

拉到最底下，点“退出登录”；

回到顶部，用外区号登录；

如果弹出提示，让你绑定手机或升级双重认证，点 “其他选项” → “不升级”。

![](../assets/images/apple/09.jpg)

还要说一句，App Store 登外区号，并不影响你手机本身的 iCloud 同步、照片备份这些功能，两边互不干扰。

## 充值和订阅前，先确认 Apple 账户情况

网络与时区定位检查完成后，确认美区 Apple 账户来源（已有记录直接复用）：

> 网络检查已经完成。这套 iPhone 礼品卡订阅路线使用美区 Apple 账户，您已经有了吗？这个账号是您一直自用的老号、新注册，还是刚买／刚接手的？

记录 `account_origin`（`self_used`／`newly_registered`／`purchased`，后两项统一按新号处理）。新号立即在客户对话中独立加粗展示以下提醒：

### 🔴 新 Apple ID：先登录 App Store，等待约两天再充值

> **新买或新注册的 Apple ID，强烈建议先等约两天，再充值、订阅！**
>
> **先在您自己的手机 App Store／“媒体与购买项目”成功登录一次，保留该商店账号正常使用约两天，期间暂不充值、不买礼品卡，也不购买付费 App 或订阅（正常下载几个免费软件如 Gmail 等完全可以，这正是正常养号使用）。不要登录或替换手机的 iCloud。**
>
> **根据实际交付反馈，刚拿到账号就立即充值、付款，更容易遇到苹果购买限制。一旦受限，可能需要联系苹果人工客服，常见还要等待 72 小时才能重试，很耽误时间；具体时长以本次客服答复为准。**

按账户实际情况推进：
- **长期自用老号**：核对余额后直接继续。
- **新注册或刚接手未满两天**：确认手机 App Store 首次登录时间（以此为起点，无需专门买东西或反复登出），默认建议等约两天；客户明确选择现在继续时记录选择推进。
- **新号已满约两天**：沿用原记录直接继续，不重新计时。
- **提示无法完成购买**：立即转[Apple 购买受限人工支持](07-apple-purchase-support.md)，由 Codex 协助联系客服并记录重试时间。

## 买礼品卡，给账户充钱

账户与等待安排就绪后，按客户选择的渠道充值（已有足够余额直接跳过充值）：

### 官方渠道订阅礼品卡（最稳定可靠）

外区账户靠余额消费，礼品卡就是给余额充值用的。

有双币信用卡的话，去苹果美国官网买。 注意是 apple.com，不是 apple.com.cn。在页面底部 Shop and Learn 里找到 Gift Cards，点 Buy。需要注意的几点：

配送方式一定选 Email。 选成 Mail 会给你寄实体卡，那就尴尬了。

金额选自定义（Other）。 最低 10 美元。订阅一个月 Pro 或 Plus 建议多充一点，原因后面讲。

![](../assets/images/apple/10.jpg)

收件邮箱填你自己的，至少核对两遍。 兑换码就发到这里，填错了追回很麻烦。

![](../assets/images/apple/11.jpg)

账单地址直接填信用卡的真实地址。 招行、浦发这些银行的双币卡，我和身边朋友都用过，能正常付款。

![](../assets/images/apple/12.jpg)

一般几十分钟到一小时内能收到邮件。没收到的话先翻垃圾箱，还没有就去订单页面点重新发送，或者联系苹果客服。

![](../assets/images/apple/13.jpg)

### 2. 支付宝购买礼品卡（首推：备忘录直达小程序）

需要购买礼品卡时，首推支付宝小程序，直接按下面的备忘录链接进入。我的建议是：挑口碑好、有售后的平台，别贪那几块钱的差价去找来路不明的小店。先完成账户检查和等待安排，准备充值时再购买礼品卡；卡密拿到后按本次充值流程兑换，兑换前别截图发给任何人。

![](../assets/images/apple/14.jpg)

**iPhone 操作：**复制下面完整链接 → 打开「备忘录」并新建一条 → 粘贴链接 → 点备忘录中的链接 → 提示打开支付宝时点「打开」。看到支付宝内的礼品卡页面就完成入口步骤，接着选择美区与所需金额，购买后按下方原教程兑换。原图用于辨认小程序和商品，入口直接用这个链接：[https://render.alipay.com/p/s/i/?scheme=alipays%3A%2F%2Fplatformapi%2Fstartapp%3FappId%3D2021001165662428%26page%3Dpages%252Fredirect%252Fredirect%253FappId%253D2021003191605547%26enbsv%3D0.2.2507280946.43%26chInfo%3Dch_share__chsub_CopyLink%26fxzjshareChinfo%3Dch_share__chsub_CopyLink%26apshareid%3DA6364F5A-E354-477C-A944-0B4A1390FC24%26shareBizType%3DH5App_XCX%26shareTimestamp%3D1772934191191](https://render.alipay.com/p/s/i/?scheme=alipays%3A%2F%2Fplatformapi%2Fstartapp%3FappId%3D2021001165662428%26page%3Dpages%252Fredirect%252Fredirect%253FappId%253D2021003191605547%26enbsv%3D0.2.2507280946.43%26chInfo%3Dch_share__chsub_CopyLink%26fxzjshareChinfo%3Dch_share__chsub_CopyLink%26apshareid%3DA6364F5A-E354-477C-A944-0B4A1390FC24%26shareBizType%3DH5App_XCX%26shareTimestamp%3D1772934191191)

### 礼品卡兑换 ✅

兑换： App Store → 头像 → 先确认登的是外区号 → “兑换电子礼品卡或代码” → 手动输入 16 位代码。兑换完回到头像页，邮箱下面就能看到余额。

![](../assets/images/apple/15.jpg)

这里说一下为什么要多充一点。美国的订阅费是标价加上当地销售税，实际扣款可能比 20 美元多一点。我第一次就栽在这里：只充了整 20 美元，结果付款失败，白白折腾半天。所以余额最好留一点富余，心里有底。

## 在 App 里订阅

**手机首次登录 Claude 或在 App 里订阅前，先完成[手机网络配置](02-browser-iphone.md#2-手机端codex-配合-iphone-镜像配置网络)和[登录前自检](06-before-login.md)，这是继续操作前的必检步骤。**默认优先由 Codex Computer Use 操作 iPhone 镜像导入同一服务器节点；镜像不可用时按排查记录切为手动合并步骤带做。小火箭「全局路由」选「代理」，开启 VPN，再单独验收手机实际出口、三站评分、IPv6／DNS、排除路由和 App 请求路径（手机阶段不做断线测试），同时按[设置路径](02-browser-iphone.md#23-电脑和手机时区定位设置)完成电脑／手机时区和对应平台的定位权限设置，复查并运行[登录前衔接脚本](06-before-login.md#登录前衔接脚本)。电脑通过、礼品卡已到账或 VPN 图标出现，都不能代替手机检查。适用项未完成时先补齐；客户暂缓时保存待办，恢复后继续补齐。

网络、时区和定位检查完成后，读取本章美区 Apple ID、等待安排与客户选择记录与余额／礼品卡状态。选择等待的账户按记录继续等待；长期自用老号、建议等待已完成或明确选择现在继续的账户，保持手机节点开启，下载官方 Claude App，使用 Google 账号登录并继续订阅。

保持节点开启，从 App Store 下载或打开 Anthropic 官方 Claude App；此前的重装建议只在开场说明，不在这里重复安排。

下载的时候一定要看开发者。 Claude 的开发者是 Anthropic，ChatGPT 的是 OpenAI。App Store 里山寨套壳的应用非常多，名字、图标都做得很像，有的还会诱导你订阅高价会员，我身边就有人中过招。

![](../assets/images/apple/16.jpg)

在手机官方 Claude App 使用 Google 登录，必要的账号字段与两步验证见 [Google 账号准备](08-google-account.md)。美区 Apple ID 等待安排与客户选择已确认、环境配置完成后，直接进入手机 Pro 订阅；客户主动选择免费体验时再安排。

默认先推荐 Pro，标价 20 美元／月，不建议首次直接订 Max；金额与税费按实际页面核对。找到升级入口，选 Pro，会弹出苹果原生的支付窗口。付款前看两眼：扣款账户是不是你的外区号，付款来源是不是账户余额。确认没问题，双击侧边键刷脸，权益基本是秒开。ChatGPT Plus 的流程一模一样。

![](../assets/images/apple/17.jpg)

AI 在兑换和订阅这几步主动展示对应图片，按实际手机页面逐步带做。付款后核对 App Store 订单和当前手机 Claude 账号的 Pro 权益，两项确认后结束交付。手机主要用于首次登录和订阅，后续在电脑的 Claude 桌面端或 CLI 使用；网页登录与授权使用 AdsPower。

## 提示“无法完成购买”怎么办

新注册或刚改区的号，第一次付款偶尔会失败，提示 Cannot Complete Purchase。遇到这种情况先别急着弃号，按下面几步排查：

先自查。余额够不够（别忘了税）？登的是不是正确的账号？设置里的“屏幕使用时间”有没有限制 App 内购买？这几项我都中招过。

自查都没问题，进入[Apple 购买受限：Codex 带办人工支持](07-apple-purchase-support.md)。用户希望代办时，由 Codex 操作本机 Chrome，优先走 **Get Support → App Store → Subscriptions & Purchases → Unable to purchase → Continue → Get more help → Live Chat**，按当前页面选择对应入口；备用入口和完整聊天流程见该章。

![](../assets/images/apple/18.jpg)

![](../assets/images/apple/19.jpg)

用英文说清楚情况就行，不用写得很复杂，意思到了就好：

I’m trying to purchase a subscription in the App Store, but I receive "Cannot Complete Purchase." Could you please review the purchase attempt and check whether there is a purchase restriction on my Apple Account?

我在 App Store 订阅时出现“无法完成购买”的错误。请帮我复核这次购买尝试，并查一下账户是否有购买限制。付款来源和余额核实后，再补充对应事实。

Codex 负责起草、读取并回复客服消息，用户负责登录、登录验证码、Support PIN 的生成和输入，以及本人核验。沟通用用户确认的事实，具体分工与可复制提示词见[人工支持章节](07-apple-purchase-support.md)。

客服可能要求一个 4 位数的 Support PIN。保留聊天窗口，另开 [account.apple.com](https://account.apple.com/)，用户登录同一个账户，在页面底部找到 Support PIN → Generate PIN，并亲自将 PIN 输入当前官方客服聊天窗口。随后由 Codex 继续沟通，问清处理结果、等待时长与起点、期间的购买安排和到期跟进方式。常见经验为 72 小时，具体按本次客服确认安排；记录明确的重试日期与时区，付款后再核对权益。

联系支持时使用账户持有人的真实资料；自己注册或购买的账号，都按当前账户与客服要求完成本人核验。

