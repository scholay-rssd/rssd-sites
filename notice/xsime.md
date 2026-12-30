# 犀术输入法隐私说明

English version below.

生效日期：2026-12-30　版本：3

犀术输入法是开源的。打字、选词、词库都在你的设备上完成，不联网也能用；代码在
<https://github.com/scholay-xsime/xsime>，你可以自己编译和修改。那样用的时候，你输入的内容不经过我们。

xsime.com 的账号和犀术 AI 是我们替你托管的那一部分：登录就能用，不用自己准备模型。方便的代价是你的一部分数据会放在我们的服务器上。这份说明讲的就是这一部分：我们存什么、为什么存、存多久，以及你随时可以怎么拿走或删掉。

## 三种用法，数据各在哪

| 用法 | 数据在哪 |
| --- | --- |
| 只用输入法，不登录 | 都在你的设备上。按键、候选词、个人词库不上传 |
| 用自己的云盘同步 Capsule | 在你自己的 iCloud、Google Drive 等云盘里。密码和密钥只留在本机 |
| 使用 xsime.com 的账号或犀术 AI | 下面列出的内容在我们的服务器上 |

## 我们存什么

| 什么时候 | 存什么 | 用来做什么 |
| --- | --- | --- |
| 注册和登录 | 邮箱、密码（只存散列值，看不到原文）、登录时间、设备名称、会员状态、同意说明的版本和时间 | 认出是你 |
| 使用犀术 AI | 你发的内容和 AI 的回答，以及时间、用量、IP 地址和端口 | 给出回答；排查问题；依法审核内容；改进回答 |
| 设备之间传文字、同步设置 | 设备的名称、类型和编号，以及加密后的内容，原文我们看不到 | 送到你的其他设备 |
| 在网站留言 | 你写的留言和署名 | 展示留言 |
| 访问网站、使用账号 | 时间、页面地址、浏览器类型、IP 地址和端口、账号操作 | 保持运行、挡住攻击、依法留存日志 |

你平时打的字不在这张表里：输入法不会把你的输入内容发给我们，除非你交给犀术 AI。你自己接的 AI、邮箱和苹果语音识别，内容直接发给那一家，不经过我们。

我们不要你的真实姓名、手机号和证件号，不投广告，不出售数据，不拿你的对话给你画像。

## 关于犀术 AI

- 你交给 AI 的内容要发给大模型才有回答。我们用的是阿里云百炼的通义千问大模型（备案号 ZheJiang-TongYiQianWen-20230901），对话会经过它。
- 使用官方的犀术 AI 时，你发送的文字会先经过支付服务商 Waffo 的内容安全检查，检查通过后才会交给模型；对方声明不保存这些文字。使用自己的模型密钥时，没有这一步。
- 我们会保存对话，只有运营者本人能看。
- 对话默认会用来改进回答。不想这样，在账号页里关掉“帮助改进犀术 AI”就行，照样能用。
- Mac 的意识流输入会自动发送你打的字，这些内容不保存，没通过审核的除外。
- 模型会出错。回答仅供参考，重要的事请另外核实。

## 存多久

| 内容 | 期限 |
| --- | --- |
| AI 对话 | 最长 6 个月；没登录，或者关掉了“帮助改进”，30 天 |
| 没通过审核的内容、日志 | 190 天 |
| 设备之间传的文字 | 取走就删，最长 7 天 |
| 同步的设置 | 到你清空或注销为止；会员结束满 90 天也会删 |
| 账号 | 到你注销为止 |
| 留言 | 到你删除为止 |

删掉的内容，在加密备份里最多再留 8 周；AI 对话的 6 个月已经算在内。

## 交给谁

- 阿里云百炼：只在你使用犀术 AI 时，只交这次对话。
- 邮件服务商：只在给你发验证码时，只交你的邮箱。
- 支付服务商 Waffo：购买会员时的订单信息；使用官方犀术 AI 时用于内容安全检查的文字。
- 司法或行政机关：依法要提供或报告时，按要求的范围提供。

除此之外不交给任何人。

## 你随时可以

- **看和导出**我们存的你的数据。
- **删除**你的对话记录或留言。安全审核用的副本最迟 30 天后清除。
- **关掉“帮助改进犀术 AI”**。为此保存的对话马上删除，犀术 AI 照常能用。
- **注销账号**。账号、对话和同步的数据一并删除；日志和没通过审核的内容留到期满，里面没有邮箱。

办法：删除对话、关掉“帮助改进”和注销，在 App 的账号页里操作，后两样也可以在 <https://xsime.com/account/>；其余发邮件到 pm@scholay.com。我们在 15 个工作日内办完并答复。

## 未成年人

本服务不面向未满 14 周岁的儿童。发现在没有监护人同意的情况下存了儿童的数据，我们会删除。

## 我们怎样保管

传输全程加密。数据放在有访问控制的服务器上，只有运营者本人能查看对话。如果发生数据泄露，我们会尽快补救，并按法律规定告诉你。

## 依据

我们按《中华人民共和国个人信息保护法》《中华人民共和国网络安全法》和《生成式人工智能服务管理暂行办法》处理你的数据。

## 说明的更新

说明有改动会在这一页公布。改动涉及存什么、用来做什么或交给谁的，下次登录时会请你重新确认。

## 联系

学术海　pm@scholay.com

---

# XSIME Privacy Notice

Effective date: 2026-12-30　Version: 3

XSIME is open source. Typing, candidates and dictionaries all work on your device, even offline. The code is at
<https://github.com/scholay-xsime/xsime>, and you can build and change it yourself. Used that way, what you type never passes through us.

The xsime.com account and XSIME AI are the part we host for you: sign in and they work, with no model of your own to set up.
The price of that convenience is that some of your data is kept on our servers. This notice is about that part: what we keep, why,
for how long, and how you can take it out or delete it at any time.

## Three ways to use it, and where your data is

| How you use it | Where the data is |
| --- | --- |
| Typing only, not signed in | All on your device. Keystrokes, candidates and your personal dictionary are not uploaded |
| Syncing Capsule through your own cloud drive | In your own iCloud, Google Drive or other cloud drive. Passwords and keys stay on your device |
| Using an xsime.com account or XSIME AI | What is listed below is on our servers |

## What we keep

| When | What we keep | What for |
| --- | --- | --- |
| Registering and signing in | Email address, password (only a hash; we cannot see the password itself), sign-in times, device name, membership status, which version of this notice you agreed to and when | To recognize you |
| Using XSIME AI | What you send and the AI’s answers, with the time, usage, IP address and port | To answer you; to look into problems; to review content as the law requires; to improve the answers |
| Sending text between devices, syncing settings | The name, type and ID of the device, and the encrypted content, which we cannot read | To deliver it to your other devices |
| Commenting on the website | Your comment and the name you sign it with | To show the comment |
| Visiting the website, using the account | Time, page address, browser type, IP address and port, account actions | To keep things running, block attacks and keep logs as the law requires |

Your everyday typing is not in this table: the input method does not send us what you type, unless you give it to XSIME AI.
With an AI service or mailbox you connect yourself, and with Apple’s speech recognition, the content goes straight to that company, not through us.

We do not ask for your real name, phone number or ID number. We show no ads, sell no data, and do not use your conversations to profile you.

## About XSIME AI

- What you give the AI has to be sent to a large language model to get an answer. We use Alibaba Cloud Model Studio and its Qwen model (通义千问大模型, China filing no. ZheJiang-TongYiQianWen-20230901). Your conversations pass through it.
- When you use the official XSIME AI, the text you send first goes through a content safety check by the payment provider Waffo, and is passed to the model only after it passes the check; Waffo states that it does not keep this text. When you use your own model key, this step does not happen.
- We keep the conversations. Only the operator personally can read them.
- By default, conversations are used to improve the answers. If you do not want that, turn off “Help improve XSIME AI” on the account page. XSIME AI works just the same.
- On the Mac, Stream of Consciousness Input sends what you type automatically. We do not keep that content, except what does not pass review.
- The model makes mistakes. Answers are for reference only, so check anything important elsewhere.

## How long we keep it

| What | How long |
| --- | --- |
| AI conversations | Up to 6 months; 30 days if you are not signed in or have turned off “Help improve XSIME AI” |
| Content that does not pass review, and logs | 190 days |
| Text sent between devices | Deleted once received, kept 7 days at most |
| Synced settings | Until you clear them or delete your account; also deleted 90 days after membership ends |
| Account | Until you delete it |
| Comments | Until you delete them |

Deleted content stays in encrypted backups for up to 8 more weeks. For AI conversations, the 6 months already include this.

## Who receives it

- Alibaba Cloud Model Studio: only when you use XSIME AI, and only that conversation.
- Our email provider: only when we send you a verification code, and only your email address.
- The payment provider Waffo: the order details when you buy a membership; the text checked for content safety when you use the official XSIME AI.
- Judicial or administrative authorities: when the law requires us to provide or report something, and only what is required.

No one else receives it.

## What you can do at any time

- **See and export** the data we keep about you.
- **Delete** your conversations or comments. Safety-review copies are cleared within 30 days.
- **Turn off “Help improve XSIME AI”.** Conversations kept for that purpose are deleted right away, and XSIME AI keeps working.
- **Delete your account.** The account, conversations and synced data are deleted together. Logs and content that did not pass review stay until their time is up, without your email address.

How: on the account page in the app, you can delete conversations, turn off “Help improve XSIME AI” and delete your account.
The last two also work at <https://xsime.com/account/>. For anything else, write to pm@scholay.com. We will complete your request and reply within 15 working days.

## Children

This service is not meant for children under 14. If we find that we have kept a child’s data without a guardian’s consent, we will delete it.

## How we protect it

Everything is encrypted in transit. The data is on servers with access control, and only the operator personally can read conversations.
If there is a data breach, we will act to remedy it as soon as we can and tell you as the law requires.

## Legal basis

We handle your data under the Personal Information Protection Law and the Cybersecurity Law of the People’s Republic of China, and the Interim Measures for the Management of Generative Artificial Intelligence Services.

## Changes to this notice

Changes are published on this page. If a change affects what we keep, what it is used for or who receives it, we will ask you to agree again the next time you sign in.

## Contact

学术海 (Scholay)　pm@scholay.com
