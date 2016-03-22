UserAgent.js is detect the OS, Browser and WebView from UserAgent string.

```js
var ua = new UserAgent();

ua.OS               // -> "iOS"
ua.OS_VERSION       // -> "8.1.0"
ua.MOBILE           // -> true
ua.BROWSER          // -> "Safari"
ua.BROWSER_ENGINE   // -> "WebKit"
ua.BROWSER_VERSION  // -> "8.0.0"
ua.USER_AGENT       // -> "Mozilla/5.0 (iPhone; CPU iPhone OS 8_1 like Mac OS X) AppleWebKit/600.1.4 (KHTML, like Gecko) Version/8.0 Mobile/12B411 Safari/600.1.4"
ua.DEVICE           // -> "iPhone 5s"
ua.LANGUAGE         // -> "ja"
ua.WEB_VIEW         // -> false
ua.AOSP             // -> false
// --- shorthand ---
ua.iOS              // -> true
ua.Android          // -> false
```

## iOS Device detection

UserAgent.js を使うと、通常では難しい iOS デバイスの特定が JavaScript レベルで可能になります。以下の iOS デバイスを判別できます。

| iOS Device        | detect    |
|-------------------|-----------|
| iPhone SE         | :o:       |
| iPhone 6s Plus    | :o:       |
| iPhone 6s         | :o:       |
| iPhone 6 Plus     | :o:       |
| iPhone 6          | :o:       |
| iPhone 5s         | :o:       |
| iPhone 5c         | iPhone 5c ではなく iPhone 5 として認識します |
| iPhone 5          | :o:       |
| iPhone 4s         | :o:       |
| iPhone 4          | :o:       |
| iPhone 3GS        | :o:       |
| iPhone 3G         | :o:       |
| iPad Pro 9.7      | :o:       |
| iPad Pro          | :o:       |
| iPad Air 2        | :o:       |
| iPad Air          | :o:       |
| iPad 4            | :o:       |
| iPad 3            | :o:       |
| iPad 2            | :o:       |
| iPad              | iPad ではなく iPad 2 として認識します |
| iPad mini 4       | :o:       |
| iPad mini 3       | :o:       |
| iPad mini 2       | :o:       |
| iPad mini         | iPad mini ではなく iPad 2 として認識します |
| iPod touch 6      | :o:       |
| iPod touch 5      | :o:       |
| iPod touch 4      | :o:       |
| iPod touch 3      | :o:       |

拡大表示/互換表示を持っている端末では、それらのモード中は1サイズ下の端末として認識する場合があります。

| iOS Device        | 拡大表示/互換表示中 |
|-------------------|-----------|
| iPhone 6s Plus    | iPhone 6s Plus ではなく iPhone 6s として認識します |
| iPhone 6s         | iPhone 6s ではなく iPhone SE として認識します |
| iPhone 6 Plus     | iPhone 6 Plus ではなく iPhone 6  として認識します |
| iPhone 6          | iPhone 6  として認識します |

