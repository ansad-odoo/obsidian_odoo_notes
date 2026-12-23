https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html

# Business objects:
Python class
Fields are mapped to database columns



## Models:
```
from odoo import models, fields
class Amodel(models.Model):
	_name = 'a.model.name'
	field1 = fields.Char()
	
```

### Inherit from:
- [`Model`](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#odoo.models.Model "odoo.models.Model") for regular database-persisted models
- [`TransientModel`](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#odoo.models.TransientModel "odoo.models.TransientModel") for temporary data, stored in the database but automatically vacuumed every so often
- [`AbstractModel`](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#odoo.models.AbstractModel "odoo.models.AbstractModel") for abstract super classes meant to be shared by multiple inheriting models
### Base model:
-  \_table: str sql table name
- \_name: the model name 
- 
## Fields:
- **string**: the label of field seen by users
- readonly: bool. default False
- required: bool default false
- help: str. tooltip of field seen by users
- index: str. 
	- `btree` or True and it is good for many2one
	- `btree_not_null` when most values are null
	- `trigram` GIN with trigrams (good for full-text search)
	- None or False: no index (default)
- copy:  Whether the field should be copied when record is duplicated. Defaults:
	- True when normal field
	- False for one2many and computed fields
	- (record) -> value callable used by copy_data()
	- 
- store: Bool. whether should be stored in database
- search: str. method implements search on the field
	- takes (operator, value)
	- return NotImplemented if it does not support the operator 
	- Must return [Search domains](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#reference-orm-domains) that replaces `(field, operator, value)` in its domain.
### Fields default values:
Any field can take `default=X` where X is either python literal value (bool, integer, float, string) or a function taking a model and returning a value. Example:
```
name = fields.Char(default="Unknown")
last_seen = fields.Datetime("Last seen", default=fields.Datetime.now)
```
#### Date default values: 
For example if I want to use default date after 3 months from today, I can add to today 3 months using relativedelta:
```
default = fields.Date.today() + relativedelta(months=+3)
```


### Basic fields:
- odoo.fields.Boolean
- odoo.fields.Char
- odoo.fields.Float
- odoo.fields.Integer
- odoo.fields.Selection
- odoo.fields.Date

### Check the database table:
```
psql -d tutorials
select count(*) from estate;


```

### Many2one
odoo.fields.Many2one, parameters:
- comodel_name: name of the target model #required
- domain
- context: dict, optional to use on the client side when handling the field
- ondelete: ['set null', 'restrict', 'cascade']
### One2many
odoo.fields.One2many: value of this field is the recordset of all the records in `comodel_name` such that the field `inverse_name` is equal to current record
- comodel_name: name of the target model
- inverse_name: name of the inverse `Many2one` field in `comodel_name`
- domain
- context
### Compute fields, inverse, onchange

Compute field example:

```
best_price = fields.Float(
	"Best offer",
	compute="_compute_best_price",
)
@api.depends("offers_ids.price")
def _compute_best_price(self):
	for record in self:
		prices = record.offers_ids.mapped("price")
		record.best_price = max(prices, default=0.0)

```
Inverse example:

```
validity = fields.Integer(
	string="Validity",
	compute="_compute_validity",
	inverse="_inverse_validity",
)

def _inverse_validity(self):
	for record in self:
		if record.created_date:
			record.date_deadline = record.created_date + relativedelta(days=+record.validity)
		else:
			record.date_deadline = fields.Date.today() + relativedelta(days=+record.validity)
```

Onchange example:

```
@api.onchange("garden")
def _onchange_garden(self):
	if self.garden:
		self.garden_area = 10
		self.garden_orientation = "north"
		return {
			"warning": {
				"title": ("Warning"),
				"message": ("The garden area was set to 10 and orientation to north"),
				},
		}
	self.garden_area = None
	self.garden_orientation = None
	return None

```
### Relation between models 
#### Many2one:
Many books belong to one author 
In the books table, I have author_id foreign key 

| id  | name      |
| --- | --------- |
| 1   | John Deeb |

| id  | name    | author_id (fk) |
| --- | ------- | -------------- |
| 10  | Dune    | 1              |
| 11  | Massiah | 1              |
Python:
```
class Book(models.Model):
	_name = 'book'
	_description = 
	name = fields.Char('Tittl', required = True)
	author_id = fields.Many2one(
		comodel_name='author',
		string='authro',
		ondelete='set null' # option: 'set null', 'restrict', 'cascade'
 	)
```
#### One2many:
One author has many books.
PostgreSQL will not create book_ids column in author. 
When odoo reads books_ids column it runs:
```
select * from book where author_id = <author.id>;
```
Python:
```
class Author(model.Model):
	_name = 'author'
	
	name = fields.Char('Name', required=True)
	book_ids = fields.One2many(
		comodel_name='book',
		inverse_name='author_id', # many2one field in book
		string='Books'	
	)
```
Xml will render a list:
```
<field name="book_ids"> 
	<list editable='bottom'>
		<field name='name' />
	</list>
</field>
```


## Inheritance:

- decorator [`model_create_multi()`](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#odoo.api.model_create_multi "odoo.api.model_create_multi") for the [`create()`](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#odoo.models.Model.create "odoo.models.Model.create") method 


# Object views:
UI Display


# Data files:
XML or CSV files 

## XML:
**General:**
- Everything is inside \<odoo> \</odoo>
- You do \<operation> \</operation>
- \<data noupdate="0">  if 1 odoo creates records when the module is installed but skips updating them when upgrade.
### Operations:
#### record:
update database records. Attributes:
- model (required) name of the model to update or create (ir.actions.act_window having window action that opens a model's view)
- id: external identifier for the record. !! STRONGLY RECOMMENDED (something you create by yourself to define this operation)
	- So if we did it like `estate_property_view_form` then I can reference it as `my_module.estate_property_view_form`
- context: 
- forcecreate : in update mode, if 0, odoo will only update the record if it already exist, it won't recreate if user manually deleted it
##### record of model="ir.ui.menu" which can have shortcut of \<menuitem>:
- id: required, external id for the manu item 
- action: if specified, should be external id of an action to execute when the menu is open
- name: optional. display name for the menu bar 
- parent: optional external id of the parent, if ommitted then it is top-level app icon 
- sequence: optional default 10 control ordering among sibling menus

#### Menuitem: 
Menu are in hierarchy: 
1- root menu. the one shows in the main app switcher screen
2- first level menu: one on the top bar
3- actions menu: shown when click on first level menu 

Remember in manifest to put the menus in the end because they have connection through action and it has to be loaded before


#### Field:
inside a \<record\> and it corresponds to python field defined in the model
- name
- type: 
- search: for relational fields, should be domain of the field's model. 
- ref: Mostly for many2one and reference fields

##### field for ir.acions.act_window:
- name: title to show at the top 
- res_model: model to represent views for. techincal \_name of the model whose records you want to display
- view_mode: comma seaparated view types (list, form, kanban, calendar, pivot graph)
- views: list of (view_id, view_type) pairs. 
	- view_type: list, form, graph...
- res_id: oipens specific record id directly (useful when view_mode = form)



#### delete:
Can remove any number of records previously defined.
- model (required) 
- id: external id of record to remove
- search: domain to find records 
- id and search are exclusive
#### function:
calls a method on a model, with provided params.
`model` and `name` specifying the model and name of method to call 
parameters can be providded to `eval`
Example: 
```

<odoo>
    <data noupdate="1">
        <record id="partner_1" model="res.partner">
            <field name="name">Odude</field>
        </record>

        <function model="res.partner" name="send_inscription_notice"
            eval="[[ref('partner_1'), ref('partner_2')]]"/>

        <function model="res.users" name="send_vip_inscription_notice">
            <function eval="[[('vip','=',True)]]" model="res.partner" name="search"/>
        </function>
    </data>

    <record id="model_form_view" model="ir.ui.view">
        ...
    </record>
</odoo>
```


### List
Root is list:
```
<list> ... </list>
```
It should be inside arch. Exmaple:
```
<record id="crm_lost_reasons" model="ir.ui.view">
    <field name="name">crm.lost.reason.list</field>
    <field name="model">crm.lost.reason</field>
    <field name="arch" type="xml">
	    <list string="Channel" editable="bottom">
		    <field name="name" /> 
	    </list>
    </field>  
</record>
```

#### List Root attributes:
- string: the view title. displayed only if you open an action that has no name
- 
#### List components:
List views accept the following children elements: [field](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-list-field), [button](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-list-button), [groupby](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-list-groupby), [header](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-list-header), [control, and create](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-list-control).
##### field:
- name: required. name of the field to render
- widget: 
- string: label of the field
- optional: [`show`, `hidden`]. make the visibility is optional. 
- readonly: Boolean
- invisible: True, False as python expression
	- `fname_c != 3`
- column_invisible: python expression
	- unlike invisible, it affects entire column and is evaluated without the subtree values 
- groups: The comma-separated list of user groups to whom the element is displayed.
- sum, avg:
	- `<field name="sent" sum="Total" /> <field name="clicks_ratio" avg="Average"/>`
##### column:
stack columns together
```
<list>
    <column string="LABEL">
        <field name="FIELD_NAME_1"/>
        <field name="FIELD_NAME_2"/>
    </column>
</list>
```
attribs:
- name
- string
- width
- column_invisible




##### button
display action buttons: 
```
<list>
	<button type="object" name="action_create_new" string="Create document"/>
	<button type="action" name="addon.action_create_view" string="Create and Edit"/>
</list>
```
- if type == "object", name the method to call from the view's model
- if type == "action", name is the ir.actions  action record to execute 
- icon
- help
- context: python dict 
##### groupby
##### control


### Form:
Form views accept the following children semantic components: [field](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-field), [label](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-label), [button](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-button), [Chatter widget](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-chatter), and [Attachments preview widget](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-attachment).
#### Form Example:
```
<record id="estate_property_form" model="ir.ui.view">

<field name="name">estate.property.form</field>

<field name="model">estate.property</field>

<field name="arch" type="xml">

<form string="New property">

<sheet>

<div class="oe_title">

<h1>

<field name="name" placeholder="Name" />

</h1>

</div>

<group>

<group>

<field name="postcode" />

<field name="date_availability" />

</group>

<group>

<field name="expected_price" />

<field name="selling_price" />

</group>

</group>

<notebook>

<page string="Description">

<group>

<field name="description" />

<field name="bedrooms" />

<field name="living_area_sqm" />

<field name="facades" />

<field name="garage" />

<field name="garden" />

<field name="garden_area" />

<field name="garden_orientation" />

</group>

</page>

</notebook>

</sheet>

</form>

</field>

</record>
```
#### Attributes: 
- string: view title, only if you open action has no name and whose target is new
- create: bool, disable/enable record creation on the view
- edit: bool
- duplicate: bool
- delete: bool. disable/enable record deletion on the view through action dropdown
#### Form field:
- name: name of field
- widget: widget used to represent how to represent the field:
	- many2one
	- many2one_avatar
	- many2one_avatar_user
	- selection 
	- 
- id: str, useful when there are several occurances of the same field in the view
- string 
- help 
- options: for relation fields, following options are available: `no_create`, `no_quick_create`, `no_open` `no_creat_edit`
- readonly
- required
- invisible
- groups
- domain ?? 
- context: {} context to use when fetching possible values and creating or searching records, should evaluates to dict 
```
<field name="fname" context="{
    'TYPE_view_ref': 'ADDON.MODEL_view_TYPE',
    'group_by': 'FIELD_NAME',
    'default_FIELD_NAME': ANY,
    'search_default_FIELD_NAME': True,
    'OTHER_BUSINESS_KEY': ANY,
  }"/>
```
- nolabel: bool
- placeholder: str
- mode: comma-separated list of display modes to use for the field's linked reords. Allowed modes are: list, form, kanban and graph 
- class The styling uses the [Bootstrap](https://getbootstrap.com) framework and [UI icons](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/icons.html#reference-user-interface-ui-icons).
#### Form label:
```
<form>
	<div class="col col-md-auto">
		<label for="FIELD_NAME" string="label" />  
	</div>
</form>
```
- for 
- string
- class: might be bootstrap
- invisible
#### Form button:
- type ['object' , 'action']
- name
- string
- icon 
- help 
- special: ['save', 'cancel']
- confirm: str, confirmation message to show before performing button's action 
- data-hotkey: str The hotkey ([keyboard_shortcut](https://en.wikipedia.org/wiki/Keyboard_shortcut), similar to an [accesskey](https://www.w3.org/TR/html5/editing.html#the-accesskey-attribute)) that is bound to the button.
#### Form chatter:
The [chatter widget](https://www.odoo.com/documentation/20.0/developer/reference/backend/mixins.html#reference-mixins-mail-chatter)
It is added with a `chatter` element when the model inherits the `mail.thread` mixin.
```
<form>
	<sheet> ... </sheet>
	<chatter />
</form>
```
#### Form structural component: 
Form views accept the following children structural components: [group](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-group), [sheet](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-sheet), [notebook](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-notebook), [notebook](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-notebook), [newline](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-newline), [separator](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-separator), [header](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-header), [footer](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-footer), [Buttons container](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-button-container), and [Title container](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-title-container).
##### group:
- string: title displayed for the group
- col: int number of columns in group. Default: 2
- colspan: 
- invisible: python expression that evaluates to bool
##### sheet: 
sheet element can be used as direct child of the form root element for a narrower and responsive layout. Usually contains group eleements
##### notebook & page: add tabbed sections
notebook element defines a tabbed section
Each tab is defined through `page` child element
`notebook` should not be placed within group elements
page attributes:
- string
- invisible
##### newline: 
used within group elements to end current row early
```
<group>
...
	<newline />
...
</group>
```
https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form

### Search

Search accepts : [field](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-search-field), [filter](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-search-filter), [separator](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-search-separator), [group](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-search-group), and [searchpanel](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-search-searchpanel).
#### Field:
field defines a domains. with AND operator s default
- name: name of the field to filter on
- string: label of the field
- operator
- filter_domain: the domain to use as field's search domain, python expression that evaluates to [domain](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#reference-orm-domains). IT can use self to inject provided value in the custom domain (what user typed). 
Examples:
```
<field name="postcode" />
<field name="full_address" string="Address/postcode/name" filter_domain="['|', '|', ('name', 'ilike', self), ('full_address', 'ilike', self), ('postcode', 'ilike', self)]" />
```

#### Filter:
Filter used to create pre-defined filters that can be toggled in the search view.
##### Attributes: 
- name: name of filter 
- string: label 
- help
- domain
- date: name of the field and when this filter created, it will make dropdown of custom subfiters or you can create a sub filter yourself, see examples
- context: merged into action's domain to generate search domain. context group_by set with a field as avalue can be used to define a group available in the Group By menu.
- 

##### Examples: 
```
<search>
 <filter name="available" string="Available" domain="[ '|', ('state', '=', 'new'), ('state', '=', 'offer_received') ]" />

<filter string="Available Date" name="filter_available_date" date="date_availability" />


<filter string="Creation Date" name="filter_create_date" date="create_date">
   <filter name="create_date_last_30_days" string="Last 30 Days" domain="[('create_date', '&gt;', datetime.datetime.combine(context_today() - relativedelta(days=30), datetime.time(23, 59, 59)).to_utc())]"/>
</filter>

    <filter string="Category" context="{'group_by': 'category_id'}"/>

</search>
```
##### Warning:
Sequences of filters (without non-filters elements separating them) are treated as inclusively composited: they will be composed with `OR` rather than the usual `AND`.

Example: for or:
```
<filter domain="[('state', '=', 'draft')]"/>
<filter domain="[('state', '=', 'done')]"/>
```
Example for and:
```
<filter domain="[('state', '=', 'draft')]"/>
<separator/>
<filter domain="[('delay', '&lt;', 15)]"/>
```


### Search Domain:
Used for filtering and searching. YOu combine simple conditions on a field expression with logical operators.
#### EXAMPLES:
```
# simple condition domains
d1 = Domain('name', '=', 'abc')
d2 = Domain('phone', 'like', '7620')

# combine domains
d3 = d1 & d2  # and
d4 = d1 | d2  # or
d5 = ~d1      # not

# combine and parse multiple domains (any iterable of domains)
Domain.AND([d1, d2, d3, ...])
Domain.OR([d4, d5, ...])

# constants
Domain.TRUE   # true domain
Domain.FALSE  # false domain

#To search for partners named _ABC_, with a phone or mobile number containing _7620_:
Domain('name', '=', 'ABC') & (
  Domain('phone', 'ilike', '7620') | Domain('mobile', 'ilike', '7620')
)

# To search sales orders to invoice that have at least one line with a product that is out of stock:

Domain('invoice_status', '=', 'to invoice') \
  & Domain('order_line', 'any', Domain('product_id.qty_available', '<=', 0))
  
# To search for all partners born in the month of February:
Domain('birthday.month_number', '=', 2)

```
A domain can be a simple condition **`(field_expr, operator, value)`**
#### Operators:
- =
- !=
- >
- >=
- <
- <=
- =?
- =like: matches `field_expr` against the `value` pattern. Uderscore `_` stands for matches any single character; percent sign `%` matches any string of zero or more characters
- like (and `not like`): matches `field_expr` against the `%value%` pattern. 
- ilike: case insensitive of `like`
- in
- child_of
- parent_of
- any 
#### Warning xml:
XML would not allow using `>` or `&` , so we have to use references: 
`&lt;` for `<` and `&amp;` for `&`. Other entity references (`&gt;`, `&apos;` & `&quot;`) are optional.


## Actions
behavior of the system in response to user actions: login, action button, selection of an invoice
Actions can be stored in db or returned as dictionaries in e.g. button methods
- type: category of action, which fields may be used and how the action is interpreted
- name: short user-readable description of the action 
The client might get actions in 4 forms:
- False: if any action dialog is open, close it
- A string: if a client action matches, interpret as client action's tag, otherwise treat as a number
- Number: read corresponding action record from db. might be db identifier
- Dict: trat as client action descriptor and execute
### Bindings:
Aside from two mandatory attributes, all actions share optional attributes to present an action in model's contextual menu:
- binding_model_id: specifies which model the action is bound to. For server actions use `model_id`
- binding_type: type of bidnding 
- action (default) that will appear in the `Action` contextual menu of the bound model
- report: sepccifies that the action will appear in the `Print` contextual menu of the bound model 
- binding_view_types: comma 

### Window actions (ir.actions.act_window)



# Web controllers
Handle requests from web browser
