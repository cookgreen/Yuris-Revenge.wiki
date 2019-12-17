You must have the `OpenRA.Utility.exe` to run this feature  
  
When you want to generate a localization manually, you need to run the `OpenRA.Utility.exe yr --export-translation-string`, the parameter for this command is `LOCALIZATIONNAME`  
Such like:  
`OpenRA.Utility.exe yr --export-translation-string chinese` for making a `chinese` localization  
  
If you want to make a Turkish version, just run it like this:  
`OpenRA.Utility.exe yr --export-translation-string turkish`  

A localization file will be generated in your `mod|language/LOCALIZATIONNAME.yaml`