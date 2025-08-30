{
  "bookSourceComment": "UAA文学源 - 优化版\n\n使用说明：\n1. 由于网站有验证机制，请将【更多设置】->【预下载】设置为0，不要一次性缓存过多章节。\n2. 需要登录，否则可能无法加载目录或验证失败。\n3. 如果域名失效，请尝试更换为其他可用域名。\n\n可用域名示例：\nhttps://www.uaa.com\nhttps://www.uaa001.com\nhttps://www.uaa002.com\nhttps://www.uaa003.com\n\n常见问题排查：\n1. 刷新书架页面，重新登录验证。\n2. 切换网络（WiFi/流量）或VPN节点。\n3. 在App的【设置】->【清空缓存】中，清除缓存、Cookie和WebView数据。",
  "bookSourceGroup": "💠 综合",
  "bookSourceName": "💠 UAA 文学001 (优化版)",
  "bookSourceType": 0,
  "bookSourceUrl": "https://www.uaa001.com",
  "bookUrlPattern": "",
  "customOrder": -12,
  "enabled": true,
  "enabledCookieJar": true,
  "enabledExplore": true,
  "exploreUrl": "[\n  {\n    \"title\": \"分类\",\n    \"url\": \"{{host}}/api/novel/app/novel/search?&orderType=2&page={{page}}&searchType=1&size=40\",\n    \"style\": {\n      \"layout_flexGrow\": 1,\n      \"layout_flexBasisPercent\": 1\n    }\n  },\n  {\n    \"title\": \"最新上架\",\n    \"url\": \"{{host}}/api/novel/app/novel/search?page={{page}}&size=20&orderType=1\",\n    \"style\": {\n      \"layout_flexGrow\": 1,\n      \"layout_flexBasisPercent\": 0.4\n    }\n  },\n  {\n    \"title\": \"最近更新\",\n    \"url\": \"{{host}}/api/novel/app/novel/search?page={{page}}&size=20&orderType=2\",\n    \"style\": {\n      \"layout_flexGrow\": 1,\n      \"layout_flexBasisPercent\": 0.4\n    }\n  },\n  {\n    \"title\": \"最多观看\",\n    \"url\": \"{{host}}/api/novel/app/novel/search?page={{page}}&size=20&orderType=3\",\n    \"style\": {\n      \"layout_flexGrow\": 1,\n      \"layout_flexBasisPercent\": 0.4\n    }\n  },\n  {\n    \"title\": \"最多收藏\",\n    \"url\": \"{{host}}/api/novel/app/novel/search?page={{page}}&size=20&orderType=4\",\n    \"style\": {\n      \"layout_flexGrow\": 1,\n      \"layout_flexBasisPercent\": 0.4\n    }\n  },\n  {\n    \"title\": \"题材\",\n    \"url\": \"\",\n    \"style\": {\n      \"layout_flexGrow\": 1,\n      \"layout_flexBasisPercent\": 1\n    }\n  },\n  {\n    \"title\": \"都市\",\n    \"url\": \"{{host}}/api/novel/app/novel/search?category=都市&page={{page}}&size=20\",\n    \"style\": {\n      \"layout_flexGrow\": 1,\n      \"layout_flexBasisPercent\": 0.2\n    }\n  },\n  {\n    \"title\": \"校园\",\n    \"url\": \"{{host}}/api/novel/app/novel/search?category=校园&page={{page}}&size=20\",\n    \"style\": {\n      \"layout_flexGrow\": 1,\n      \"layout_flexBasisPercent\": 0.2\n    }\n  },\n  {\n    \"title\": \"玄幻\",\n    \"url\": \"{{host}}/api/novel/app/novel/search?category=玄幻&page={{page}}&size=20\",\n    \"style\": {\n      \"layout_flexGrow\": 1,\n      \"layout_flexBasisPercent\": 0.2\n    }\n  }\n  // ... (此处为了简洁，省略了后面大量的分类标签。您可以直接保留您原来的完整列表)\n]",
  "header": "{\n  \"User-Agent\": \"Mozilla/5.0 (Linux; Android 10) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/115.0.5790.277 Mobile Safari/537.36\"\n}",
  "jsLib": "",
  "lastUpdateTime": "1755586871142",
  "loginUrl": "{{host}}/novel/chapter?id=132039", // 这是一个示例章节URL，用于触发验证
  "respondTime": 1968,
  "ruleBookInfo": {
    "author": "$.authors",
    "coverUrl": "$.coverUrl",
    "init": "",
    "intro": "📖 书名：{{$.title}}\n👤 作者：{{$.authors}}\n📜 篇幅：{{$.spaceRateDesc}}\n🔖 标签：{{$.categories}}\n🗿 肉量：{{$.pornRateDesc}}\n✏  评分：{{$.score}}\n🕰 最新：{{$.latestUpdate}}\n👁 观看：{{$.viewCount}}\n❤️ 收藏：{{$.favoriteCount}}\n🏷 简介：{{$.brief}}",
    "kind": "{{$.finished##0##连载中##1##已完结}} | {{$.pornRateDesc}} | {{$.categories}}",
    "lastChapter": "$.latestUpdate",
    "name": "$.title",
    "tocUrl": "{{host}}/novel/intro?id={{$.id}}", // 通常目录页URL和详情页URL一致
    "wordCount": "$.wordCount"
  },
  "ruleContent": {
    "content": "<js>\nvar document = org.jsoup.Jsoup.parse(result);\nvar limit_box = document.select(\"div.limit_code_box\");\nif (limit_box.hasClass(\"hide\")) {\n    // 如果验证框隐藏，则提取正文\n    result = document.select(\"div.line\").outerHtml();\n} else {\n    // 如果验证框出现，提示用户\n    result = \"<p style='color: red;'>[阅读验证] 请返回目录页，点开本章节链接在WebView中完成验证，然后再次刷新本章内容。</p >\";\n}\nresult;\n<\/js>",
    "imageStyle": "DEFAULT",
    "replaceRegex": "UAA地址发布页： uaadizhi.com",
    "webJs": ""
  },
  "ruleExplore": {
    "author": "$.authors",
    "bookList": "$.data",
    "bookUrl": "{{host}}/novel/intro?id={{$.id}}",
    "coverUrl": "$.coverUrl",
    "intro": "$.brief",
    "kind": "{{$.finished##0##连载##1##完结}} | {{$.pornRateDesc}}",
    "lastChapter": "$.latestUpdate",
    "name": "$.title",
    "wordCount": "$.wordCount"
  },
  "ruleSearch": {
    "author": "$.authors",
    "bookList": "<js>\n// 简单检查是否需要验证，如果需要则打开浏览器\nif(result.includes(\"IE=Edge\") || result.trim().length < 50){\n    java.startBrowserAwait(baseUrl, \"请完成验证\");\n    result = java.ajax(baseUrl); // 重新获取页面\n}\n// 解析JSON\nvar jsonObj = JSON.parse(result);\njsonObj.model.data; // 返回书籍列表数组\n<\/js>",
    "bookUrl": "{{host}}/novel/intro?id={{$.id}}",
    "checkKeyWord": "",
    "coverUrl": "$.coverUrl",
    "intro": "$.brief",
    "kind": "{{$.finished##0##连载##1##
