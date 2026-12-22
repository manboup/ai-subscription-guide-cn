# 国内怎么订阅 ChatGPT Plus / Pro：自己订会卡在哪，有哪几条路

> 查证日期：2026-12-22。价格和规则以官方页面为准，本文每一节后面都给了出处。

这篇讲三件事：官方到底有哪几个付款入口；在国内自己订，每一步会卡在哪；卡住之后有哪几条路，各自要承担什么。

## 先看结论

| 你的情况 | 建议 |
| --- | --- |
| 有境外发行的信用卡、境外手机号，网络环境稳定 | 自己在网页端订，最省钱，账号完全在自己手里 |
| 有美区 Apple ID，愿意买礼品卡 | 走 iOS 内购，卡点比网页少，价格可能略高 |
| 以上都没有，但有自己的 ChatGPT 账号 | 找人代充到自己的账号 |
| 连账号都不想注册，只想马上用 | 买成品号，便宜、快，但账号不是你注册的 |

## 官方有哪些档位和入口

个人订阅目前有 Go、Plus（$20/月）和 Pro 几档，各档现价看[官方价格页](https://chatgpt.com/pricing)。

付款入口有三个，互相独立，在哪里订就要回哪里管理和取消：

1. **网页端** chatgpt.com，由 OpenAI 通过 Stripe 直接扣款。
2. **iOS App Store**，在官方 iOS 应用里内购，由 Apple 扣款。
3. **Google Play**，在官方安卓应用里内购，由 Google 扣款。

应用商店按商店账号所在地区的货币计价，还会加当地税费，所以同一档在三个入口的实付金额可能不一样。

## 自己订，会卡在哪

### 第一关：地区

OpenAI 的[支持国家和地区列表](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)里没有中国大陆、香港和澳门。在不支持的地区直接打开，会看到 `OpenAI's services are not available in your country`。同一页还写明：在列表之外的地区访问或提供访问，账号可能被封禁或停用。

这一条是后面所有卡点的根源：账号的访问环境、付款卡的发卡地、应用商店账号的地区，都要落在支持列表里。

### 第二关：付款卡被拒

网页端只收银行卡，不支持支付宝、微信和境内银联卡。国内最常见的情况是：填完卡号点订阅，页面只回一句 `Your card has been declined`，不告诉你原因。

OpenAI 在[卡被拒的说明](https://help.openai.com/en/articles/7232916-why-was-my-credit-card-declined)里列的原因，对应到国内用户大致是这几种：

- **发卡地不在支持地区。** 官方原话是付款卡必须由支持地区的银行发行。国内银行发的 Visa、万事达卡卡在这一条。
- **账单地址对不上。** 卡号、有效期、CVC 和账单地址（含邮编）要和发卡行存档的一致，随手填一个美国地址过不了。
- **银行验证没完成。** 付款时银行会弹出 3D Secure 验证。官方的排障建议是允许弹窗、关掉广告拦截和 VPN 再试，或者换浏览器、换网络。
- **银行自己拦了。** 有些银行默认拦截境外或线上交易。OpenAI 说它通常拿不到银行拒付的具体原因，所以页面上只有一句被拒，要自己去问发卡行。

官方文档之外，国内用户常遇到的还有：预付卡和部分虚拟卡第一个月能过，到自动续费时被拒。这一条是经验，不是官方说法。

### 第三关：虚拟卡

很多教程推荐开一张境外虚拟卡。它确实能解决「没有境外卡」的问题，但要算上这些成本：开卡费、充值手续费、汇率差；卡段被标记后同一张卡突然不能续费；平台停止服务时余额能不能取回。开卡前先看清平台的收费表和提现规则。

### 第四关：iOS 和 Google Play

官方 iOS 应用没有在中国大陆区 App Store 上架。要走内购，需要一个地区在支持列表里的 Apple ID（常见的是美区），再往里充值：

- Apple 允许用账户余额付订阅，余额来自礼品卡。
- 礼品卡[只能在发行地区使用](https://support.apple.com/HT211187)，美区账号只能充美区礼品卡。
- 礼品卡的来路是这条路最大的风险。来路不正的礼品卡被 Apple 追回时，Apple ID 会被停用，里面的余额和已购项目一起受影响。只在正规渠道买。

Google Play 同理：付款资料的国家要在支持列表里，Play 余额只能在兑换时的那个国家使用。

### 第五关：手机验证

普通的网页对话，用邮箱或 Google、Apple、微软账号就能注册，一般不要求手机号。

但用 **Codex**（桌面端里的 Codex 或 Codex CLI）时，即使已经是 Plus 或 Pro，也可能被要求验证手机号。验证码只通过短信发送（少数国家可用 WhatsApp），不能用邮箱或电话语音代替；固定电话、VoIP 号码和 Google Voice 号码都不支持。大陆不在支持地区，所以需要一个支持地区的实体手机号。出处：[手机验证是什么样的](https://help.openai.com/en/articles/8983040-what-does-phone-verification-look-like)。

实际遇到的情况大致是这样（经验，不是官方说法）：

- **免费账号**登录 Codex，一定要绑手机号。
- **低价的 Plus 成品号**登录 Codex，大概率要绑。
- **正价充值的 Plus**（自己订的或代充到自己账号的）有一定概率要绑，不是每个号都会触发。

所以不用提前准备号码，等登录 Codex 时真的弹出验证再处理。

### 顺带一提：注册账号不是非得用谷歌邮箱

注册 ChatGPT 账号，谷歌邮箱、苹果的 iCloud 邮箱、163 邮箱、QQ 邮箱，或者你平时常用的邮箱都可以。

买来的谷歌账号反而不建议拿去注册 ChatGPT：这个谷歌账号一旦被封，用它登录的 ChatGPT 账号也跟着登不上。用自己长期在用的邮箱最稳。

### 第六关：续费和退款

- 订阅自动续费。取消只停掉下一期，已付的不退，当期照常用到期。
- 在哪个入口订的，就回哪个入口取消：网页订的在 ChatGPT 账号里取消，iOS 和 Google Play 订的在各自的订阅管理里取消。卸载应用不等于取消。出处：[取消订阅](https://help.openai.com/en/articles/7232927-canceling-your-chatgpt-subscription)。
- 退款一般不给。网页端订阅在扣款后 7 天内、没怎么用过的，可以联系客服酌情处理；iOS 内购的退款只能找 Apple。出处：[怎么申请退款](https://help.openai.com/en/articles/7232895-how-do-i-request-a-refund-for-my-chatgpt-subscription)。
- 第一个月付成功，不代表第二个月还能扣款。卡过期、被发卡行拦截、余额不够，都会让订阅在续费日断掉。官方有一篇专门讲[续费扣款失败怎么排查](https://help.openai.com/en/articles/7242622-troubleshooting-chatgpt-plus-or-pro-renewal-payments)。

## 卡住之后的三条路

| | 自己订 | 代充到自己的账号 | 买成品号 |
| --- | --- | --- | --- |
| 账号归属 | 自己注册，自己的邮箱 | 自己注册，自己的邮箱 | 卖家注册，交付账号密码 |
| 要准备 | 境外卡或美区 Apple ID、稳定的网络 | 一个能登录的账号 | 什么都不用 |
| 花的时间 | 顺利十分钟，不顺利几天 | 几分钟到几小时 | 几分钟 |
| 价格 | 官方价 | 官方价上下，看渠道 | 最低 |
| 聊天记录 | 一直在自己的账号里 | 一直在自己的账号里 | 换号就没了 |
| 主要风险 | 卡被拒、续费失败 | 充值时要交出登录凭证；渠道不稳时订阅可能被撤销 | 账号不是自己注册的，售后期很短，被封就没了 |

怎么在代充和成品号之间选，展开讲在这里：[代充和成品号怎么选](https://chongzhi.website/guides/topup-vs-account)。

## 相关链接

- 各档位的实时价格：[ChatGPT Plus](https://chongzhi.website/gpt/chatgpt-plus) · [Pro 100](https://chongzhi.website/gpt/chatgpt-pro-100) · [Pro 200](https://chongzhi.website/gpt/chatgpt-pro-200) · [Pro 500](https://chongzhi.website/gpt/chatgpt-pro-500) · [Go](https://chongzhi.website/gpt/chatgpt-go)
- [Pro 三档怎么选](https://chongzhi.website/guides/chatgpt-pro-100-200-500)
- [买成品号前的检查清单](https://chongzhi.website/guides/gpt-account-checklist)
- [卡密兑换教程](https://wowai.ink/guide)
- [售后规则](https://chongzhi.website/guides/after-sales)

发现哪里过时了，欢迎提 issue。
