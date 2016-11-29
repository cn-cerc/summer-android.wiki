Welcome to the summer-android wiki!

作业流程：
* 于app中固定主网址，如：http://www.xxx.cn 或 https://wwww.xxx.cn ，并更换app图标与app名称。
* app在启动时，先取得 get http://wwww.xxx.cn/MobileConfig?device=android|iphone&deviceId=(macAddr) ，其返回一个json格式，主要内容有：
```
// 根站点
private String rootSite = "http://127.0.0.1/";
// 配置版本
private String webVersion = "1.0.0";
// 前台版本
private String appVersion = "1.0.0";
// 前台升级时下载地址
private String appUpgrade = "http://127.0.0.1/download/android.apk";

// 启动页（每次启动时显示）
private String startImage;
// 欢迎页(第一次显示，至少1个)
private List<String> welcomeImages = new ArrayList<>();
// 广告页（在第一次时不显示，在启动页之后显示），可为空，可多个
private List<String> adImages = new ArrayList<>();

// 首页地址，以及返回时是否可以按退出
private Map<String, Boolean> homePages = new HashMap<>();
// 推送服务商代码
private String msgService = "www.jiguang.cn";
// 推送服务商配置，如AppKey
private String msgConfig = "";

// 最后更新时间，格式范例：2016-01-01 01:01:01
private String lastModified;
// Debug标志, true: 显示自定义首页框，否则不允许更改默认首页
private boolean debug;
```
* 然后根据此配置内容，进行作业

### 灵活应用举例：
rootSite：此值可根据device与deviceId值，返回不同的值，以便于做局部升级与测试
webVersion：具体每一个运行中的apk，只接受指定的版本的主、次版本相同的