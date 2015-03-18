#### project.json
---
最重要的App启动入口配置，涉及到权限，菜单，窗体样式，任务，特殊功能等.

######**一般情况下，合作开发者只需要关心minSize、size、maxsize的问题**

[(参考)Mac主流显示分辨率](https://github.com/Romanysoft/working/wiki/Mac%E4%B8%BB%E6%B5%81%E6%98%BE%E7%A4%BA%E5%88%86%E8%BE%A8%E7%8E%87)
---

简单示例：
```javascript
{
    "AppExInfoDescription" : "set App other information",
    "AppExInfo" : {
        "enableHttpServer" : true,
        "onlyBuildInServer": false,
        "enableNativeRate":true,
        "autoOffset": true,
        "minSize" : [900, 630],
        "size" : [900, 630],
        "#maxSize" : [1024, 500],
        "hasTitleBar" : true,
        "hasShadow" : true,
        "hasTextured" : true,
        "hasUnifiedTitleAndToolbarWindow" : true,
        "hasCloseControls" : true,
        "hasMinimizeControls" : true,
        "hasResizeControls" : true,
        "hasToolbarButtonControls" : true,
        "hideCloseButton" : false,
        "hideMiniaturizeButton": false,
        "hideZoomButton" : false,
        "hideToolbarButton" : false,
        "hideDocumentIconButton" : false,
        "hideDocumentVersionsButton" : false,
        "hideFullScreenButton" : true,
        "menuHideList" : [
            {"tag":100,"hide":true},
            {"tag":200,"hide":false}
        ],
        "menuTitleList" : [
            {"tag":901,"title":"","method":"re", "descript":"About"},
            {"tag":907,"title":"","method":"re", "descript":"Hide"},
            {"tag":911,"title":"","method":"re", "descript":"Quit"}
        ]
    },
    "EnableIAP" : false
}
```

---
##### 配置说明
内置的关键Key

1. "AppExInfoDescription"：产品信息配置描述
1. "AppExInfo"：           产品详细的配置信息
1. "EnableIAP":            内置购买功能是否开启
1. "Tasks": 前提任务处理

---
##### "AppExInfo"
1. "enableHttpServer":是否开启HttpServer
1. "onlyBuildInServer":是否使用内置的HttpServer服务器
1. "startPage":指定启动url。可以使用带环境变量${BUNDEL_RESOURCE}的格式。如："http://www.baidu.com:%hu" (备注，也就说你指定本地url，也可以使用网络url)
1. "serverPort":指定HttpServer 所有使用的端口：如: 8080 (一般都是特定App分配的服务器端口)
1. "enableNativeRate":是否开启本地提醒评价及技术支持引导
1. "autoOffset" :窗体的位置及大小偏移设置，是否采用自动处理机制
1. "minSize":App应用程序窗体最小尺寸(宽度,高度)
1. "size":App应用程序默认的窗体尺寸(宽度,高度)
1. "maxSize":App应用程序窗体最大尺寸(宽度,高度)
1. "hasTitleBar":App是否显示标题栏
1. "hasShadow":App是否显示阴影
1. "hasTextured": 是否启动Texture
1. "hasUnifiedTitleAndToolbarWindow": 是否允许未定义标题及工具栏的窗体
1. "hasCloseControls":App窗体是否含有关闭控件
1. "hasMinimizeControls":App窗体是否含有最小化控件
1. "hasResizeControls":App窗体是否含义改变尺寸控件
1. "hasToolbarButtonControls":App窗体是否含有工具栏控件
1. "hideCloseButton":App窗体是否隐藏关闭按钮
1. "hideMiniaturizeButton":App窗体是否隐藏最小化按钮
1. "hideZoomButton":App窗体是否隐藏缩放按钮
1. "hideToolbarButton":App窗体是否隐藏工具栏按钮
1. "hideDocumentIconButton":App窗体是否隐藏文档图标按钮
1. "hideDocumentVersionsButton":App窗体是否隐藏文档版本信息按钮
1. "hideFullScreenButton":App窗体是否隐藏全屏按钮
1. "reviewURL":评价链接
1. "FAQURL":FAQ链接
1. "BuyURL":购买链接

---
(其他内置部分处理，暂不公开)

##### "AppExInfo" -- menuHideList （系统菜单显示隐藏控制）及  menuTitleList (系统菜单标题处理)
```javascript
        "menuHideList" : [
            {"tag":100,"hide":true},
            {"tag":200,"hide":false}
        ]
```
```javascript
        "menuTitleList" : [
            {"tag":901,"title":"","method":"re", "descript":"About"},
            {"tag":907,"title":"","method":"re", "descript":"Hide"},
            {"tag":911,"title":"","method":"re", "descript":"Quit"}
        ]

		//标题处理方式 method: 包括：rp (默认替换) 、p+ (前缀方式加入)、+s (以后缀的方式加入)、re (替换源标题内置变量)
```



[点击系统菜单标签说明](https://github.com/Romanysoft/working/wiki/%E7%B3%BB%E7%BB%9F%E8%8F%9C%E5%8D%95%E6%A0%87%E7%AD%BE%E8%AF%B4%E6%98%8E)

#### "Task" -- 前提条件处理任务配置

简单示例：解压特定文件到特定目录
```javascript
    "Tasks":[
    	{
    		"id":"task1",
    		"descript":"unzip core_data.zip",
             "conditionType":"||",
             "conditions":[{"key":"core_data_version", "op":"<", "value":100100400},{"type":"path_exist","path":"${HOME}/Resources/config.plist", "value":false}],
    		"taskAppPath":"${BUNDEL_PLUGIN}/EasyZip",
    		"command":["-i", "${BUNDEL_RESOURCE}/data/python/Resources/core_data.zip", "-o", "${HOME}/Resources", "-u", "-d"],
    		"environmentDic":{},
    		"currentDirectoryPath":"",
    		"waitUntilExit":true,
    		"dependences":[]
    	}
    ]
```
