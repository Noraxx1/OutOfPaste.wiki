> [!WARNING]
> This page is under construction!

| Name | Category | Type | Description|
| ----------- | ----------- | ----------- | ----------- |
| port | Required | int | this is the port of where Out Of Paste should listen on,i recommend using port `80` as it is the default port listened by dns.
| SavingMethod / SaveDirectory / DatabaseString / DatabaseName | Mixed | Mixed | check [here](#savingmethod) if you want to edit the way Out Of Paste stores pastes.
| MaximumRequests | Required | int | the maximum amount of request you can send every `Every`
| Every | Required | int |  the time span which you can do `MaximumRequests`
| fileCreationCacheMax | Required | int | TODO
| fileCreationCacheMaxAge | Required | int | TODO
| HosterName | Optional | string | the name of who is hosting this instance of Out Of Paste,used to credit yourself.
| windowMs | Optional | int | TODO
| Style | Required | string | TODO
| MinChar | Required | int | The minimum required size(in characters) to save a paste.
 

### SavingMethod
SavingMethod is the method which out of paste stores pastes you can configure it as shown below here.
#### File 
```
{
    "SavingMethod":"file",
    "SaveDirectory":"data"
}
```
 **WHERE**

- `SaveDirectory` is The directory where the pastes files should be stored,needs to be at same level as out of paste.

#### Mongo
```
{
    "SavingMethod":"mongo",
    "DatabaseString":"mongodb://localhost:2701",
    "DatabaseName":"your-database-name",
}
```
 **WHERE**

- `DatabaseString` is The url of were your Mongo database is hosted at
- `DatabaseName` is The name of the database used by out of paste.