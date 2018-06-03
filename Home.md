## Platform limits and pricing:

### Google Cloud Datastore
Free, 1 GB storage, 50k reads, 20k writes, 20k deletes and 20k small operations a day  
https://cloud.google.com/datastore/pricing

### Dialogflow
Free, 3 queries per second (averaged over a minute)  
https://dialogflow.com/pricing

### Heroku
Free, 1 web, 1 worker  
https://www.heroku.com/pricing

## Database architecture
### Description
```
- kind_of_entity
  property: 'value'
 !indexed_property: value
  property_with_unknown_yet_value: type, description
  - kind of successor entity
    - [kind of multiple successor entities]
```
### Scheme
```
- Users
  key: 'users'
  - [user]
    key: str, "vk123456"
    - credentials:
      vk_token: str
      last_fm_id: str
      last_fm_token: str
```
## Used packages
aiohttp  
  yarl  
  cchardet  
  aiodns  
aiogcd  
asyncinit  
dialogflow  