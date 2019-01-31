# Data Model
The conceptual building block of the data-model is the **entity**. An entity is for example a Customer, Lead or Opportunity. We use entity **fields** to capture data, for example the customer's address. There is a fixed set of **field types**. These are provided to best match the nature of the captured data, such as text, date, money and relationship. 

# Entity
An entity is fully described by the following attributes. Keep in mind that this definition is generic, each entity has these attributes.
1. **Logical name** - the unique name (_account_)
2. **Display name** - the localised name, intended for display (_Customer_)
3. Set of **Fields**
4. **Primary Key** - the name of the primary key field (_accountid_)
5. **Primary Name** - the name of the field that is used as the name of the entity record. (_name_)
6. **Permissions** - base permissions. These can be further restricted by the user's security role(s).
7. **State, Status** - the possible states of records.

# Field
Field is described by these attributes. Some attributes only apply to certain field types.
1. **Logical name** - the unique name (_name_)
2. **Display name** - the localised name, intended for display (_Customer Name_)
3. **Type** - the type of data this field can hold (_Text_, _Whole Number_)
4. **Required** - whether the field must contain a value.
5. **Minimum, Maximum** - applies to numeric fields. The min, max constrains.
6. **Default Value** - the default value of the field. When a new record is created this field will be initialised to the default value.
7. **Format** - display format (sub-type) that controls how the field value is presented and/or used. For example _Email_ - underline and click will create a new email.
8. **Targets** - For **Lookup**-type (reference) fields. The entities this field can point to.
9. **Permissions** - Field access permissions (_Read_, _Update_, _Create_).

**Primary key** is the globally unique id of an entity, stored as a 128 bit System.Guid.

### Field Permissions
Field access permissions define the way a user can interact with a field in the appn UI.
1. **Read** – if no other permission, the field will be non-editable. (For example the order total price is read-only, because it is system calculated.)
2. **Update** – the field can be modified, if not creating a new entity record.
3. **Create** – the field can be modified, if creating a new entity record. (For example the order currency can only be selected when creating a new order.)

## Field Type
### Text
The value of a field of this type is free text. You can control the display of the fields with the **Format** attribute. The **MaxLength** attribute controls how much text can be stored in the field.
### Whole Number
Stores a whole number between the configured minimum and maximum values.
### Decimal Number
Stores a number between the configured minimum and maximum values. The **Precision** attribute controls how many decimal places are allowed.
### Floating point Number
Stores a floating point number between the configured minimum and maximum values (scientific).
### Picklist
Stores a number corresponding to a user's selection from a pre-defined list of value-label pairs.
### Lookup (Reference)
The value of a field of this type contains the **primary key** and **logical name** of an entity record.
In database lingo it corresponds to an foreign key. Lookup-type field can target multiple entities, for example an _order’s_ _parentcustomerid_ can be either an _account_ or a _contact_. To deal with this, both the target entity record’s id and logical name are stored. 
### Money 
Similar to the **decimal** type. Uses the value of the _transactioncurrencyid_ field value of the entity record for advanced formatting (shows the currency identifier). Its precision (number of decimal places) can be set directly or taken from the actual currency entity record associated with the particular record.
### DateTime
Holds a date and time value. **Format** can be used to limit the display to Date only. DateTime values are stored as UTC while displayed in the user's time zone. Thus users in different time zones see a different value.
Optionally the field can be marked as **Time Zone Independent**, in which case application does not shift the value to user's time zone, eg. all users see the same value.
### Status (StateCode) 
Field of this type holds the entity record state within the system.
### Status Reason (StatusCode) 
This is a more detailed state description. There is one or more status codes for each state code. If there are more, one is marked as the default.

## Names
Entities and fields have several names so let us clear them up:
1. **Logical name** – lowercase technical name. For custom entities starts with a prefix (resco_).
2. **Display name** – the localized name used in the end user GUI, also called primary name.