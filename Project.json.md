## Project.json

App startup configuration of the most important entrance, related to the competence, the mapping function menu, provided a number of tasks such as processing functions.

eg.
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


Most developers do not need to know all the internal details, using a common configuration items to deal with it.