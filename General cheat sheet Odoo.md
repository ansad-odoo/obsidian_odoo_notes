
# Self.env:
Almost every record, has a reference to `env` which is bridge between your python and db.
The record would have reference to its env

## Usages:
### Search: 
```
self.env[model_name].search([])
```

### User:
Who triggered the action
```
self.env.user, self.env.uid
```


# Checking One2many fields:
For example I have: 
```
offer_ids = fields.One2many 
```
and in offers I have: 
```
status = fields.Selection
```
and I want a list of all statuses of all offers, I would do: 

```
self.offer_ids.mapped("status")
```
