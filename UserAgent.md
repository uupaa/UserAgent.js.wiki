## Namespace

UserAgent exists into the WebModule namespace.  
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

- [new UserAgent](#new-useragent) - create a UserAgent instance.

| properties                                                                    | value       |                   |
|-------------------------------------------------------------------------------|-------------|-------------------|
| <a name="OS">[`UserAgent.OS`](#os)                                            | "iOS"       | OS name           |
| <a name="OS_VERSION">[`UserAgent.OS_VERSION`](#os_version)                    | "8.4.0"     | OS version        |
| <a name="BROWSER">[`UserAgent.BROWSER`](#browser)                             | "Safari"    | Browser name      |
| <a name="BROWSER_ENGINE">[`UserAgent.BROWSER_ENGINE`](#browser_engine)        | "WebKit"    | Browser Engine    |
| <a name="BROWSER_VERSION">[`UserAgent.BROWSER_VERSION`](#browser_version)     | "8.4.0"     | Browser Version   |
| <a name="USER_AGENT">[`UserAgent.USER_AGENT`](#user_agent)                    | "Mozilla..." | UserAgent        |
| <a name="LANGUAGE">[`UserAgent.LANGUAGE`](#language)                          | "en"        | Content Language  |
| <a name="WEB_VIEW">[`UserAgent.WEB_VIEW`](#web_view)                          | false       | is WebView        |
| <a name="DEVICE">[`UserAgent.DEVICE`](#device)                                | "iPhone 5"  | Device name       |
| <a name="AOSP">[`UserAgent.AOSP`](#aosp)                                      | false       | is AOSP Stock Browser |

## new UserAgent

new UserAgent(**userAgent**:String = navigator.userAgent, **options**:Object = {}) は、**userAgent** を分析し,
OS ... AOSP の値を設定したインスタンスを返します。

```js
var ua = new UserAgent();

var result = {
    OS:               ua.OS,
    OS_VERSION:       ua.OS_VERSION,
    BROWSER:          ua.BROWSER,
    BROWSER_ENGINE:   ua.BROWSER_ENGINE,
    BROWSER_VERSION:  ua.BROWSER_VERSION,
    USER_AGENT:       ua.USER_AGENT,
    LANGUAGE:         ua.LANGUAGE,
    WEB_VIEW:         ua.WEB_VIEW,
    DEVICE:           ua.DEVICE,
    AOSP:             ua.AOSP,
};
console.dir(result);
```

```
{
  "OS": "Mac",
  "OS_VERSION": "10.9.5",
  "BROWSER": "Chrome",
  "BROWSER_ENGINE": "Blink",
  "BROWSER_VERSION": "44.0.2403",
  "USER_AGENT": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_9_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/44.0.2403.107 Safari/537.36",
  "LANGUAGE": "en",
  "WEB_VIEW": false,
  "DEVICE": "",
  "AOSP": false
}
```

options には { **FULL_SCREEN**:Boolean, **FILE_SYSTEM**:Boolean, **DISPLAY_DPR**:Number, **DISPLAY_LONG**:Integer, **DISPLAY_SHORT**:Integer } を指定できます。options はユニットテスト用です。

## OS

OS名です。

"Android", "iOS", "Windows", "Mac", "Chrome OS", "Firefox OS" または "" になります。

## OS_VERSION

"Android", "iOS", "Windows", "Mac" の OSバージョン番号です。その他の OS では "0.0.0" を返します。
返される文字列は "0.0.0" の SemVer 形式になります。


```js
var ua = new UserAgent();

ua.OS_VERSION                // -> "4.4.2"
parseFloat( ua.OS_VERSION )  // -> 4.4
parseInt( ua.OS_VERSION )    // -> 4
```

## BROWSER

ブラウザ名です。判別出来ない場合は "" になります。

以下は、BROWSER とブラウザの対応表です。


| ua.BROWSER    | Candidate                                     |
|---------------|-----------------------------------------------|
| "Chrome for iOS" | Chrome for iOS                             |
| "Edge"        | Microsoft Edge                                |
| "Chrome"      | Chrome, Chromium, Chromium WebView, S Browser |
| "Firefox"     | Firefox                                       |
| "AOSP"        | Android Browser, Kindle(silk) browser         |
| "IE"          | Internet Explorer                             |
| "Safari"      | Safari, Mobile Safari                         |
| "WebKit"      | WebKit based browser                          |
| ""            | Unknown                                       |

## BROWSER_ENGINE

ブラウザエンジン名です。 "Blink", "Gecko", "Trident", "WebKit", "" の何れかになります。

| ua.BROWSER       | ua.BROWSER_ENGINE   |
|------------------|---------------------|
| "Chrome"         | "Blink"             |
| "Firefox"        | "Gecko"             |
| "IE"             | "Trident"           |
| "Edge"           | "Trident"           |
| "AOSP"           | "WebKit"            |
| "Safari"         | "WebKit"            |
| "WebKit"         | "WebKit"            |
| "Chrome for iOS" | "WebKit"            |
| ""               | ""                  |

## BROWSER_VERSION

ブラウザのバージョン番号です。返される文字列は "0.0.0" の SemVer 形式になります。取得出来ない場合は "0.0.0" を返します。

```js
var ua = new UserAgent();

ua.BROWSER_VERSION                // -> "30.0.0"
parseFloat( ua.BROWSER_VERSION )  // -> 30.0
parseInt( ua.BROWSER_VERSION )    // -> 30
```

## USER_AGENT

判別に使用した userAgent を格納しています。

```js
var ua = new UserAgent();

ua.USER_AGENT // -> "Mozilla/5.0 (Linux; Android 4.3; Nexus 7 Build/JWR66N) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/27.0.1453.111 Safari/537.36";
```

## LANGUAGE

navigator.language (language-cultureCode) から取り出した language (言語)です。

| navigator.language | LANGUAGE |
|--------------------|----------|
| "en-US"            | "en"     |
| "ja-JP"            | "ja"     |
| "lang-cultureCode" | "lang"   |


## WEB_VIEW

WebView でページを表示している場合に true になります。

| Type                 | OS      | Facebook | Twitter | Line | その他 | 備考 |
|----------------------|---------|----------|----------|------|-------|----|
| WKWebView            | 8+     | ✅ | ✅ | ✅ | 🉑 | 動作します |
| UIWebView            |         | ✅ | ✅ | ✅ | 🉑 | 動作します |
| Chromium<br>WebView  | 4.4+    | ✅ | ✅ | ✅ | 🉑 | 動作します |
| AOSP/WebKit<br>WebView | 4.3未満 | ❌ | ❌ | ❌ | ❌ | 判別不能<br />常にfalse |

```js
var ua = new UserAgent();

ua.WEB_VIEW // -> true
```

## DEVICE

Android と iOS のデバイス名です。それ以外のデバイス(Windows Phone や Firefox OS 端末)には対応していません。

```js
var ua = new UserAgent();

ua.DEVICE // -> "iPhone 5s"
```

### iOS デバイスの制限について

iOS デバイスも可能な限り判別を行っていますが、一部判別できない端末が存在します。

以下は制限になります。

- iPhone 5c は "iPhone 5" になります
- iPad 1 と iPad mini は "iPad 2" になります
- iPad mini 3 と iPad Air は "iPad mini 2" になります

## AOSP

Android 4.4 未満に搭載されていた WebKit ベースのブラウザ(AOSP Stock Browser, Android Browser) でページを表示している場合に true になります。

```js
var ua = new UserAgent();

ua.AOSP // -> true
```
