[プッシュ情報新規作成API](https://github.com/TenpoApp/API/wiki/プッシュ通知新規作成API)を利用するにはユーザIDが必要になります。

JavaScriptを使用してユーザIDを取得してください。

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