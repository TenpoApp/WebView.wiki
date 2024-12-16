### 注意点

* HTTPSの使用: 実装するページはHTTPSを必ず使用してください。

# 実装例

### JavaScript

```js
$('#btn-user_id').on('click',function(){
    if (window.webkit) {
        window.webkit.messageHandlers.app.postMessage('user_id');
    } else {
        window.app.postMessage('user_id');
    }
});
window.appUid = function(user_id){
    // user_id取得処理
}
```