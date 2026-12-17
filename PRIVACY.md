# X Translator 隐私政策

适用于 X Translator 1.6 · 开发者 legend

### 翻译时会发送什么

X Translator 在 X（Twitter）和 YouTube 页面中识别可翻译的内容。使用单条翻译时，扩展会把相应帖子的文字发给你选择的翻译服务。开启批量翻译后，扩展还会发送页面中已有和随后加载的帖子、回复或评论文字。再次点击批量翻译按钮可以停止后续批量翻译。

请求包括待翻译文字、用于匹配原文和译文的标记、目标语言、模型和翻译指令。扩展使用你配置的 API 密钥向所选服务验证身份。原文中的姓名、链接等信息也会随文字一起发送。

### 谁会接收数据

浏览器直接向你启用的服务发送请求。接收方可能是 OpenAI、Groq、DeepSeek、Google，或你填写的兼容 API 地址的运营方。自定义地址的运营方可以收到原文和密钥，请仅使用你信任的 HTTPS 地址。翻译请求无需经过开发者的中转服务器。服务商会收到连接所需的网络信息，包括 IP 地址。各服务商的数据保留和删除方式取决于其政策及你的账户设置。

在 1.6 版中，设置页会从 cdn.jsdelivr.net 和 cdn.tailwind-lite.com 加载样式文件。这些服务会收到加载文件所需的网络信息。扩展不会把待翻译文字或 API 密钥发给这些样式服务。

### 本机存储与删除

扩展在浏览器本机存储中保存 API 地址、API 密钥、所选模型、启用状态和语言偏好。未指定目标语言时，扩展会参考浏览器语言。你可以在设置页修改或删除服务配置，也可以卸载扩展来移除本机扩展数据。撤销密钥需要在对应服务商处操作。

译文显示在当前网页中。扩展不建立持久翻译历史。删除本机配置不会删除已由服务商处理的数据，如需删除这些数据，请联系相应服务商。

### 数据用途与联系

扩展仅为提供翻译和管理翻译配置使用上述数据，不出售用户数据，不用于广告或信用评估。开发者按 [Chrome 应用商店用户数据政策中的有限使用要求](https://developer.chrome.com/docs/webstore/program-policies/limited-use) 限制数据的使用和转移。

如有隐私问题，请通过 [Chrome 应用商店中 X Translator 的开发者联系方式](https://chromewebstore.google.com/detail/x-translator/mefgcbgfpclipcejbilmcfbfomhdnjio) 联系我们。请勿在公开反馈中附上密钥或敏感原文。

---

# X Translator Privacy Policy

Applies to X Translator 1.6 · Developer legend

### Translation requests

X Translator identifies text on X (Twitter) and YouTube. When you translate a post, the extension sends its text to the translation service you chose. While batch translation is on, it also sends posts, replies or comments already on the page and new ones that load. Click the batch translation button again to stop subsequent batches.

Requests include the text, markers that match translations to the originals, the target language, the model and translation instructions. The extension uses your API key to authenticate with the selected service. Names, links and other details in the original text are included.

### Recipients

Your browser sends requests directly to your active provider. This may be OpenAI, Groq, DeepSeek, Google or the operator of a compatible API endpoint you enter. A custom endpoint receives the text and key, so use only HTTPS endpoints you trust. The developer does not operate a relay for these requests. Providers receive network information such as your IP address. Their policies and your account settings govern data retention and deletion.

In version 1.6, the settings page loads stylesheets from cdn.jsdelivr.net and cdn.tailwind-lite.com. These services receive network information required to deliver the files. The extension does not send translation text or API keys to these stylesheet services.

### Local storage and deletion

The extension saves API endpoints, keys, models, active configuration and language preferences in local browser storage. It uses the browser language to suggest a target language if you have not chosen one. You can edit or delete provider configurations in the settings page. Uninstalling the extension removes its local data. Revoke a key with the provider that issued it.

Translations appear on the page. The extension does not keep a persistent translation history. Deleting local settings does not erase data already processed by a provider. Contact the relevant provider about deleting that data.

### Limited use and contact

The extension uses this data only to provide translations and manage translation settings. It does not sell user data or use it for advertising or credit decisions. The developer limits the use and transfer of data to these purposes in accordance with the [Chrome Web Store User Data Policy's Limited Use requirements](https://developer.chrome.com/docs/webstore/program-policies/limited-use).

For privacy questions, use the developer contact on the [X Translator Chrome Web Store listing](https://chromewebstore.google.com/detail/x-translator/mefgcbgfpclipcejbilmcfbfomhdnjio). Keep API keys and sensitive text out of public reports.
