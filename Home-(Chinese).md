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
See [安装资源](/cookgreen/yr/wiki/Install-the-content)  

## 运行
在Windows操作系统上运行`launch-game.cmd`或者在Linux操作系统运行`launch-game.sh`  

## 生成本地化模组
Run `Utility.cmd` and type `--import-translation-strings`, paramters are `LOCALIZATIONNAME` and `NEWMODID`  
   
`LOCALIZATIONNAME` is the translation localization name, if this localization don't exist, you need to [generate a localization](/cookgreen/yr/wiki/generate-a-localization) firstly  
`NEWMODID` is the id which mod contains the localizated strings  
  
**中文版本已经获得支持, 运行** `generate-yrsc-mod.cmd`**生成一个中文版的模组**  
  
If you meet any issues when use this feature, please post an issue, all issue related to this feature will be labeled by `Localization`  

## 开发手册
[地图脚本制作指南](/cookgreen/yr/wiki/Map-Script-Making-Tutorial)  
[代码片段](/cookgreen/yr/wiki/Code-Snippets)  
[有用的转换](/cookgreen/yr/wiki/Useful-Convert)  
[系列教程](/cookgreen/yr/wiki/'How-to'-series) 