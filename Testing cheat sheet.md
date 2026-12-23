
# Main test codes:

## Setup main class for data of the whole test class:
```
from odoo.tests import TransactionCase
class EstateTestCase(TransactionCase):



```

## Create record:
### Normal record

```
cls.buyer = cls.env['res.partner'].create({"name" : "Test buyer"})
```
You can use create for a list of dictionaries or a dictionary
### Relative record:
if I have property_a which I fetched from: 
```
property_a = next((x for x in self.properties if x["name"] == "property_a"), None)
```
and property has one2many: 
```
offer_ids = fields.One2many(
	string="Offers",
	comodel_name="estate.property.offer",
	inverse_name="property_id",
)
```
if I want to create the test offers: 
**DO NOT DO**
```
property_a.offer_ids.create({})
```
**DO:**
```
self.env['estate.property.offer'].create(
{
	"property_id": property_a.id,
	...
	...	
})
```



## Check assertion:

### Normal assertion:
If you want the test to stop with error if something is not as you expected:
```
self.assertEqual("foo".upper(), "FOO")
```
Instead of: 
```
if "foo".upper() != "FOO":
	raise ValueError("Property A should have sold status!")
```

### Expected error:
The test will pas if it raises a `userError` or subclass of `UserError` and it will fail if the insert succeeds without raising anything
If you expect an Error and you want the test to pass if this error happend: 
```
with self.assertRaises(UserError):
	self.env["estate.property.offer"].create(
		{
			"property_id": ..
			"partner_id": ..
			..
			..
		}
	)

```
Here we are expecting UserError if `property_id=1` is creating an offer







