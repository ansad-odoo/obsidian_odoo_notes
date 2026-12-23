# Sources:
- https://docs.python.org/3/library/unittest.html
- https://www.odoo.com/documentation/20.0/developer/tutorials/unit_tests.html
- https://www.odoo.com/documentation/20.0/developer/reference/backend/testing.html#reference-testing
# Main test codes:

## Setup main class for data of the whole test class:
```
from odoo.tests import TransactionCase
class MOduleTestCase(TransactionCase):
	@classmethod
	def setUpClass(cls):
		# CREATE RECORDS in cls
		pass

```

## Create test data:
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

### Multiple records assertion: 
If you want to check if multiple records having good values, you can use `assertRecordValues`: 
```
self.assertRecordValues(
	self.properties,
	[
	   {"name": "property_a", "total_area": 20},
	   {"name": "property_b", "total_area": 50},
	]
)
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

## Form:

If we change a property in an Odoo module in python will not necessarily trigger the `@api.onchange`, so for the test purposes we use `Form` from `odoo.tests.common`

Regular fields can be assigned directly: 
```
	f = Form(self.env['sales.order'])
	f.partner_id = a_partner
	so = f.save()
```


For `Many2one` fields, you have to assign a recordset 

For `Many2many` the field itself is a `M2MProxy` and can be altered by adding or removing records

For `One2many` are `O2MProxy`





