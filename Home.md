# 搭建开发环境
## 1. 安装javaSE 
*  下载地址：https://www.java.com/zh_CN/
## 2. 安装Eclipse 
*  因为使用Eclipse主要是用于C/C++的编写，所以这里可以直接选择“Eclipse IDE for C/C++ Developers”版本。
*  注意：当eclipse版本高于4.5时，将无法安装zylin embedded cdt插件，部分版本4.5可以安装，而版本4.5以下可正常安装。
*  原因是zylin embedded cdt这个插件最新版本4.18.1更新时间是2012年，而Eclipse 在4.5之后更新了太多版本，可能导致了不支持。
*  这里选择版本4.4的 [CDT 8.6.0 for Eclipse Luna](https://www.eclipse.org/downloads/packages/release/luna/sr2/eclipse-ide-cc-developers)进行安装。
## 2. 安装Zylin Embedded CDT
*  打开Eclipse，选择菜单“Help-->Install New Software...”，点击“Work with:”后面的“Add”按键，添加插件名称与地址：
  ```  
  Name: Zylin  
  Location：http://opensource.zylin.com/zylincdt/  
  ```  
  随后选择弹出的 Zylin Embedded CDT 并安装。