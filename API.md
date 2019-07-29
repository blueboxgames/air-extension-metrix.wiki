# Metrix Class
## Public Properties
| Property | Type | Description |
| -------- | ------ | ----------- |
| instance (Read) | Metrix | Access Metrix native extension through this singleton. first call creates the native extension context. |
| appID | String | Metrix app id. |
| eventUploadThreshold | int | Set event upload threshold. [See](https://metrix.ir/docs/sdk/android/#%DB%B3-%D8%AA%D8%B9%DB%8C%DB%8C%D9%86-%D8%B3%D9%82%D9%81-%D8%AA%D8%B9%D8%AF%D8%A7%D8%AF-%D8%B1%D9%88%DB%8C%D8%AF%D8%A7%D8%AF%D9%87%D8%A7-%D8%A8%D8%B1%D8%A7%DB%8C-%D8%A7%D8%B1%D8%B3%D8%A7%D9%84-%D8%A8%D9%87-%D8%B3%D9%85%D8%AA-%D8%B3%D8%B1%D9%88%D8%B1) |
| eventUploadMaxBatchSize | int | Set upload max batch size. [See](https://metrix.ir/docs/sdk/android/#%DB%B4-%D8%AA%D8%B9%DB%8C%DB%8C%D9%86-%D8%AD%D8%AF%D8%A7%DA%A9%D8%AB%D8%B1-%D8%AA%D8%B9%D8%AF%D8%A7%D8%AF-%D8%B1%D9%88%DB%8C%D8%AF%D8%A7%D8%AF-%D8%A7%D8%B1%D8%B3%D8%A7%D9%84%DB%8C-%D8%AF%D8%B1-%D9%87%D8%B1-%D8%AF%D8%B1%D8%AE%D9%88%D8%A7%D8%B3%D8%AA) |
| eventMaxCount | int | Set max event count. [See](https://metrix.ir/docs/sdk/android/#%DB%B5-%D8%AA%D8%B9%DB%8C%DB%8C%D9%86-%D8%AA%D8%B9%D8%AF%D8%A7%D8%AF-%D8%AD%D8%AF%D8%A7%DA%A9%D8%AB%D8%B1-%D8%B0%D8%AE%DB%8C%D8%B1%D9%87-%D8%B1%D9%88%DB%8C%D8%AF%D8%A7%D8%AF-%D8%AF%D8%B1-%D9%85%D8%AE%D8%B2%D9%86-%DA%A9%D8%AA%D8%A7%D8%A8%D8%AE%D8%A7%D9%86%D9%87) |
| eventUploadPeriodMillis | int | Upload duration in millisecond. [See](https://metrix.ir/docs/sdk/android/#%DB%B6-%D8%AA%D8%B9%DB%8C%DB%8C%D9%86-%D8%A8%D8%A7%D8%B2%D9%87-%D8%B2%D9%85%D8%A7%D9%86%DB%8C-%D8%A7%D8%B1%D8%B3%D8%A7%D9%84-%D8%B1%D9%88%DB%8C%D8%AF%D8%A7%D8%AF%D9%87%D8%A7-%D8%A8%D9%87-%D8%B3%D9%85%D8%AA-%D8%B3%D8%B1%D9%88%D8%B1) |
| sessionTimeoutMillis | Number | Timout duration in millisecound. [See](https://metrix.ir/docs/sdk/android/#%DB%B7-%D8%AA%D8%B9%DB%8C%DB%8C%D9%86-%D8%A8%D8%A7%D8%B2%D9%87-%D8%B2%D9%85%D8%A7%D9%86%DB%8C-%D8%AF%D9%84%D8%AE%D9%88%D8%A7%D9%87-%D8%A8%D8%B1%D8%A7%DB%8C-%D9%86%D8%B4%D8%B3%D8%AA%D9%87%D8%A7) |
| enableLogging | Boolean | Enable or disable android side debug logging. |
| logLevel | int | Use provided actionscipt side library for android log level. [Log](?) |
| flushEventsOnClose | Boolean | Should send events for session? [See](https://metrix.ir/docs/sdk/android/#%DB%B1%DB%B0-%D9%81%D8%B9%D8%A7%D9%84-%DB%8C%D8%A7-%D8%BA%DB%8C%D8%B1%D9%81%D8%B9%D8%A7%D9%84-%DA%A9%D8%B1%D8%AF%D9%86-%D8%A7%D8%B1%D8%B3%D8%A7%D9%84-%D9%87%D9%85%D9%87%DB%8C-%D8%B1%D9%88%DB%8C%D8%AF%D8%A7%D8%AF%D9%87%D8%A7) |
| sessionNum (Read) | int | Returns current session number of application. |
| screenFlowsAutoFill | Boolean | calls `setScreenFlowsAutoFill` when setting value, calls `isScreenFlowsAutoFill` when getting value |
| defaultTracker | String | [See](https://metrix.ir/docs/sdk/android/#%DB%B1%DB%B9-%D9%85%D8%B4%D8%AE%D8%B5-%DA%A9%D8%B1%D8%AF%D9%86-pre-installed-tracker) |
| isSupported (Read) | Boolean | Returns true if using platform is supported, returns false if not. |


## Public Methods
| Method  | Arguments | Return | Description |
| ------  | ----------| ------ | ----------- |
| dispose |           | void   | Disposes the native extension context. |
| initialize |        | void | Initializes Metrix. |
| enableLocationListening | | void | enables location listening to find user, requires permission. |
| disableLocationListening | | void | disables location listening. |
| newEvent | eventName:String | MetrixEvent | creates a new Event. |
| sendEvent | event:MetrixEvent | void | sends event MetrixEvent created, not recommended. use MetrixEvent.send() instead. |
| newRevenue | name:String, amount:Number, currency:int=0, optional:String=null | void | Creates a new revenue event. for currency use MetrixCurrency static types. |
| addUserAttributes | attributes:Object | void | add default user attributes. give arguments using MetrixUser.attributes. |
| setUserMetrics | metrics:Object | void | add default user metrics. give arguments using MetrixUser.metrics. |
| setAppSecret | secretID:Number, info1:Number, info2:Number, info3:Number, info4:Number | void | ? |