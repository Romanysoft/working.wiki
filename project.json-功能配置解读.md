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


系统菜单标签说明：
```xml
        <menu title="AMainMenu" systemMenu="main" id="29">
            <items>
                <menuItem title="${APP_NAME}" tag="900" id="56">
                    <menu key="submenu" title="${APP_NAME}" systemMenu="apple" id="57">
                        <items>
                            <menuItem title="About ${APP_NAME}" tag="901" id="58">
                                <modifierMask key="keyEquivalentModifierMask"/>
                                <connections>
                                    <action selector="orderFrontStandardAboutPanel:" target="-2" id="142"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Register ..." tag="969" hidden="YES" id="6IP-ap-7mG">
                                <modifierMask key="keyEquivalentModifierMask"/>
                                <connections>
                                    <action selector="showRegisterDialog:" target="546" id="0yM-aT-X8X"/>
                                </connections>
                            </menuItem>
                            <menuItem isSeparatorItem="YES" tag="902" id="236">
                                <modifierMask key="keyEquivalentModifierMask" command="YES"/>
                            </menuItem>
                            <menuItem title="Preferences…" tag="903" keyEquivalent="," id="129"/>
                            <menuItem isSeparatorItem="YES" tag="904" id="143">
                                <modifierMask key="keyEquivalentModifierMask" command="YES"/>
                            </menuItem>
                            <menuItem title="Services" tag="905" id="131">
                                <menu key="submenu" title="Services" systemMenu="services" id="130"/>
                            </menuItem>
                            <menuItem isSeparatorItem="YES" tag="906" id="144">
                                <modifierMask key="keyEquivalentModifierMask" command="YES"/>
                            </menuItem>
                            <menuItem title="Hide ${APP_NAME}" tag="907" keyEquivalent="h" id="134">
                                <connections>
                                    <action selector="hide:" target="-1" id="367"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Hide Others" tag="908" keyEquivalent="h" id="145">
                                <modifierMask key="keyEquivalentModifierMask" option="YES" command="YES"/>
                                <connections>
                                    <action selector="hideOtherApplications:" target="-1" id="368"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Show All" tag="909" id="150">
                                <connections>
                                    <action selector="unhideAllApplications:" target="-1" id="370"/>
                                </connections>
                            </menuItem>
                            <menuItem isSeparatorItem="YES" tag="910" id="149">
                                <modifierMask key="keyEquivalentModifierMask" command="YES"/>
                            </menuItem>
                            <menuItem title="Quit ${APP_NAME}" tag="911" keyEquivalent="q" id="136">
                                <connections>
                                    <action selector="terminate:" target="-3" id="449"/>
                                </connections>
                            </menuItem>
                        </items>
                    </menu>
                </menuItem>
                <menuItem title="File" tag="100" id="1Zx-Uw-SaU">
                    <modifierMask key="keyEquivalentModifierMask"/>
                    <menu key="submenu" title="File" id="6oB-Ld-QWc">
                        <items>
                            <menuItem title="New" tag="101" keyEquivalent="n" id="16D-DC-IMg">
                                <connections>
                                    <action selector="new:" target="546" id="qk4-bb-6VD"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Open…" tag="102" keyEquivalent="o" id="f9U-z1-GKS">
                                <connections>
                                    <action selector="open:" target="546" id="ELg-SC-MHP"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Open Recent" tag="103" id="RwE-M8-Lir">
                                <modifierMask key="keyEquivalentModifierMask"/>
                                <menu key="submenu" title="Open Recent" systemMenu="recentDocuments" id="zTD-dk-1Pa">
                                    <items>
                                        <menuItem title="Clear Menu" tag="103" id="Ubz-ia-sap">
                                            <connections>
                                                <action selector="clearRecentDocuments:" target="-1" id="FI2-E7-3CA"/>
                                            </connections>
                                        </menuItem>
                                    </items>
                                </menu>
                            </menuItem>
                            <menuItem isSeparatorItem="YES" tag="104" id="ynM-bs-6oW"/>
                            <menuItem title="Save" tag="106" keyEquivalent="s" id="y49-Sg-tcR">
                                <connections>
                                    <action selector="saveFile:" target="546" id="xxF-ed-8BS"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Save As…" tag="107" keyEquivalent="S" id="gt0-b7-lrM">
                                <connections>
                                    <action selector="saveFileAs:" target="546" id="r1K-f4-Rah"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Revert to Saved" tag="108" id="Pm1-bQ-cRL">
                                <modifierMask key="keyEquivalentModifierMask"/>
                                <connections>
                                    <action selector="revertToSave:" target="546" id="OKL-xL-qHJ"/>
                                </connections>
                            </menuItem>
                            <menuItem isSeparatorItem="YES" tag="109" id="nWw-YS-LzV"/>
                            <menuItem title="Page Setup…" tag="110" keyEquivalent="P" id="6ou-De-wqk">
                                <connections>
                                    <action selector="runPageLayout:" target="-1" id="LXD-db-1vP"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Print…" tag="111" keyEquivalent="p" id="hHB-FZ-Ys3">
                                <connections>
                                    <action selector="print:" target="-1" id="goW-A5-LYb"/>
                                </connections>
                            </menuItem>
                        </items>
                    </menu>
                </menuItem>
                <menuItem title="Edit" tag="200" id="217">
                    <menu key="submenu" title="Edit" id="205">
                        <items>
                            <menuItem title="Undo" tag="201" keyEquivalent="z" id="207">
                                <connections>
                                    <action selector="undo:" target="-1" id="223"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Redo" tag="202" keyEquivalent="Z" id="215">
                                <modifierMask key="keyEquivalentModifierMask" shift="YES" command="YES"/>
                                <connections>
                                    <action selector="redo:" target="-1" id="231"/>
                                </connections>
                            </menuItem>
                            <menuItem isSeparatorItem="YES" tag="203" id="206">
                                <modifierMask key="keyEquivalentModifierMask" command="YES"/>
                            </menuItem>
                            <menuItem title="Cut" tag="204" keyEquivalent="x" id="199">
                                <connections>
                                    <action selector="cut:" target="-1" id="228"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Copy" tag="205" keyEquivalent="c" id="197">
                                <connections>
                                    <action selector="copy:" target="-1" id="224"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Paste" tag="206" keyEquivalent="v" id="203">
                                <connections>
                                    <action selector="paste:" target="-1" id="226"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Paste and Match Style" tag="207" keyEquivalent="V" id="485">
                                <modifierMask key="keyEquivalentModifierMask" option="YES" command="YES"/>
                                <connections>
                                    <action selector="pasteAsPlainText:" target="-1" id="486"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Delete" tag="208" id="202">
                                <connections>
                                    <action selector="delete:" target="-1" id="235"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Select All" tag="209" keyEquivalent="a" id="198">
                                <connections>
                                    <action selector="selectAll:" target="-1" id="232"/>
                                </connections>
                            </menuItem>
                            <menuItem isSeparatorItem="YES" tag="210" id="214">
                                <modifierMask key="keyEquivalentModifierMask" command="YES"/>
                            </menuItem>
                            <menuItem title="Find" tag="211" id="218">
                                <menu key="submenu" title="Find" id="220">
                                    <items>
                                        <menuItem title="Find…" tag="1" keyEquivalent="f" id="209">
                                            <connections>
                                                <action selector="performFindPanelAction:" target="-1" id="241"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Find and Replace…" tag="12" keyEquivalent="f" id="534">
                                            <modifierMask key="keyEquivalentModifierMask" option="YES" command="YES"/>
                                            <connections>
                                                <action selector="performFindPanelAction:" target="-1" id="535"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Find Next" tag="2" keyEquivalent="g" id="208">
                                            <connections>
                                                <action selector="performFindPanelAction:" target="-1" id="487"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Find Previous" tag="3" keyEquivalent="G" id="213">
                                            <modifierMask key="keyEquivalentModifierMask" shift="YES" command="YES"/>
                                            <connections>
                                                <action selector="performFindPanelAction:" target="-1" id="488"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Use Selection for Find" tag="7" keyEquivalent="e" id="221">
                                            <connections>
                                                <action selector="performFindPanelAction:" target="-1" id="489"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Jump to Selection" keyEquivalent="j" id="210">
                                            <connections>
                                                <action selector="centerSelectionInVisibleArea:" target="-1" id="245"/>
                                            </connections>
                                        </menuItem>
                                    </items>
                                </menu>
                            </menuItem>
                            <menuItem title="Spelling and Grammar" tag="212" id="216">
                                <menu key="submenu" title="Spelling and Grammar" id="200">
                                    <items>
                                        <menuItem title="Show Spelling and Grammar" keyEquivalent=":" id="204">
                                            <connections>
                                                <action selector="showGuessPanel:" target="-1" id="230"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Check Document Now" keyEquivalent=";" id="201">
                                            <connections>
                                                <action selector="checkSpelling:" target="-1" id="225"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem isSeparatorItem="YES" id="453"/>
                                        <menuItem title="Check Spelling While Typing" id="219">
                                            <connections>
                                                <action selector="toggleContinuousSpellChecking:" target="-1" id="222"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Check Grammar With Spelling" id="346">
                                            <connections>
                                                <action selector="toggleGrammarChecking:" target="-1" id="347"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Correct Spelling Automatically" id="454">
                                            <modifierMask key="keyEquivalentModifierMask"/>
                                            <connections>
                                                <action selector="toggleAutomaticSpellingCorrection:" target="-1" id="456"/>
                                            </connections>
                                        </menuItem>
                                    </items>
                                </menu>
                            </menuItem>
                            <menuItem title="Substitutions" tag="213" id="348">
                                <menu key="submenu" title="Substitutions" id="349">
                                    <items>
                                        <menuItem title="Show Substitutions" id="457">
                                            <modifierMask key="keyEquivalentModifierMask"/>
                                            <connections>
                                                <action selector="orderFrontSubstitutionsPanel:" target="-1" id="458"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem isSeparatorItem="YES" id="459"/>
                                        <menuItem title="Smart Copy/Paste" tag="1" keyEquivalent="f" id="350">
                                            <connections>
                                                <action selector="toggleSmartInsertDelete:" target="-1" id="355"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Smart Quotes" tag="2" keyEquivalent="g" id="351">
                                            <connections>
                                                <action selector="toggleAutomaticQuoteSubstitution:" target="-1" id="356"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Smart Dashes" id="460">
                                            <modifierMask key="keyEquivalentModifierMask"/>
                                            <connections>
                                                <action selector="toggleAutomaticDashSubstitution:" target="-1" id="461"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Smart Links" tag="3" keyEquivalent="G" id="354">
                                            <modifierMask key="keyEquivalentModifierMask" shift="YES" command="YES"/>
                                            <connections>
                                                <action selector="toggleAutomaticLinkDetection:" target="-1" id="357"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Text Replacement" id="462">
                                            <modifierMask key="keyEquivalentModifierMask"/>
                                            <connections>
                                                <action selector="toggleAutomaticTextReplacement:" target="-1" id="463"/>
                                            </connections>
                                        </menuItem>
                                    </items>
                                </menu>
                            </menuItem>
                            <menuItem title="Transformations" tag="214" id="450">
                                <modifierMask key="keyEquivalentModifierMask"/>
                                <menu key="submenu" title="Transformations" id="451">
                                    <items>
                                        <menuItem title="Make Upper Case" id="452">
                                            <modifierMask key="keyEquivalentModifierMask"/>
                                            <connections>
                                                <action selector="uppercaseWord:" target="-1" id="464"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Make Lower Case" id="465">
                                            <modifierMask key="keyEquivalentModifierMask"/>
                                            <connections>
                                                <action selector="lowercaseWord:" target="-1" id="468"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Capitalize" id="466">
                                            <modifierMask key="keyEquivalentModifierMask"/>
                                            <connections>
                                                <action selector="capitalizeWord:" target="-1" id="467"/>
                                            </connections>
                                        </menuItem>
                                    </items>
                                </menu>
                            </menuItem>
                            <menuItem title="Speech" tag="215" id="211">
                                <menu key="submenu" title="Speech" id="212">
                                    <items>
                                        <menuItem title="Start Speaking" id="196">
                                            <connections>
                                                <action selector="startSpeaking:" target="-1" id="233"/>
                                            </connections>
                                        </menuItem>
                                        <menuItem title="Stop Speaking" id="195">
                                            <connections>
                                                <action selector="stopSpeaking:" target="-1" id="227"/>
                                            </connections>
                                        </menuItem>
                                    </items>
                                </menu>
                            </menuItem>
                        </items>
                    </menu>
                </menuItem>
                <menuItem title="Window" tag="300" id="19">
                    <menu key="submenu" title="Window" systemMenu="window" id="24">
                        <items>
                            <menuItem title="Minimize" tag="301" keyEquivalent="m" id="23">
                                <connections>
                                    <action selector="performMiniaturize:" target="-1" id="37"/>
                                </connections>
                            </menuItem>
                            <menuItem title="Zoom" tag="302" id="239">
                                <connections>
                                    <action selector="performZoom:" target="-1" id="240"/>
                                </connections>
                            </menuItem>
                            <menuItem isSeparatorItem="YES" tag="303" id="92">
                                <modifierMask key="keyEquivalentModifierMask" command="YES"/>
                            </menuItem>
                            <menuItem title="Bring All to Front" tag="304" id="5">
                                <connections>
                                    <action selector="arrangeInFront:" target="-1" id="39"/>
                                </connections>
                            </menuItem>
                            <menuItem title="${APP_NAME}" tag="305" hidden="YES" id="548">
                                <modifierMask key="keyEquivalentModifierMask"/>
                                <connections>
                                    <action selector="openMainWindow:" target="546" id="549"/>
                                </connections>
                            </menuItem>
                        </items>
                    </menu>
                </menuItem>
            </items>
            <connections>
                <outlet property="delegate" destination="-2" id="545"/>
            </connections>
        </menu>

```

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