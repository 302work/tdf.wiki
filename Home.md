# 使用Eclipse开发

## clone代码到本地

    git clone http://gitlab.trs.com:36370/dev/season.git

## 生成eclipse配置文件
    
    #进入season根目录
    cd season
    #执行mvn命令
    mvn eclipse:clean eclipse:eclipse
    
## 导入Eclipse
    
1.直接把season导入eclipse

2.配置classpath

选中`season-core`项目,右键`Build Path`-->`Configure Build Path...`,将`Libraries`清空，只保留jdk **（JDK需要1.7）**
其他有依赖的模块也得这样操作

3.添加maven支持

先去掉maven，再添加

1)选中某个模块，右键 `Maven`-->`Disable Maven Nature`

2)选中模块，右键，`Configure`-->`Convert to Maven Project`

所有模块都得操作一遍

    
