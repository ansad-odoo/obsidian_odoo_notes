https://www.odoo.com/documentation/20.0/contributing/development/coding_guidelines.html


# One2many and Many2many:
- `_ids` as suffix

# Many2one: 
- `_id` 

# Methods:
- Compute Field : the compute method pattern is __compute_<field_name>_
- Search method : the search method pattern is __search_<field_name>_
- Default method : the default method pattern is __default_<field_name>_
- Selection method: the selection method pattern is __selection_<field_name>_
- Onchange method : the onchange method pattern is __onchange_<field_name>_
- Constraint method : the constraint method pattern is __check_<constraint_name>_
- Action method: an object action method is prefix with _action__. Since it uses only one record, add `self.ensure_one()` at the beginning of the method.

# Model Order:

1. Private attributes
2. Default methods and `default_get`
3. Field declarations
4. SQL contrsatints and indexes
5. Compute, inverse and search 
6. Selection method
7. Constrains method (@api.constrains) and onchange (@api.onchange)
8. CRUD methods (ORM overrides)
9. Aciton methods
10. Other business methods
11. 