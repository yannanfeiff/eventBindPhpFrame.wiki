基本结构
当程序完全创建后大致是这样目录结构
System-  
    |---core  
        |---lib  基础类库和基本函数     
        |---plugins  基础组件库  
    |---data  数据目录，存放公用代码，例如model    和session文件等  
    |---uploads 存放上传文件  
    |---app1  
    |---app2  
    ...
App内的程序结构为：  
    App
     |---config  
     |---control  
     |---resource  
     |---views  

注意：App内的代码和图片文件理论上只有内部代码调用，如果两个app同时调用相同的代码应该提取出来，放到data目录中或者core目录中;如果代码可共用性强并且业务逻辑性不强可以提取成组件的形式，这样自建组件库越多，以后开发项目就月方便快捷；

core是多个app共享的核心代码，提供核心驱动和组件增强功能； app只需要关注应用自身内的逻辑就可以，不必关注组件和核心的实现，这有点类似于jquery write less do more的思想；
##特色功能
###control.php 公用control 类
你可以在app 内的index.php添加：
create_control('control名称'); 
 就会在control目录内创建一个集成自control的control文件
 
include_control(' control名称'); 
会引入control文件，但是不调用初始化方法(构造函数)而control(' control名称'); 会调用该control的初始化方法并返回一个实例；

control()，plugin() 和Model函数一个共同特点就是仅初始化一次实体类，然后存储到函数内部的静态数组中，如果下次再次调用此函数直接返回已经存储的实例化的对象

###model3.php
数据库操作类，本着方便，简约的原则；使用函数将数组参数转化为sql语句；
支持对数据库的增删改查操作；


###Blitzphp模板引擎
受到Blitiz插件的启发，觉得这个类似于moustouch的模板引擎很好用，但是需要引入一个dll 扩展库，这就对使用服务器空间的用户不是很好用，所以我就使用php重写了一个引擎，
经测试，速度和效果很好，并在项目开发中不断改进和完善；现在简要介绍一下语法效果：

{{IF 条件}} 条件成立操作   {{ELSE}} 条件不成立的操作    {{END if}}
{{BEGIN list}}  {{循环变量}}   {{END list}}
###自动化
能让电脑做的事情就不要人工去做，对待代码这件事上我也是深有体会的；所以将很多初始化的东西都套用模板来做了；
比如resource插件就是一个模板初始化的东西；可以通过
plugin('resource')->init();
来初始化一个app的control  view 等，并生成一个demo模板效果








