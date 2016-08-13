###control使用方式
control是MVC三层架构的C层，即逻辑层，这里用于控制整个应用的逻辑场景代码；
control在每个app的control文件夹中，control继承于基类的control类，可以公用基类的方法，
例如`class loginControl extends  Control{}` 当然你也可以不继承control基类,也可以继承另外一个control,比如BControl  ,Bcontrol 继承Control ,Bcontrol可以书写自己的通用逻辑代码；
#####control文件名和类名的关系应保持如下约定
每个control文件名称为类名去掉Control,即类名为loginContrl 文件名为login.php,这样就能通过网址的act参数找到control文件并加载相应的control类；

control使用方式为；
每个control文件是一个模型文件，用于书写逻辑代码;
在网址访问control的方法是使用act参数，即index.php?act=模型文件名  使用模型内的方法为op参数
默认的模型和方法都是index,即网址参数如果没有act和op参数的话就是调用indexControl 的index方法；当仅指定act而没有指定op的话就直接使用index的方法

示例：网址访问 `servername/index.php?act=login&op=register` 调用app/control/login.php文件中的register方法;


用control(control名称)方法可以调用其它的control模型,示例:
在login.php文件 register方法中写出`control('forgetpass')` 就会加载`forgetpass.php` 文件；
如果想要调用`forgetpass.php`  中fogetpassControl 的方法，可以使用 `control('forgetpass')->func_name(参数)` 的方式； 使用control() 加载文件会保证每个文件只加载一次，并生成一个对象到静态缓存数组中，再次调用时只返回静态数组中的对象；

###基类Control 方法说明
* function  send_data($data=array()){} 

  函数功能是发送json数据，参数为数组，会将数组自动转化为json编码并发送json数据和结束本次访问流程；
  示例：在子类control中的op方法中书写`$this->send_data(array('flag'=>true,'data'=>'hello word'))`;前台调用接口即能收到所获取的json数组，如果是json字符串需要`JSON.parse(str);`进行转化一下，就是json对象了；
  
*     protected function  display_layout($main, $layout = 'layout',$layout_setting=array()){}
  函数功能是将子模板文件加载到母模板文件中，模板将在模板介绍中详细说明，现在简要介绍一下，就是每个app都可以设置一个或者多个模板，类似ppt中的母版，每个独立的页面实际是子模板嵌套在母模板中完成的；
  举个栗子：
    比如母模板类似这样的：
    
    ```
    
     <!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="../resource/bootstrap3/css/bootstrap.min.css">

    <title>前台系统</title>
	</head>
<body>
<nav>...</nav>
<div class="container">
    <div>

        <div class="placeholder" id="page_content">
            主要内容设置
        </div>
    </div>
</div>
<footer class="footer">
...
</footer>
<!-- jQuery文件。务必在bootstrap.min.js 之前引入 -->
<script src="//cdn.bootcss.com/jquery/1.11.3/jquery.min.js"></script>
<!-- 最新的 Bootstrap 核心 JavaScript 文件 -->
<script src="../core/resource/bootstrap3/js/bootstrap.min.js"></script>
</body>
</html>
```

子模板类似这样的：

```
<script src="字模板js引入"></script>
<link rel="stylesheet" type="text/css" href="子模板css引入">
<h2 class="sub-header">字模板标题</h2>
  <div>
  字模板内容
</div>
<script>
子模板单独的js代码，只建议在调试的时候这样写，实际发布时可以写入前端sea.js模块中
</script>
```

当运行此函数合并和，内容就变成
    
```
 <!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="../resource/bootstrap3/css/bootstrap.min.css">
    <link rel="stylesheet" type="text/css" href="子模板css引入">
    <title>前台系统</title>
	</head>
<body>
<nav>...</nav>
<div class="container">
    <div>
<h2 class="sub-header">字模板标题</h2>
  <div>
  字模板内容
</div>
    </div>
</div>
<footer class="footer">
...
</footer>
<!-- jQuery文件。务必在bootstrap.min.js 之前引入 -->
<script src="//cdn.bootcss.com/jquery/1.11.3/jquery.min.js"></script>
<!-- 最新的 Bootstrap 核心 JavaScript 文件 -->
<script src="../core/resource/bootstrap3/js/bootstrap.min.js"></script>
<script src="字模板js引入"></script>
<script>
子模板单独的js代码，只建议在调试的时候这样写，实际发布时可以写入前端sea.js模块中
</script>
</body>
</html>

```

子模板的js文件会自动底层加载，而css文件则放在顶层；
通过 $T->include_file('form_template',array())会自动找到子模板from_template，并赋值参数；


*  show_message($title,$jump_url='index.php',$detail='',$count_down=5,$exit=true)
  跳转到信息提示页，这里用到了bootstrap3.1 的样式，第一个参数是提示标题，第二个参数是跳转url，第三个参数是提示详情，第四个参数是倒计时时间，比如赋值为4则4秒后跳转，默认值为5
  
* control($load_control){}
  control 核心加载类的方法，用于一个control调用另外一个control中的方法；
  
* create_control($control){} 
通过模板自动创建一个新的control

* include_control($load_control){}
 加载control文件但是并不调用__construct方法，相当于include的简写



  










