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

