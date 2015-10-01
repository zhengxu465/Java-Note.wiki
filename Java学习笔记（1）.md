##Coursera 课程 `Java Programming: Object-Oriented`中的错误处理##

错误显示：ava.lang.UnsupportedClassVersionError: module1/HelloWorld : Unsupported major.minor version 52.0

>The project itself is still using Java SE6 as default so here, how I finally fixed it:
Right click on JRE System Library and select Properties.
In the menu select Alternate JRE and select Java SE 8 [1.8.0_60] and press OK.
It worked for me, the project run straight away. :)