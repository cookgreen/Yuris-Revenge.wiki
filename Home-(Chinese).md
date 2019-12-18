# 欢迎来到OpenRA尤里的复仇模组维基！

## 环境要求
**Windows操作系统**  
Visual Studio 2019   

**Linux操作系统**  
Mono for Linux

## 编译
#### 自动编译  
运行`make.cmd`并且在控制台窗口键入`all`并回车

#### 手动编译
[手动编译指南](/cookgreen/yr/wiki/maually-build-guide-(chinese))  

## 安装资源
查看[安装资源](/cookgreen/yr/wiki/Install-the-content-(chinese))页面  

## 运行
在Windows操作系统上运行`launch-game.cmd`或者在Linux操作系统运行`launch-game.sh`  

## 生成本地化模组
运行`Utility.cmd`并且键入`--import-translation-strings`, 参数是`本地化名称`和`新模组ID`  
   
`本地化名称`是翻译的文本文件名称, 如果欲导入的翻译文本不存在, 你需要[生成一个本地化文件](/cookgreen/yr/wiki/generate-a-localization-(chinese))  
`新模组ID`是要包含本地化字符串的模组的ID名称  
  
**中文版本已经获得支持, 运行** `generate-yrsc-mod.cmd`**生成一个中文版的模组**  
  
如果当你使用这个功能的时候出现问题, 请提交一个issue, 所有跟这个功能有关的issue将会加装`Localization`标签    

## 开发手册
[地图脚本制作指南](/cookgreen/yr/wiki/Map-Script-Making-Tutorial-(chinese))  
[代码片段](/cookgreen/yr/wiki/Code-Snippets-(chinese))  
[有用的转换](/cookgreen/yr/wiki/Useful-Convert-(chinese))  
[系列教程](/cookgreen/yr/wiki/'How-to'-series-(chinese)) 