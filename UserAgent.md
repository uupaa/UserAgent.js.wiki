## Namespace

UserAgent.js is located in global.WebModule.UserAgent.
To invoke more easily, [it can also be placed in global.UserAgent](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> UserAgent.js の名前空間は global.WebModule.UserAgent です。
> より手軽に呼び出せるように、[global.UserAgent に配置することも可能です](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)。

## API

- [new UserAgent](#new-useragent) - create a UserAgent instance.

| properties                                                                    | value       |                   |
|-------------------------------------------------------------------------------|-------------|-------------------|
| <a name="OS">[`UserAgent.OS`](#os)                                            | "iOS"       | OS name           |
| <a name="OS_VERSION">[`UserAgent.OS_VERSION`](#os_version)                    | "8.4.0"     | OS version        |
| <a name="MOBILE">[`UserAgent.MOBILE`](#mobile)                                | true        | is Mobile(Android or iOS) |
| <a name="BROWSER">[`UserAgent.BROWSER`](#browser)                             | "Safari"    | Browser name      |
| <a name="BROWSER_ENGINE">[`UserAgent.BROWSER_ENGINE`](#browser_engine)        | "WebKit"    | Browser Engine    |
| <a name="BROWSER_VERSION">[`UserAgent.BROWSER_VERSION`](#browser_version)     | "8.4.0"     | Browser Version   |
| <a name="USER_AGENT">[`UserAgent.USER_AGENT`](#user_agent)                    | "Mozilla..." | UserAgent        |
| <a name="LANGUAGE">[`UserAgent.LANGUAGE`](#language)                          | "en"        | Content Language  |
| <a name="WEB_VIEW">[`UserAgent.WEB_VIEW`](#web_view)                          | false       | is WebView        |
| <a name="DEVICE">[`UserAgent.DEVICE`](#device)                                | "iPhone 5"  | Device name       |
| <a name="TOUCH_3D">[`UserAgent.TOUCH_3D`](#device)                            | false       | 3D Touch function |
| <a name="AOSP">[`UserAgent.AOSP`](#aosp)                                      | false       | is AOSP Stock Browser |
| <a name="ES5">[`UserAgent.ES5`](#es5)                                         | true        | ES5 ready         |
| <a name="ES6">[`UserAgent.ES6`](#es6)                                         | false       | ES6/ES2015 ready  |
| <a name="ES2015">[`UserAgent.ES2015`](#es6)                                   | false       | ES6/ES2015 ready  |
| <a name="CARRIER">[`UserAgent.CARRIER`](#carrier)                             | ""          | Telecom carrier   |
| <a name="FEATURE_PHONE">[`UserAgent.FEATURE_PHONE`](#feature_phone)           | false       | is Feature Phone  |
| <hr>                                                                          | <hr>        | <hr>              |
| <a name="iOS">[`UserAgent.iOS`](#ios)                                         | true        | is iOS            |
| <a name="Mac">[`UserAgent.Mac`](#mac)                                         | false       | is Mac OS X       |
| <a name="macOS">[`UserAgent.macOS`](#mac)                                     | false       | is macOS (alias)  |
| <a name="Android">[`UserAgent.Android`](#android)                             | false       | is Android        |
| <a name="Windows">[`UserAgent.Windows`](#windows)                             | false       | is Windows        |
| <hr>                                                                          | <hr>        | <hr>              |
| <a name="IE">[`UserAgent.IE`](#ie)                                            | false       | is IE             |
| <a name="Edge">[`UserAgent.Edge`](#edge)                                      | false       | is Edge           |
| <a name="WebKit">[`UserAgent.WebKit`](#webkit)                                | true        | is WebKit         |
| <a name="Firefox">[`UserAgent.Firefox`](#firefox)                             | false       | is Firefox        |
| <a name="Chrome">[`UserAgent.Chrome`](#chromium)                              | false       | is Chromium based Browser (alias) |
| <a name="Chromium">[`UserAgent.Chromium`](#chromium)                          | false       | is Chromium based Browser |
| <hr>                                                                          | <hr>        | <hr>              |
| <a name="iPod">[`UserAgent.iPod`](#ipod)                                      | false       | is iPod           |
| <a name="iPad">[`UserAgent.iPad`](#ipad)                                      | false       | is iPad           |
| <a name="iPhone">[`UserAgent.iPhone`](#iphone)                                | false       | is iPhone         |


## new UserAgent

new UserAgent(**userAgent**:String = navigator.userAgent, **options**:Object = {}) はインスタンスを返します。

- **userAgent** が与えられた場合はその値を解析し、各プロパティの値を設定します
    - Browser, NW.js, Electron 環境で、**userAgent** が省略された場合は、navigator.userAgent の値を解析します

- **options** には { **FULL_SCREEN**:Boolean, **FILE_SYSTEM**:Boolean, **DISPLAY_DPR**:Number, **DISPLAY_LONG**:Integer, **DISPLAY_SHORT**:Integer } を指定できます
    - **options** はユニットテスト用です。

```js
var ua = new UserAgent();

ua.OS               // -> "iOS"
ua.OS_VERSION       // -> "8.1.0"
ua.BROWSER          // -> "Safari"
ua.BROWSER_ENGINE   // -> "WebKit"
ua.BROWSER_VERSION  // -> "8.0.0"
ua.USER_AGENT       // -> "Mozilla/5.0 (iPhone; CPU iPhone OS 8_1 like Mac OS X) AppleWebKit/600.1.4 (KHTML, like Gecko) Version/8.0 Mobile/12B411 Safari/600.1.4"
ua.LANGUAGE         // -> "ja"
ua.WEB_VIEW         // -> false
ua.AOSP             // -> false
ua.ES5              // -> true
ua.ES6              // -> false
ua.ES2015           // -> false
// --- OS short-hand properties ---
ua.iOS              // -> true
ua.Mac              // -> false
ua.macOS            // -> false
ua.Android          // -> false
ua.Windows          // -> false
// --- Base browser ---
ua.IE               // -> false
ua.Edge             // -> false
ua.WebKit           // -> true
ua.Firefox          // -> false
ua.Chrome           // -> false
ua.Chromium         // -> false
// --- iOS devices short-hand properties ---
ua.iPod             // -> false
ua.iPad             // -> false
ua.iPhone           // -> true
```

## OS

OS名です。

`"iOS"`, `"Mac"`, `"Android"`, `"Windows"`, `"Chrome OS"`, `"Firefox OS"` または `""` になります。

Feature Phone では常に "" を返します。

## OS_VERSION

Android, iOS, Windows, Mac の OSバージョン番号を SemVer format(`Major.Minor.Patch`)で返します。
それ以外のOSや、未知のOSの場合は `"0.0.0"` を返します。

Feature Phone では常に "" を返します。

```js
var ua = new UserAgent();

// get Major.Minor.Patch version string
ua.OS_VERSION                // -> "4.4.2"

// get Major.Minor version number
parseFloat( ua.OS_VERSION )  // -> 4.4

// get Major version number
parseInt( ua.OS_VERSION )    // -> 4
```

## MOBILE

Android, iOS, Windows Phone, Feature Phone  で true になります。

```js
var ua = new UserAgent()

ua.MOBILE // -> true
```


## BROWSER

ブラウザ名です。判別出来ない場合は空文字列 `""` になります。

Feature Phone では常に "" を返します。

以下は `UserAgent#BROWSER` と実際のブラウザの対応状況です。


| `UserAgent#BROWSER` | Candidate                                     |
|---------------------|-----------------------------------------------|
| "Chrome"            | **Chromium based browser or WebView**<br>- Chrome<br>- Chrome for Android<br>- Samsung Browser <br>- Amazon Silk browser (FireOS >= 5) |
| "Firefox"           | **Gecko based browser**<br>- Firefox          |
| "Edge"              | **EdgeHTML based browser**<br>- Microsoft Edge                                |
| "IE"                | **Trident based browser**<br>- Internet Explorer (IE6 - IE11)                |
| "Safari"            | **WebKit based browser**<br>- Mac Safari<br>- Mobile Safari |
| "AOSP"              | **WebKit based legacy browser**<br>- AOSP browser (Android 2.x - 4.3)<br>- Amazon Silk browser (FireOS < 5) |
| "WebKit"            | **WebKit based browser (exclude Safari and AOSP)** |
| "Chrome for iOS"    | **UIWebKit / WKWebKit based browser**<br>- Chrome for iOS |
| ""                  | Unknown browser                               |


## BROWSER_ENGINE

ブラウザエンジン名です。 `"Blink"`, `"Gecko"`, `"Trident"`, `"EdgeHTML"`, `"WebKit"` または `""` の何れかになります。

Feature Phone では常に "" を返します。

以下は、`UserAgent#Browser` と `UserAgent#BROWSER_ENGINE` の対応状況です。

| `UserAgent#BROWSER` | `UserAgent#BROWSER_ENGINE`   |
|---------------------|---------------------|
| "Chrome"            | "Blink"             |
| "Firefox"           | "Gecko"             |
| "IE"                | "Trident"           |
| "Edge"              | "EdgeHTML" (UserAgent.js version >= 0.1.0)<br>"Trident" (UserAgent.js version < 0.1.0) |
| "AOSP"              | "WebKit"            |
| "Safari"            | "WebKit"            |
| "WebKit"            | "WebKit"            |
| "Chrome for iOS"    | "WebKit"            |
| ""                  | ""                  |

## BROWSER_VERSION

ブラウザのバージョン番号です。SemVer formatです。取得出来ない場合は `"0.0.0"` を返します。

Feature Phone では常に `"0.0.0"` を返します。

```js
var ua = new UserAgent();

ua.BROWSER_VERSION                // -> "30.0.0"
parseFloat( ua.BROWSER_VERSION )  // -> 30.0
parseInt( ua.BROWSER_VERSION )    // -> 30
```

## USER_AGENT

判別に使用した userAgent を格納しています。

```js
var ua = new UserAgent(navigator.userAgent);

ua.USER_AGENT // -> "Mozilla/5.0 (Linux; Android 4.3; Nexus 7 Build/JWR66N) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/27.0.1453.111 Safari/537.36";
```

## LANGUAGE

`navigator.language` (*"language-cultureCode"* フォーマットの文字列) から language 部分を取り出した物になります。

| navigator.language | LANGUAGE |
|--------------------|----------|
| "en-US"            | "en"     |
| "ja-JP"            | "ja"     |

```js
var ua = new UserAgent();

ua.LANGUAGE // -> "en"
```


## WEB_VIEW

WebView でページを表示している場合に true になります。

Feature Phone では常に false を返します。

| Type                 | OS      | Facebook | Twitter | Line | その他 | 備考 |
|----------------------|---------|----------|----------|------|-------|----|
| WKWebView            | 8+     | ✅ | ✅ | ✅ | 🉑 | 判別可能です |
| UIWebView            |         | ✅ | ✅ | ✅ | 🉑 | 判別可能です |
| Chromium<br>WebView  | 4.4+    | ✅ | ✅ | ✅ | 🉑 | 判別可能です |
| AOSP/WebKit<br>WebView | 4.3未満 | ❌ | ❌ | ❌ | ❌ | 判別不能です<br />常にfalseになります |

```js
var ua = new UserAgent();

ua.WEB_VIEW // -> true
```

## DEVICE

Android, iOS, Feature Phone のデバイス名です。それ以外のデバイス(Windows Phone や Firefox OS 端末)には対応していません。

```js
var ua = new UserAgent();

ua.DEVICE // -> "iPhone 5s"
```

iOS デバイスも可能な限り判別を行っていますが、一部判別できない端末が存在します。

以下は制限になります。

- iPhone 5c は `"iPhone 5"` になります
- iPad 1 と iPad mini は `"iPad 2"` になります
- iPad mini 3 と iPad Air は `"iPad mini 2"` になります

新発売された iOS デバイスで UserAgent.js の対応が完了していない物については `"iPhone x"`, `"iPad x"`, `"iPod x"` を返す場合があります。

## TOUCH_3D

3D Touch が利用可能なデバイスで true になります。

以下のデバイスで true になります。

- iPhone
    - iPhone 6s
    - iPhone 6s Plus
    - iPhone 7
    - iPhone 7 Plus
- iPad
    - iPad Pro (iOS 10 + Apple pencil)
    - iPad Pro 9.7inch (iOS 10 + Apple pencil)

```js
var ua = new UserAgent();

ua.TOUCH_3D // -> true or false
```

## AOSP

Android 4.4 未満に搭載されていた WebKit ベースのブラウザ(AOSP Stock Browser, Android Browser) でページを表示している場合に true になります。

```js
var ua = new UserAgent();

ua.AOSP // -> true
```

## iOS

iOS で true になります。

```js
var iPhone6 = "Mozilla/5.0 (iPhone; CPU iPhone OS 8_0 like Mac OS X) AppleWebKit/536.26 (KHTML, like Gecko) Version/6.0 Mobile/10A403 Safari/8536.25";
var ua = new UserAgent(iPhone6);

ua.iOS // -> true
```

## Mac
## macOS

Mac OS X で true になります。 `UserAgent#macOS` は `UserAgent#Mac` の alias になります。

```js
var ua = new UserAgent();

ua.Mac   // -> true
ua.macOS // -> true
```

## Android

Android で true になります。

```js
var Nexus5 = "Mozilla/5.0 (Linux; Android 4.4; Nexus 5 Build/BuildID) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/30.0.0.0 Mobile Safari/537.36";
var ua = new UserAgent(Nexus5);

ua.Android // -> true
```

## Windows

Windows で true になります。

```js
var ua = new UserAgent();

ua.Windows // -> true
```

## IE
## Edge
## WebKit
## Firefox
## Chrome
## Chromium

該当するブラウザで true になります。デフォルトは false です。

以下は `UserAgent#BROWSER` と `UserAgent#IE`, `UserAgent#Edge`, `UserAgent#WebKit`, `UserAgent#Firefox`, `UserAgent#Chromium` の対応状況です。 `UserAgent#Chrome` は `UserAgent#Chromium` の alias です。

| `BROWSER`           | `IE`   | `Edge` | `WebKit` | `Firefox` | `Chromium` |
|---------------------|--------|--------|----------|-----------|------------|
| "IE"                | true   |        |          |           |            |
| "Edge"              |        | true   |          |           |            |
| "Safari"            |        |        | true     |           |            |
| "AOSP"              |        |        | true     |           |            |
| "WebKit"            |        |        | true     |           |            |
| "Chrome for iOS"    |        |        | true     |           |            |
| "Firefox"           |        |        |          | true      |            |
| "Chrome"            |        |        |          |           | true       |
| ""                  |        |        |          |           |            |


## ES5

ES5 をサポートしている環境で true になります。
ES6 (またはそれ以上) をサポートしている環境でも true になります。

```js
var ua = new UserAgent();

ua.ES5 // -> true
```

- このプロパティは Object.keys をサポートしている環境で true を返します

## ES6

ES6 (ES2015) をサポートしている環境で true になります。こちらはまだ実験的な機能です。  


```js
var ua = new UserAgent();

ua.ES6    // -> true
ua.ES2015 // -> true (こちらも利用できます)
```

- このプロパティは String.raw をサポートしている環境で true を返します

## CARRIER

通信キャリア名を返します。返す文字列は、"DOCOMO", "KDDI", "SOFTBANK" または "" です。

このプロパティは Feature Phone用です。 Smart Phone では機能しません。

```js
var ua = new UserAgent("DoCoMo/2.0 P07A3(c500;TB;W24H15)");

ua.CARRIER        // -> "DOCOMO"
ua.FEATURE_PHONE  // -> true
ua.DEVICE         // -> "P07A3"
```

## FEATURE_PHONE

Feature Phone で true を返します。

## iPod

iPod で true を返します

## iPad

iPad で true を返します

## iPhone

iPhone で true を返します

```js
var ua = new UserAgent("Mozilla/5.0 (iPhone; CPU iPhone OS 8_1 like Mac OS X) AppleWebKit/600.1.4 (KHTML, like Gecko) Version/8.0 Mobile/12B411 Safari/600.1.4");

ua.iPhone // -> true
```


## UserAgent.prototype.get

UserAgent.prototype.get(**prop**:String):Any は、IE8 などの ES3 未満の古いブラウザ用です。  
ES5 以上の環境ではこのメソッドは使用せず、プロパティを直接参照してください。

```js
var Nexus5 = "Mozilla/5.0 (Linux; Android 4.4; Nexus 5 Build/BuildID) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/30.0.0.0 Mobile Safari/537.36";
var ua = new UserAgent(Nexus5);

if (ua.ES5) {
    ua.OS                   // -> "Android"
    ua.OS_VERSION           // -> "4.4.0"
} else {
    ua.get("OS");           // -> "Android"
    ua.get("OS_VERSION");   // -> "4.4.0"
}
```

## UserAgent.prototype.set

UserAgent.prototype.set(**prop**:String, **value**:Any):void は、IE8 などの ES3 未満の古いブラウザ用です。  
ES5 以上の環境ではこのメソッドは使用せず、プロパティに直接代入してください。

```js
var Nexus5 = "Mozilla/5.0 (Linux; Android 4.4; Nexus 5 Build/BuildID) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/30.0.0.0 Mobile Safari/537.36";
var ua = new UserAgent(Nexus5);

if (ua.ES5) {
    ua.LANGUAGE = "en";
} else {
    ua.set("LANGUAGE", "en"); // -> "4.4.0"
}
```
