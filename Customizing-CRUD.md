The behavior of built-in CRUD UI generator is defined in `CRUD\CRUDHandler`, you can specify the model class in the class property to generate list page, edit page and other related UI components.

`CRUD\CRUDHandler` is based on CRUD RecordAction of ActionKit, ActionKit can generates APIs for model classes, and you don't have to write code to handle it. the action classes will be generated lazily.