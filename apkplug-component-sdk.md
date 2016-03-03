Welcome to the apkplug component sdk wiki!
#介绍
ApkPlugComponentSDK是为方便开发者使用第三方组件开发的SDK，SDK内部集成通用的第三方组件（脉可寻组件，极验验证组件，IM环信组件等），可供开发者直接使用。如果开发者想要使用定制自定义组件，只需要把制作好的自定义组件（apk文件）添加到主项目，并在json文件中注册自定义组件信息，开发者就可以像使用内部集成组件一样使用自定义组件。

Github地址：https://github.com/apkplug/apkplug_component_sdk

已支持组件在Git仓库components目录下。

#开始使用
1.申请授权
在http://www.apkplug.com/申请授权ID，并下载SDK。

2.配置主应用权限
主应用需要几个基础的权限配置，请将以下的几个权限加入到主应用的AndroidManifest.xml中


    <!-- 插件平台需要的权限! -->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"/>
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>


另外将以下activity加入到<application></application>节点中


    <!-- 插件平台需要的配置! -->
    <activity
        android:name="org.apkplug.app.apkplugActivity"
        android:theme="@style/android:Theme.Light"
        android:configChanges="orientation|keyboardHidden"/>


最后将我们从Apkplug管理后台申请到的AppAuth加入到配置文件中


    <meta-data android:name="apkplug-auth"android:value="xxxxxxxx" />
    

3.添加库支持和组件资源
拷贝[BundleCloud2.8.7-Release.jar](http://apkplugdemo.oss-cn-qingdao.aliyuncs.com/ApkplugSDK2.8.7.zip),[componentssdkV12.jar](https://raw.githubusercontent.com/apkplug/apkplug_component_sdk/master/componentsdkV12.jar)到主应  用lib目录，并compile 进项目。注意 :本SDK依赖gson.jar 需要添加gson.jar包

把要使用组件[apk文件](https://github.com/apkplug/apkplug_component_sdk/tree/master/app/src/main/assets)和[components.json](https://github.com/apkplug/apkplug_component_sdk/tree/master/app/src/main/assets)配置文件拷贝到主应用assets目录下。

4.SDK初始化
在Application类中初始化插件管理器


    public class MyApplication  extends ApkplugApplication {
        @Override
        public void onCreate() {
            super.onCreate();
            ComponentManager.getInstance().onInit(getFrame().getSystemBundleContext());
        }
    }


5.使用组件
通过ComponentManager获取所需组件 


    ComponentManager.getInstance().searchComponent("组件名称", 
        new ServerCallback<组件接口类型>(){
            @Override
            public void onSuccess(组件接口类型 service) {
                //成功获取到了组件的服务
            }
            @Override
            public void onFailure(int errorNo, String strMsg)                       
            {
            }
        });


6.添加自定义组件
把制作好的自定义组件添加到主应用assets目录下，并在assets目录下的components.json中注册自定义组件信息。






