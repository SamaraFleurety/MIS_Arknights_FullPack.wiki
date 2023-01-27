决定干员的分类。主要用于招募界面上面。  
sortingOrder为顺序，越小越左，但不能小于0。若重复，会弹出红字然后被放到最右，不会影响游玩。  
textureFolder为“命名规范”里面，决定自动补齐立绘时使用的文件夹名。  

示例：  
&emsp;\<AK_DLL.OperatorClassDef>    
&emsp;&emsp;\<defName>AK_OperatorClass_Caster\</defName>    
&emsp;&emsp;\<label>Caster\</label>    
&emsp;&emsp;\<sortingOrder>1\</sortingOrder>    
&emsp;&emsp;\<textureFolder>Caster\</textureFolder>    
&emsp;\</AK_DLL.OperatorClassDef>