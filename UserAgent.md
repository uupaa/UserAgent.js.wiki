## Namespace

UserAgent.js is located in global.WebModule.UserAgent.
To invoke more easily, [it can also be placed in global.UserAgent](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> UserAgent.js の名前空間は global.WebModule.UserAgent です。
> より手軽に呼び出せるように、[global.UserAgent に配置することも可能です](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)。

## API

- [UserAgent.DISABLE_CACHE](#disable_cache)
- [UserAgent.parse](#useragentparse)
- [new UserAgent](#new-useragent)

## UserAgent.DISABLE_CACHE

**UserAgent.DISABLE_CACHE:Boolean = false** は **new UserAgent(...)** の動作を切り替えます。デフォルトは false (キャッシュ有効)です。

一般的なユースケースにおいては new UserAgent() で毎回判別を行うのは無駄です。一度判別した結果を参照し続けるほうが低コストと考えられるため、デフォルトではキャッシュが有効になっています。

キャッシュが不要な場合は true を設定します。

## UserAgent.parse

UserAgent.parse(**userAgent**:String = navigator.userAgent, **options**:Object = {}) はUserAgentをパースし、環境の判別を行い、その結果を Object で返します。

UserAgent.parse() は UserAgent.DISABLE_CACHE の値に関わらず、呼び出すたびに環境を判別して結果を返します。

- **userAgent** が与えられた場合はその値を解析します。Browser, NW.js, Electron で userAgent の値が省略された場合は navigator.userAgent の値を解析します
    - **userAgent** はキャッシュが存在する場合は無視されます

- **options** には { **FULL_SCREEN**:Boolean, **FILE_SYSTEM**:Boolean, **DISPLAY_DPR**:Number, **DISPLAY_LONG**:Integer, **DISPLAY_SHORT**:Integer } を指定できます
    - **options** はユニットテスト用です。テスト用途以外には使用しないでください
    - **options** はキャッシュが存在する場合は無視されます

- OS_VERSION や BROWSER_VERSION は SemVer format string (`Major.Minor.Patch`)で返します
    - 例: ua.BROWSER_VERSION = "44.0.3"
    - MajorとMinor番号がほしい場合は `parseFloat(ua.BROWSER_VERSION)` で数値の `44.0` を取得できます
    - Majorバージョン番号のみ欲しい場合は `parseInt(ua.BROWSER_VERSION)` で数値の `44` を取得できます


```js
var ua = UserAgent.parse();

ua.OS               // -> "iOS"
ua.OS_VERSION       // -> "8.1.0"
ua.PC               // -> false
ua.MOBILE           // -> true
ua.BROWSER          // -> "Safari"
ua.BASE_BROWSER     // -> "WebKit"
ua.BROWSER_ENGINE   // -> "WebKit"
ua.BROWSER_VERSION  // -> "8.0.0"
ua.USER_AGENT       // -> "Mozilla/5.0 (iPhone; CPU iPhone OS 8_1 like Mac OS X) AppleWebKit/600.1.4 (KHTML, like Gecko) Version/8.0 Mobile/12B411 Safari/600.1.4"
ua.LANGUAGE         // -> "ja"
ua.WEB_VIEW         // -> false
ua.DEVICE           // -> "iPhone 5"
ua.TOUCH_3D         // -> false
ua.CARRIER          // -> ""
ua.FEATURE_PHONE    // -> false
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
ua.Firefox          // -> false
ua.Chrome           // -> false
ua.Safari           // -> true
ua.Silk             // -> false
ua.AOSP             // -> false
ua.WebKit           // -> true
ua.Chromium         // -> false
// --- iOS devices short-hand properties ---
ua.iPod             // -> false
ua.iPad             // -> false
ua.iPhone           // -> true
ua.Kindle           // -> false
```

| properties                                                          | value       |                   |
|---------------------------------------------------------------------|-------------|-------------------|
| <a name="DISABLE_CACHE">[`UserAgent.DISABLE_CACHE`](#disable_cache) | false       | disable cache     |
| <hr>                                                                | <hr>        | <hr>              |
| <a name="OS">[`OS`](#os)                                            | "iOS"       | OS name           |
| <a name="OS_VERSION">[`OS_VERSION`](#os_version)                    | "8.4.0"     | OS version        |
| <a name="PC">[`PC`](#pc)                                            | false       | is PC / Desktop   |
| <a name="MOBILE">[`MOBILE`](#mobile)                                | true        | is Mobile(Android or iOS) |
| <a name="BROWSER">[`BROWSER`](#browser)                             | "Safari"    | Browser name      |
| <a name="BASE_BROWSER">[`BASE_BROWSER`](#base_browser)              | "WebKit"    | Base Browser name |
| <a name="BROWSER_ENGINE">[`BROWSER_ENGINE`](#browser_engine)        | "WebKit"    | Browser Engine    |
| <a name="BROWSER_VERSION">[`BROWSER_VERSION`](#browser_version)     | "8.4.0"     | Browser Version   |
| <a name="USER_AGENT">[`USER_AGENT`](#user_agent)                    | "Mozilla..." | UserAgent        |
| <a name="LANGUAGE">[`LANGUAGE`](#language)                          | "en"        | Content Language  |
| <a name="WEB_VIEW">[`WEB_VIEW`](#web_view)                          | false       | is WebView        |
| <a name="DEVICE">[`DEVICE`](#device)                                | "iPhone 5"  | Device name       |
| <a name="TOUCH_3D">[`TOUCH_3D`](#device)                            | false       | 3D Touch function |
| <a name="CARRIER">[`CARRIER`](#carrier)                             | ""          | Telecom carrier   |
| <a name="FEATURE_PHONE">[`FEATURE_PHONE`](#feature_phone)           | false       | is Feature Phone  |
| <a name="ES5">[`ES5`](#es5)                                         | true        | ES5 ready         |
| <a name="ES6">[`ES6`](#es6)                                         | false       | ES6/ES2015 ready  |
| <a name="ES2015">[`ES2015`](#es6)                                   | false       | ES6/ES2015 ready  |
| <hr>                                                                | <hr>        | <hr>              |
| <a name="iOS">[`iOS`](#ios)                                         | true        | is iOS            |
| <a name="Mac">[`Mac`](#mac)                                         | false       | is Mac OS X       |
| <a name="macOS">[`macOS`](#mac)                                     | false       | is macOS (alias)  |
| <a name="Android">[`Android`](#android)                             | false       | is Android        |
| <a name="Windows">[`Windows`](#windows)                             | false       | is Windows        |
| <hr>                                                                | <hr>        | <hr>              |
| <a name="IE">[`IE`](#ie)                                            | false       | is IE             |
| <a name="Edge">[`Edge`](#edge)                                      | false       | is Edge           |
| <a name="Firefox">[`Firefox`](#firefox)                             | false       | is Firefox        |
| <a name="Chrome">[`Chrome`](#chromium)                              | false       | is Chromium based Browser (alias) |
| <a name="Safari">[`Safari`](#safari)                                | true        | is Safari         |
| <a name="Silk">[`Silk`](#silk)                                      | false       | is Amazon Silk    |
| <a name="AOSP">[`AOSP`](#aosp)                                      | false       | is AOSP Stock Browser |
| <a name="WebKit">[`WebKit`](#webkit)                                | true        | is WebKit         |
| <a name="Chromium">[`Chromium`](#chromium)                          | false       | is Chromium based Browser |
| <hr>                                                                | <hr>        | <hr>              |
| <a name="iPod">[`iPod`](#ipod)                                      | false       | is iPod           |
| <a name="iPad">[`iPad`](#ipad)                                      | false       | is iPad           |
| <a name="iPhone">[`iPhone`](#iphone)                                | false       | is iPhone         |
| <a name="Kindle">[`Kindle`](#kindle)                                | false       | is Kindle         |

## new UserAgent

new UserAgent(**userAgent**:String = navigator.userAgent, **options**:Object = {}) は必要に応じて UserAgent.parse() を呼び出し、その結果の Object を返します。

**new UserAgent()** は **UserAgent.DISABLE_CACHE** の値で動作が異なります

- **UserAgent.DISABLE_CACHE** = false
    - キャッシュが存在する場合は UserAgent.parse() を実行せずキャッシュを返します(キャッシュが存在する場合は userAgent や options の内容を無視します)
    - キャッシュが存在しない場合は  UserAgent.parse() を実行し、その結果をキャッシュします
- **UserAgent.DISABLE_CACHE** = true
    - 環境の判別を行い、その結果を返します
    - キャッシュは参照せず、キャッシュも行いません

## OS

OS名です。

`"iOS"`, `"Mac"`, `"Android"`, `"Windows"`, `"Chrome OS"`, `"Firefox OS"` または `""` になります。

Feature Phone では常に "" を返します。

## OS_VERSION

Android, iOS, Windows, macOS の OSバージョン番号を SemVer format(`Major.Minor.Patch`)で返します。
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

## PC

モバイル環境以外で true になります。

Feature Phone では常に false になります。

```js
var ua = new UserAgent()

ua.PC     // -> true
ua.MOBILE // -> false
```

## MOBILE

Android, iOS, Windows Phone, Feature Phone で true になります。

```js
var ua = new UserAgent()

ua.PC     // -> false
ua.MOBILE // -> true
```


## BROWSER

ブラウザ名です。判別出来ない場合は空文字列 `""` になります。

以下は `BROWSER` の値と実際のブラウザの対応状況です。

| **BROWSER**         | Candidate                                                       |
|---------------------|-----------------------------------------------------------------|
| "Chrome"            | **Chromium based browser or WebView**<br>- Chrome<br>- Chrome for Android<br>- Samsung Browser |
| "Firefox"           | **Gecko based browser**<br>- Firefox                            |
| "IE"                | **Trident based browser**<br>- Internet Explorer (IE6 - IE11)   |
| "Edge"              | **EdgeHTML based browser**<br>- Microsoft Edge                  |
| "AOSP"              | **WebKit based legacy browser**<br>- AOSP browser (Android 2.x - 4.3) |
| "Safari"            | **WebKit based browser**<br>- Mac Safari<br>- Mobile Safari     |
| "WebKit"            | **WebKit based browser (exclude Safari and AOSP)**              |
| "Chrome for iOS"    | **UIWebKit / WKWebKit based browser**<br>- Chrome for iOS       |
| "Silk"              | **Amazon Silk browser**                                         |
| ""                  | Unknown browser                                                 |

Feature Phone では常に "" を返します。

## BASE_BROWSER

ベースとなるブラウザ名です。`"Chromium"`, `"Firefox"`, `"IE"`, `"Edge"`, `"WebKit"` または `""` のいずれかになります。

**BROWSER** と **BASE_BROWSER** の対応は以下のようになっています。

| **BROWSER**       | **BASE_BROWSERS** |
|-------------------|-------------------|
| "Chrome":         | "Chromium"        |
| "Firefox":        | "Firefox"         |
| "IE":             | "IE"              |
| "Edge":           | "Edge"            |
| "AOSP":           | "WebKit"          |
| "Safari":         | "WebKit"          |
| "WebKit":         | "WebKit"          |
| "Chrome for iOS": | "WebKit"          |
| "Silk":           | "WebKit" or "Blink" if OS_VERSION >= 4.4 |

Feature Phone では常に "" を返します。

## BROWSER_ENGINE

**BASE_BROWSER** を元に作成するブラウザエンジン名です。 `"Blink"`, `"Gecko"`, `"Trident"`, `"EdgeHTML"`, `"WebKit"` または `""` の何れかになります。

Feature Phone では常に "" を返します。

以下は、`UserAgent#BASE_BROWSER` と `UserAgent#BROWSER_ENGINE` の対応表です。

| `UserAgent#BROWSER` | `UserAgent#BROWSER_ENGINE`   |
|---------------------|---------------------|
| "Chrome"            | "Blink"             |
| "Firefox"           | "Gecko"             |
| "IE"                | "Trident"           |
| "Edge"              | "EdgeHTML"          |
| "WebKit"            | "WebKit"            |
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

| Type                   | OS      | Facebook | Twitter | Line | その他 | 備考 |
|------------------------|---------|----------|----------|------|-------|----|
| WKWebView              | 8以上   | ✅ | ✅ | ✅ | 🉑 | 判別可能です |
| UIWebView              |         | ✅ | ✅ | ✅ | 🉑 | 判別可能です |
| Chromium<br>WebView    | 4.4以上 | ✅ | ✅ | ✅ | 🉑 | 判別可能です |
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

発売されたばかりの iOS デバイスで、UserAgent.js の対応が完了していない物については `"iPhone x"`, `"iPad x"`, `"iPod x"` といった特殊なデバイス名を返す場合があります。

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

## CARRIER

通信キャリア名を返します。返す文字列は、"DOCOMO", "KDDI", "SOFTBANK" または "" です。

このプロパティは Feature Phone用です。Smart Phone では機能しません。

```js
var ua = new UserAgent("DoCoMo/2.0 P07A3(c500;TB;W24H15)");

ua.CARRIER        // -> "DOCOMO"
ua.FEATURE_PHONE  // -> true
ua.DEVICE         // -> "P07A3"
```

## FEATURE_PHONE

Feature Phone で true を返します。

## ES5

ES5 をサポートしている環境で true になります。
ES6 (またはそれ以上) をサポートしている環境でも true になります。

```js
var ua = new UserAgent();

ua.ES5 // -> true
```

- このプロパティは Object.keys をサポートしている環境で true を返します

## ES6
## ES2015

ES6 (ES2015) をサポートしている環境で true になります。こちらはまだ実験的な機能です。  


```js
var ua = new UserAgent();

ua.ES6    // -> true
ua.ES2015 // -> true (こちらも利用できます)
```

- このプロパティは String.raw をサポートしている環境で true を返します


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
## Firefox
## Chrome
## Safari
## Silk
## AOSP
## WebKit
## Chromium

該当するブラウザで true になります。デフォルトは false です。

以下は `UserAgent#BROWSER` との対応状況です。

| `#BROWSER`          | `#IE`  | `#Edge` | `#WebKit` | `#Firefox` | `#Chromium` |
|---------------------|--------|---------|-----------|------------|-------------|
| "IE"                | true   |         |           |            |             |
| "Edge"              |        | true    |           |            |             |
| "Firefox"           |        |         |           | true       |             |
| "Chrome"            |        |         |           |            | true        |
| "Safari"            |        |         | true      |            |             |
| "Silk"              |        |         | true      |            | true        |
| "AOSP"              |        |         | true      |            |             |
| "WebKit"            |        |         | true      |            |             |
| "Chrome for iOS"    |        |         | true      |            |             |
| ""                  |        |         |           |            |             |

```js
var ua = new UserAgent(); // iPhone 5s

ua.Safari // -> true
ua.WebKit // -> true
```

AOSP は Android 4.4 未満に搭載されていた WebKit ベースのブラウザ(AOSP Stock Browser, Android Browser) で true になります。

```js
var ua = new UserAgent(); // Android 4.1, AOSP Browser

ua.AOSP // -> true
```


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

## Kindle

Amazon Kindle で true を返します。

```js
var ua = new UserAgent(); // Kindle Fire

ua.Kindle // -> true

```

## has
## get

has(**property**:String):Boolean は、property が存在する場合に true を返します。

get(**property**:String):Any は、property が存在する場合に対応する value を返します。

```js
var Nexus5 = "Mozilla/5.0 (Linux; Android 4.4; Nexus 5 Build/BuildID) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/30.0.0.0 Mobile Safari/537.36";
var ua = new UserAgent(Nexus5);

ua.OS                   // -> "Android"
ua.OS_VERSION           // -> "4.4.0"

ua.has("OS");           // -> true
ua.get("OS");           // -> "Android"
ua.get("OS_VERSION");   // -> "4.4.0"
```
