## Reddit Related Options

|      Name      |  Type  |    Default    | Description                           |
| :------------: | :----: | :-----------: | ------------------------------------- |
| RedditFetchMethod |  string  |    `Html`     | Valid options: `Json`, `Html`.<br />`Html` will use `{subreddit_url}/new` while `Json` uses `{subreddit_url}/new.json`. |
| RedditSessionCookie | string | Empty as in `""` | Reddit login credential cookie.<br />This may be mandatory if `RedditFetchMethod` is set to `Json`. |

### How to obtain `reddit_session` cookie

- Open developer console in browser and navigate to "Network" tab
- Visit reddit in the current browser tab, login, then refresh
- Select one of the first few requests in "Network" tab
- Check `request headers -> Cookie` in the right panel, you can find the `reddit_session` cookie there

## Telegram

|      Name      |  Type  |    Default    | Description                           |
| :------------: | :----: | :-----------: | ------------------------------------- |
| EnableTelegram |  bool  |    `true`     | Enable/Disable Telegram notification. |
| TelegramToken  | string | Empty as in `""` | Telegram Bot token.                   |
| TelegramChatID | string | Empty as in `""` | Telegram user chat id.                |

## Bark

|    Name     |  Type  |       Default       | Description                                                  |
| :---------: | :----: | :-----------------: | ------------------------------------------------------------ |
| EnableBark  |  bool  |       `false`       | Enable/Disable Bark notification.                            |
| BarkAddress | string | https://api.day.app | Bark server address.<br />Do **NOT** add additional slash(`/`) at the end of the string. |
|  BarkToken  | string |    Empty as in `""`    | Bark device token.                                           |

## QQ

**Before enabling this notify function, you need to setup [NapCat](https://github.com/NapNeko/NapCatQQ) server first. You can find instructions [here](https://napneko.github.io/guide/install).**

**Both HTTP and WebSocket uses the same `ToQQID`, that means:**
- `ToQQID` should always be set when one of them is enabled.
- If both of them are enabled, notifications will be sent to the same `ToQQID`.

### HTTP

NapCat's built-in HTTP server, check [NapCat's config wiki](https://napneko.github.io/config/basic) for more information

|   Name    |  Type  |    Default    | Description                                                  |
| :-------: | :----: | :-----------: | ------------------------------------------------------------ |
| EnableQQHttp |  bool  |    `false`    | Enable/Disable QQ HTTP notification.                              |
| QQHttpAddress | string |   127.0.0.1   | NapCat's HTTP server address.<br />Do **NOT** add additional `http://` at the head of the string.<br /> Program uses http protocol by default. |
|  QQHttpPort  |  int   |     3000      | NapCat's HTTP server listening port.  |
|  QQHttpToken |  string  |     Empty as in `""`      | NapCat's HTTP server access token (keep it empty if not set).  |
|  ToQQID   | string | Empty as in `""` | Receiver's QQ ID.  |

### WebSocket

NapCat's built-in WebSocket server, check [NapCat's config wiki](https://napneko.github.io/config/basic) for more information

|   Name    |  Type  |    Default    | Description                                                  |
| :-------: | :----: | :-----------: | ------------------------------------------------------------ |
| EnableQQWebSocket |  bool  |    `false`    | Enable/Disable QQ WebSocket notification.                              |
| QQWebSocketAddress | string |   127.0.0.1   | NapCat's WebSocket server address.<br />Program uses websocket (not secure) by default. |
|  QQWebSocketPort  |  int   |     3001      | NapCat's WebSocket server listening port.    |
|  QQWebSocketToken  |  string   |     Empty as in `""`      | NapCat's WebSocket server access token (keep it empty if not set).   |
|  ToQQID   | string | Empty as in `""` | Receiver's QQ ID.  |

## PushPlus

**Before enabling PushPlus notify function, sign up [PushPlus](http://pushplus.plus/) to get a token first.**

|      Name      |  Type  |    Default    | Description                           |
| :------------: | :----: | :-----------: | ------------------------------------- |
| EnablePushPlus |  bool  |    `false`    | Enable/Disable PushPlus notification. |
| PushPlusToken  | string | Empty as in `""` | PushPlus token.                       |

## DingTalk

**You need to setup a DingTalk bot to use this function.** Documentation can be found at [企业自建单聊机器人](https://developers.dingtalk.com/document/robots/enterprise-created-chatbot).

A webhook link, which contains the `DingTalkBotToken`  (as in `access_token`), will be generated after adding a bot to a group.

|       Name       |  Type  |    Default    | Description                           |
| :--------------: | :----: | :-----------: | ------------------------------------- |
|  EnableDingTalk  |  bool  |    `false`    | Enable/Disable DingTalk notification. |
| DingTalkBotToken | string | Empty as in `""` | DingTalk group bot access token.      |

## PushDeer

Once you add the device and key in PushDeer App, fill `PushDeerToken` with the PushDeer key.

|       Name       |  Type  |    Default    | Description                           |
| :--------------: | :----: | :-----------: | ------------------------------------- |
|  EnablePushDeer  |  bool  |    `false`    | Enable/Disable PushDeer notification. |
| PushDeerToken | string | Empty as in `""` | PushDeer key.      |

## Discord

Get your Discord channel Webhook URL first.

|       Name       |  Type  |    Default    | Description                           |
| :--------------: | :----: | :-----------: | ------------------------------------- |
|  EnableDiscord  |  bool  |    `false`    | Enable/Disable Discord notification. |
| DiscordWebhookURL | string | Empty as in `""` | Discord Webhook URL.      |

## Email

|       Name       |  Type  |    Default    | Description                                       |
| :--------------: | :----: | :-----------: | ------------------------------------------------- |
|   EnableEmail    |  bool  |    `false`    | Enable/Disable email notification.                |
|    SMTPServer    | string | Empty as in `""` | SMTP server address, in `smtp.xxxxx.xxxx` format. |
|     SMTPPort     |  int   |      465      | Default SMTP port.                                |
| FromEmailAddress | string | Empty as in `""` | Sender's mail address.                            |
|  ToEmailAddress  | string | Empty as in `""` | Receiver's mail address.                          |
|   AuthAccount    | string | Empty as in `""` | SMTP authentication account.                      |
|   AuthPassword   | string | Empty as in `""` | SMTP authentication password.                     |

## MeoW (HarmonyOS)

|    Name     |  Type  |       Default       | Description                                                  |
| :---------: | :----: | :-----------------: | ------------------------------------------------------------ |
| EnableMeow  |  bool  |       `false`       | Enable/Disable MeoW notification.                            |
| MeowAddress | string | https://api.chuckfang.com | MeoW server address.<br />Do **NOT** add additional slash(`/`) at the end of the string. |
|  MeowNickname  | string |    Empty as in `""`    | MeoW device nickname.                                           |

## ASF Auto Claim

|       Name       |  Type  |    Default    | Description                                       |
| :--------------: | :----: | :-----------: | ------------------------------------------------- |
|   EnableASF    |  bool  |    `false`    | Enable/Disable ASF IPC auto claim function.                |
|    ASFIPCUrl    | string | Empty as in `""` | ASF IPC address.<br />Do **NOT** add additional slash("/") at the end of the string. |
|    ASFIPCPassword    |  string | Empty as in `""` | ASF IPC authentication password.             |
| NotifyASFResult | bool | `false` | Send/don't send IPC execution result message.<br />If set to `true`, program will send execution result using your enabled notification methods, which may lead to information leaks if you are hosting a public "Free Game Notification" service.<br />Only enable this under private use condition. |

## GOG Auto Claim

|        Name         | Type |   Default   | Description                                                  |
| :-----------------: | :--: | :---------: | ------------------------------------------------------------ |
|   EnableGOGAutoClaim    | bool |   `false`    | Enable/Disable GOG auto claim.                     |
| Cookie  | string  | Empty as in `""` | GOG login credential cookies. |

### How to get the cookies

- Login GOG account.
- Open browser's Developer Console in current tab, navigate to Network tab.
- Visit [https://www.gog.com/giveaway/claim](https://www.gog.com/giveaway/claim).
  - Normally you will find result like `{"message":"Already claimed"}`, if the `message` is `Unauthorized` it means you're not logged in.
- Select `claim` entry under Network tab, copy all the content found in the cookie header.
- Paste it in config file.