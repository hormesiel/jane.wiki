For each XML entity file you'll write (each one typically representing a SQL table or a data model element), you must ensure that its content follows some guidelines, or you won't pass the last and most interesting step: code generation.

This document is like a reminder. It contains everything you **can** write in your XML entities files. I'll do my best to keep it regularly updated based on latest changes.

**Note:** Examples below are taken from [example2](https://github.com/flawyte/jane/tree/master/tests/example2).

## Entity node

`entity` is the root node of every Jane-compliant XML entity file. Each XML entity file has only one `entity` node. An entity is defined by `attributes` and `references`, see below.

It supports the following attributes (\* means required):

- *`name`: The entity name, like `Task`, `Product`...
- *`plural`: The entity name in its plural form, like `Tasks`, `Products`...

### Example

```xml
<entity name="User" plural="Users">
  ...
</entity>
```

## Attributes node

`attributes` is only a "wrapper" node for multiple `attribute` nodes. See below.

## Attribute node

`attribute` is the first kind of node that is used to describe data within an entity.

It supports the following attributes (\* means required):

- *`name`: The attribute name, like `id`, `first_name`...
- *`type`: The attribute type, one of `Boolean`, `Date`, `DateTime`, `Decimal(p,s)`, `Integer`, `String`
- `genre` (default is none): For `String` typed attributes only. Specifies the genre of the attribute, one of: `address`, `city`, `country_code`, `country`, `email`, `first_name`, `last_name`, `md5`, `paragraph`, `postal_code`, `phone`, `sha1` or `word`. If genre is set, randomly generated data will match the specified genre. If no genre is specified and the attribute's name is a genre, its `genre` value is automatically set to the related genre. If `regex` is specified, this attribute won't be used and instead, regex's value will be used for checks and data generation.
- `max-length` (default is none): Specifies the maximum number of characters allowed
- `min-length` (default is none): Specifies the minimum number of characters required
- `nullable` (default is false): Whether this attribute's value can be set to `null` or not
- `primary-key` (default is false): Whether the attribute is an auto-incrementing integer or not
- `default` (default is none): The attribute's default value. Some important points here:
  * `"null"` is treated as `null` and not as a string value no matter the attribute's type
  * `"false"` and `"true"` are treated casted to booleans if the attribute's type is `Boolean`
  * if the value starts with `raw:`, then the value will be outputed as-is in the generated SQL code, useful for columns whose default value is a SQL function (e.g. `raw:DATE()`)
- `regex`: A regex that the attribute's value should imperatively match. This value is also used when generating ready-to-insert dummy data for your database (e.g. if the regex is an email, all values generated for this column in every `insert into` statement will be email addresses)

### Example

```xml
<entity ...>
  <attributes>
    <attribute name="id" type="Integer" primary-key="true" />
    <attribute name="first_name" type="String" />
    <attribute name="last_name" type="String" />
    <attribute name="email" type="String" unique="true" regex="[a-z0-9._+-]{1,20}@[a-z0-9]{3,15}\.[a-z]{2,4}" />
    <attribute name="password" type="String" genre="sha1" min-length="8" />
    <attribute name="signup_datetime" type="DateTime" default="DATETIME()" />
  </attributes>
</entity>
```

## References node

`references` is only a "wrapper" node for multiple `reference` nodes. See below.

## Reference node

`reference` is the second kind of node that is used to describe data within an entity. References are similar to foreign keys in SQL.

It supports the following attributes (\* means required):

- *`entity`: The referenced entity's name (in its singular form)
- *`attribute`: The referenced entity's column (e.g. `id_xxx` most of the time)
- *`as`: An alias, typically the attribute name in the referring entity that will refer to the target entity's attribute (e.g. `user_id`, `parent`...)
- `nullable` (default is false): Whether this reference's value can be set to `null` or not

```xml
<entity name="Order" plural="Orders">
  ...
  <references>
    <reference entity="Product" attribute="id" as="product" />
    <reference entity="User" attribute="id" as="user" />
  </references>
</entity>
```