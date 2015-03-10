

####系统菜单与javascript的绑定

很多时候，我们希望自己编写的HTML5界面功能，能够与系统窗体本身的菜单建立其联系。

最简单的需求：

![](http://res.cloudinary.com/dfzokzfi5/image/upload/v1425986527/%E5%85%AC%E5%85%B1/systemMenu.jpg)


那么如何实现呢？

请看源码：

```javascript
    var c$ = {};
    var b$ = BS.b$;

    // 绑定系统Preferences菜单
    c$.bindSystemPreferencesMenu = function(cb){
        "use strict";

        // 获取一个回调函数名称
        var cbName = b$._get_callback(function(info){
            cb && cb(info)
        }, true);

        if(b$.pN){
            var obj = JSON.stringify({menuTag:903, action:cbName}); // menuTag 查看SystemMenus 系统菜单标签说明
            b$.SystemMenus.setMenuProperty(obj);
        }
    };

```