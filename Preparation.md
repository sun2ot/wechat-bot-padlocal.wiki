# ⭐ 1 Clone this project

```bash
git clone https://github.com/yzh1255245824/wechat-bot-padlocal.git
```

Of course, you can `Download ZIP`.

# 👏 2 Register some API

> The following is copied directly from `README.md`. Every url is needed.

- 官网注册账号
   - wechaty-puppet-padlocal 供应商：[http://pad-local.com/](http://pad-local.com/)
   - 天行数据官网 ：[https://www.tianapi.com/](https://tianapi.com/)  		
   - 聚合数据官网：[https://www.juhe.cn/](https://www.juhe.cn/) 
   - 微信对话开放平台：[https://openai.weixin.qq.com/](https://openai.weixin.qq.com/)
   - 百度翻译开放平台：[https://api.fanyi.baidu.com/](https://api.fanyi.baidu.com/)

- 注册成功后，申请以下接口： 
   - 天行数据 
      - [每日英语一句话](https://www.tianapi.com/apiview/62)
      - [神回复](https://www.tianapi.com/apiview/39)
      - [全网热搜榜](https://www.tianapi.com/apiview/223)
   - 聚合数据 
      -  [天气预报](https://www.juhe.cn/docs/api/id/73)


接口申请之后请打开`config/index.js`，将顶部`PUPPET_TOKEN`、`TXAPI_TOKEN`、`JUHEAPI_TOKEN`、`WXAI_TOKEN`改为自己的即可。

# 🆕 3 New files

## 3.1 config.js

Firstly, you need to new a file called `config.js` in `wechat-bot-padlocal/config/`. The file content is [Follow this](https://github.com/yzh1255245824/wechat-bot-padlocal#%E5%9B%9Bclone%E5%90%8E%E8%AF%B7%E6%8C%89%E7%85%A7%E5%A6%82%E4%B8%8B%E6%93%8D%E4%BD%9C%E4%BF%AE%E6%94%B9)

## 3.2 ignore.json

Secondly, new a file called `ignore.json` in `wechat-bot-padlocal/config/` too. This file is like

```json
{
    "ignore": []
}
```

> In the initial state, this file is so brief that no more content is required.
