# What is Interactive Script(iscript)
Interactive script is a way of manipulating output of MQL on the fly using programming features like loops, conditions and sysouts.

# How to execute interactive script:
You can execute interactive script in SuperMQL prompt . Please take a note that interactive script should be started with `i` ( i stand for Interactive) otherwise it will not be considered as interactive script.

For example:

`Smql<1> i String result=mql('list type *'); print result ;`

See `i` written before `String` . Here `String result=mql('list type *'); print result;` is a complete interactive script. In this script, we are storing result of MQL in variable `result` and then printing it.

This is very basic example of interactive script(iscript). Check some following examples:

> Note: Every interactive script is a valid SuperMQL script (.sms) 

# Examples 
> Note: Please don't try this script directly on production. This scripts are for demonstration purpose.
## List all types which are using 'Find Number" as attributes :

`Smql<1> i mqlAsLL("list type * select name attribute dump |").each{ if(it.contains("Find Number")) { println it.get(0) } } ;`

Here, we are using mqlAsLL inbuilt function. [Read more about built in functions here](https://github.com/fervort/SuperMQL/wiki/Built-in-functions)

## Remove product from user

`Smql<2>i mqlAsL("list person * where product=='PDE'").each{ mql("modify person $it remove product PDE") }`

This `iscript` will remove all user from product PDE.

## Update description of all business object to 'XYZ PQR' which has title 'ABC LMN'

`Smql<3>i mqlAsLL(/temp query bus Part * * limit 10 where 'attribute[Title]=="ABC LMN"' select id dump |/).each { println mql("mod bus ${it.get(3)} description 'XYZ PQR' ")}`

Here, we have used `/` forward-slash to pass `temp query bus` to function mqlAsLL because we are already using double quote and single quote in the query. 

## Print type name and revision of all object ids stored in local file

`Smql<4>i new File("c:/file/abc.txt").eachLine{ line->printf mql("print bus $line select type name revision dump |")}`

## Execute all MQLs stored in local file

`Smql<4>i new File("c:/file/MigrateObject.mql").eachLine{ line->printf mql(line) }`

