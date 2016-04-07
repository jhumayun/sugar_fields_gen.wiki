# Welcome to the sugar_fields_gen wiki!
## Overview
sugar_fields_gen is the script written for automatically generating the custom sugar fields. All you need to do is following: 

    1. Specify the attributes for sugar fields in fields.csv file and config.php file.
    2. Execute index.php file.
    3. copy the folders generated in 'output' directory.
    4. paste the folder(s) in your sugarcrm instance.
    5. run Repair & Rebuild on your sugarcrm instance.
    6. you can now view the fields in studio.

## Design Pattern
[Factory design pattern](http://www.phptherightway.com/pages/Design-Patterns.html) is used in this script. The [gen](https://github.com/jhumayun/sugar_fields_gen/tree/master/gen) folder contains the core functionality of field generation process. [Field Factory](https://github.com/jhumayun/sugar_fields_gen/blob/master/gen/FieldFactory.php) class is the factory of all [field types](https://github.com/jhumayun/sugar_fields_gen/tree/master/gen/field_types).
Each [field type](https://github.com/jhumayun/sugar_fields_gen/tree/master/gen/field_types) extends the base class [Field](https://github.com/jhumayun/sugar_fields_gen/blob/master/gen/Field.php) which contains common logic for generating file for all [field types](https://github.com/jhumayun/sugar_fields_gen/tree/master/gen/field_types). All [field types](https://github.com/jhumayun/sugar_fields_gen/tree/master/gen/field_types) are having almost the same code but the logic which is not common in all field types is implemented in the class of specific field type.