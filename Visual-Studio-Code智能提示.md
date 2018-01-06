## Visual Studio Code的下载地址：
[https://code.visualstudio.com](https://code.visualstudio.com)

## 安装xml提示扩展
* Code -> 首选项  -> 用户代码片段，选择xml
* 在打开的xml.json中将下面文件中的内容粘贴到里边保存
[https://raw.githubusercontent.com/zhenglibao/FlexLib/master/Doc/res/vscode-xml.json](https://raw.githubusercontent.com/zhenglibao/FlexLib/master/Doc/res/vscode-xml.json)

* Code -> 首选项 -> 设置 , 在打开的用户设置中添加如下内容
```json
"editor.quickSuggestions": {
    "other": true,
    "comments": true,
    "strings": true
}
```

然后你就可以方便的使用vscode来编辑布局文件了 😀

编辑时智能提示效果如下：
![智能提示效果](https://raw.githubusercontent.com/zhenglibao/FlexLib/master/Doc/res/intellisense.gif)
