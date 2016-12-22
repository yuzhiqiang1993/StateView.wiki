****在平时项目开发中，通常都会有网络请求加载数据的场景，一般都是请求的时候显示"请求中"，请求成功则显示内容，加载失败则根据情况提示"加载失败"或"无数据"或"无网络"等页面。为了方便管理这些页面，就写了一个工具类。 ****

# 1.使用方法：#
先在 build.gradle(Project:XXXX) 的 repositories 添加:

###
allprojects {
        repositories {
            ...
            maven { url "https://jitpack.io" }
        }
    }
### 
