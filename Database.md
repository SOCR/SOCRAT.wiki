## app.db module
This module is wrapper on top of datavore, a lightweight in-browser javascript database. datavore doesnt have an inbuilt event system to register listeners on the data. We use an instance of the [Mediator](https://github.com/SOCRedu/SOCR-framework/wiki/Mediator) to give datavore a publish/subscribe system.
Also, datavore doesnt have in-built memory. It doesnt store/save the tables created by it in the app. This angular wrapper takes care of that too.

To start using, you need to include this module.
```coffeescript
mod = angular.module "MyAPP" ,["app.db"] 

mod.service "test",[
    "database"
    (database)->
        #code goes here
        #database.createTable "foo"

]
```

#### API

_database.create(input,tname)_

_database.addColumn(cname, values, type, iscolumn...,tname)_

_database.removeColumn(cname,tname)_

_database.addListener(opts)_

_database.destroy(tname)_
