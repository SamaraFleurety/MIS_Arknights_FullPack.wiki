本篇主要讲解OperatorDef的词条意义，及其自动补齐。

***

留空的词条，如果有符合命名标准的def，会自动补齐。
所有手动填写都是优先与自动填写的。  
若给夕手动绑定了年的语音包，无论如何夕都会使用年的语音包。  
若为list，手动填写与自动填写内容则会并存。  
若既手动填写了某词条，词条内的defName又符合自动填写，则自动补齐不会对此defName生效（即不会重复绑定）。

***

以夕举例  
<AK_DLL.OperatorDef>  
1. \<defName>AK_Recruit_Dusk\</defName>   干员的defName。最后一个_后面的字符会变成干员的“身份证”(ID)，以后所有涉及干员名字时，都使用此字符串。  
2. \<name>Dusk\</name>  名
3. \<surname>Rhodes</surname>  姓    
4. \<nickname>Dusk\</nickname> 昵称  
5. \<description>Summon your courage to talk to her before she loses interest!
Coming on a whim, the great painter, Dusk, puts only the finishing touches on all jobs.\</description>   描述  
6. \<weapon>AK_Weapon_Dusk\</weapon> 武器，自动补齐见命名规范。  
7. \<hair>AK_Hair_Dusk\</hair>  发型，会自动补齐 {前缀}\_Hair_{ID}   
8. \<apparels> 衣服，是一个List。见命名规范   
* \<li>AK_Apparel_Dusk\</li>  
  \</apparels>  
9. \<stand>UI/Image/Caster/DuskStand\</stand>  立绘路径，见命名规范  
10. \<headPortrait>UI/Image/Caster/DuskPortrait\</headPortrait>  头像路径，同上  
11. \<bodyTypeDef>Female\</bodyTypeDef>  体型。没有自动补齐。如果继承AK_RecruitBase，留空就会是Thin  
12. \<skills>  各项技能点数。不填是0。
*  \<li>  
* \<skill>Animals\</skill>  
* \<level>0\</level>  
* \<fireLevel>0\</fireLevel>   
 \</skills>   

13. \<traits>     特性 完全不会自动补齐  
* \<li> \<def>AK_Trait_Dusk\</def> \</li> 个人特性  
* \<li>
* \<def>Beauty\</def>  有程度的特性  
* \<degree>2\</degree> 
* \</li>
* \<li>
* \<def>Undergrounder\</def>  没有程度的个人特性  
* \</li>  
\</traits>
14. \<age>20\</age> 实际年龄  
暂时没有生物年龄填写。若有需求会加。
15. \<childHood>AK_BackStory_Dusk_Child\</childHood> 童年故事 补齐格式 {前缀}_BackStory_{ID}_Child  
16. \<adultHood>AK_BackStory_Dusk_Adult\</adultHood> 成年故事 补齐格式 {前缀}_BackStory_{ID}_Adult  (20及以上视为成年)  
17. \<abilities>  干员技能。类似灵能和边魔那种可以放的。详询作者。
* \<li>AK_Test_Trap\</li>
* \<li>AK_Test_TrapT\</li>
* \<li>AK_Test_ignit\</li>
 \</abilities>  
18. \<skinColor>  皮肤颜色 可以继承自AK_RecruitBase。模板与继承是某种肉色
* \<r>0.9804</r>
* \<g>0.902</g>
* \<b>0.8235</b>
* \<a>1.0</a>
\</skinColor>  
19. \<hairColor> 发色。可以继承。模板同继承，纯白色。  
* \<r>1</r>
* \<g>1</g>
* \<b>1</b>
* \<a>1</a>
\</hairColor>  
\</AK_DLL.OperatorDef>		