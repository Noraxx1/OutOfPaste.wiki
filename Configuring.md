| Name | Category | Type | Description|
| ----------- | ----------- | ----------- | ----------- |
| port | Required | int | this is the port of where Out Of Paste should listen on,i recommend using port `80` as it is the default port listened by dns.
| metod | Required | string | check [here](#savingmethod)
| MaximumRequests | Required | int | the maximum amount of request you can send every `Every`
| Every | Required | int |  the time span which you can do `MaximumRequests`
| fileCreationCacheMax | Required | int | TODO
| fileCreationCacheMaxAge | Required | int | TODO
| Style | Required | string | TODO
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
##### where
`SaveDirectory` is The directory where the pastes files should be stored,needs to be at same level as out of paste.

#### Mongo
```
{
    "SavingMethod":"mongo",
    "DatabaseString":"mongodb://localhost:2701"
}
```
##### where
`DatabaseString` is The url of were your Mongo database is hosted at