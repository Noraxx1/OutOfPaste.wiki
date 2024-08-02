> [!WARNING]
> This page is under construction!

| Name | Category | Type | Description |
| ----------- | ----------- | ----------- | ----------- |
| port | Required | int | The port where Out Of Paste should listen. It is recommended to use port `80` as it is the default port for DNS. |
| SavingMethod / SaveDirectory / DatabaseString / DatabaseName | Mixed | Mixed | Check [here](#savingmethod) for details on configuring how Out Of Paste stores pastes. |
| MaximumRequests | Required | int | The maximum number of requests you can send in a given time span. |
| Every | Required | int | The time span in which you can send up to `MaximumRequests`. |
| fileCreationCacheMax | Required | int | TODO |
| fileCreationCacheMaxAge | Required | int | TODO |
| HosterName | Optional | string | The name of the person or entity hosting this instance of Out Of Paste, used for crediting purposes. |
| windowMs | Optional | int | TODO |
| Style | Required | string | TODO |
| MinChar | Required | int | The minimum number of characters required to save a paste. |

### SavingMethod
The method by which Out Of Paste stores pastes can be configured as shown below.

#### File 
```json
{
    "SavingMethod": "file",
    "SaveDirectory": "data"
}
```
**WHERE**

- `SaveDirectory` is the directory where the paste files should be stored. This directory needs to be at the same level as Out Of Paste.

#### Mongo
```json
{
    "SavingMethod": "mongo",
    "DatabaseString": "mongodb://localhost:2701",
    "DatabaseName": "your-database-name"
}
```
**WHERE**

- `DatabaseString` is the URL of the Mongo database host.
- `DatabaseName` is the name of the database used by Out Of Paste.