To initialize Metrix you have to create app in Metrix [App Dashboard](https://dashboard.metrix.ir/apps) and receive AppID.
Now simply in your project:

```as3
Metrix.instance.appID = "APP_ID";
Metrix.instance.initialize();
```

initialize method will call `Metrix.initialize` method in java using AIR application and your AppID.