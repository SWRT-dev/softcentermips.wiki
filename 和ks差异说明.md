* 1.action_mode可以是" Refresh "或"toolscript"，不使用ks的SystemCmd的方式
* 2."action_script"为要执行的脚本，且必须放置在/jffs/softcenter/scripts，暂不支持绝对路径
* 3.安装目录为/jffs/softcenter，不使用ks的/koolshare
* 4.暂不支持html文件
* 5.不得使用done_validating触发刷新操作，否则无限刷新
* 6.bin res scripts webs为软连接，其他目录放在jffs，所以大文件一律放进前面4个目录
* 7.bin res scripts webs目录下文件无法软连接到这四个目录

