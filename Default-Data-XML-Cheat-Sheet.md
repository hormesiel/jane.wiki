For each XML data file you'll write (each one typically representing data to insert in an SQL table), you must ensure that its content follows some guidelines, or you won't pass the last and most interesting step: code generation.

This document is like a reminder. It contains everything you **can** write in your XML data files. I'll do my best to keep it regularly updated based on latest changes.

**Note:** Examples below are taken from [example2](https://github.com/flawyte/jane/tree/master/tests/example2).

## Data node

`data` is the root node of every Jane-compliant XML data file. Each XML data file has only one `data` node. A data set is composed of `record`s, see below.

It supports the following attribute (\* means required):

- *`for`: The related table's name

### Example

```xml
<data for="Products">
  ...
</data>
```

## Record node

A `record` corresponds to a set of data to insert into your database. Typically, it corresponds to an SQL row to create.

The supported attributes depends on the related SQL table's schema. For example, for [this entity/table](https://github.com/flawyte/jane/blob/master/tests/example2/Product.xml), the following attributes are supported: `id`, `name`, `price`, `description`, `stock` and `category`.

### Example

```xml
<data for="Products">
  <record name="Cheap Laptop" price="499.99" description="blablabla" stock="10" category="2"></record>
  <record name="Powerful but expensive Laptop" price="999.99" description="blabliblo" stock="7" category="2"></record>
  <record name="Super Big TV" price="1099.99" description="Enjoy this lorem ipsum as a description." stock="0" category="4"></record>
</data>
```

... will give the following output (for MySQL):

```bash
$ jane mysql --from tests/example2/ --data --db-name MyDatabaseName --user root
```

```sql
USE MyDatabaseName;

INSERT INTO Products (name, price, description, stock, category) VALUES (
  "Cheap Laptop", /* name */
  499.99, /* price */
  "blablabla", /* description */
  10, /* stock */
  2 /* category */
);

INSERT INTO Products (name, price, description, stock, category) VALUES (
  "Powerful but expensive Laptop", /* name */
  999.99, /* price */
  "blabliblo", /* description */
  7, /* stock */
  2 /* category */
);

INSERT INTO Products (name, price, description, stock, category) VALUES (
  "Super Big TV", /* name */
  1099.99, /* price */
  "Enjoy this lorem ipsum as a description.", /* description */
  0, /* stock */
  4 /* category */
);
```