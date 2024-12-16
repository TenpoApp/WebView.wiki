### 注意点

* HTTPSの使用: 実装するページはHTTPSを必ず使用してください。

# 実装例

### JavaScript

```js
$('#btn-user_id').on('click',function(){
    if (window.webkit) {
        window.webkit.messageHandlers.app.postMessage('uid');
    } else {
        window.app.postMessage('uid');
    }
});
window.appUid = function(uid){
    // uid取得処理
}
```