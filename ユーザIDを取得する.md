### 注意点

* HTTPSの使用: 実装するページはHTTPSを必ず使用してください。

# 実装例

### JavaScript

```js
// ユーザIDを取得イベント
$('#btn-uid').on('click',function(){
    if (window.webkit) {
        window.webkit.messageHandlers.app.postMessage('uid');
    } else {
        window.app.postMessage('uid');
    }
});
// ユーザID取得
window.appUid = function(uid){
}
```