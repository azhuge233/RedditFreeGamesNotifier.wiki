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

### go-cqhttp (Deprecated)

**Before enabling this notify function, you need to setup [go-cqhttp](https://github.com/Mrs4s/go-cqhttp) server first. You can find the instructions [here](https://docs.go-cqhttp.org/guide/#%E7%AE%80%E4%BB%8B).**

|   Name    |  Type  |    Default    | Description                                                  |
| :-------: | :----: | :-----------: | ------------------------------------------------------------ |
| EnableQQ  |  bool  |    `false`    | Enable/Disable QQ notification.                              |
| QQAddress | string |   127.0.0.1   | go-cqhttp server address.<br />Do **NOT** add additional `http://` at the head of the string.<br /> Program will use http protocol in default. |
|  QQPort   |  int   |     5700      | go-cqhttp server listening port.                             |
|  ToQQID   | string | Empty as in `""` | Receiver's QQ ID.                                            |

### Red Protocol (Chronocat)

An alternative way to send notifications to QQ, since go-cqhttp is coming to an end [go-cqhttp/issues/2471](https://github.com/Mrs4s/go-cqhttp/issues/2471).

**Before enabling this notify function, you need to setup [Chronocat](https://github.com/chrononeko/chronocat) server first. You can find the instructions [here](https://chronocat.vercel.app/).**

|   Name    |  Type  |    Default    | Description                                                  |
| :-------: | :----: | :-----------: | ------------------------------------------------------------ |
| EnableRed |  bool  |    `false`    | Enable/Disable QQ Red notification.                              |
| RedAddress | string |   127.0.0.1   | Red server (Chronocat) address.<br />Program uses websocket by default. |
|  RedPort   |  int   |     16530      | Red server (Chronocat) listening port.                             |
|  RedToken   |  string   |     Empty as in `""`      | Red server authorization token.                             |
|  ToQQID   | string | Empty as in `""` | Receiver's QQ ID.                                            |

**Both go-cqhttp and Red Protocol uses the same `ToQQID`, that means:**
- `ToQQID` should always be set when one of them is enabled.
- If both of them are enabled, notifications will be sent to the same `ToQQID`.

## PushPlus

**Before enabling PushPlus notify function, sign up [PushPlus](http://pushplus.plus/) to get a token first.**

|      Name      |  Type  |    Default    | Description                           |
| :------------: | :----: | :-----------: | ------------------------------------- |
| EnablePushPlus |  bool  |    `false`    | Enable/Disable PushPlus notification. |
| PushPlusToken  | string | Empty as in `""` | PushPlus token.                       |

## DingTalk

**You need to setup a DingTalk bot to use this funtion.** Documentation can be found at [企业自建单聊机器人](https://developers.dingtalk.com/document/robots/enterprise-created-chatbot).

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
|   EnableGOGAutoClaim    | bool |   `false`    | Enable/Disable playwright headless mode.                     |
| Cookie  | string  | Empty as in `""` | GOG login credential cookies. |

### How to get the cookies

- Login GOG account.
- Open browser's Developer Console in current tab, navigate to Network tab.
- Visit [https://www.gog.com/giveaway/claim](https://www.gog.com/giveaway/claim).
  - Normally you will find result like `{"message":"Already claimed"}`, if the `message` is `Unauthorized` it means you're not logged in.
- Select `claim` entry under Network tab, copy all the content found in the cookie header.
- Paste it in config file.