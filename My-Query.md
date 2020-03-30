Using `My Query` you can create your own queries which can execute MQLs or sms(SuperMQL Script) behind it. You could also create alias to existing MQL query or create a short alisa for long MQL queries.

# SuperMQL.MyQuery.xml
All 'My queries' are stored in this XML file. This file is also located on the current directory where `SuperMQL.Config.xml` is located . If you don't have any 'My Queries' then this file will not be exist, but once you add a new my query it will be created on current path.

If you can't find file, you can also execute command `config` to find current directory.

# Add new 'My Query'

Syntax to add new my query is : 

`myq add myquery <<< YOUR_QUERY >>> === <<< NATIVE_QUERY >>>`

For example, Lets say , you want to add alias to `eval expression 'count true' on temp query bus TYPE * *` and alias is `count obj TYPE` then you will execute query like this. 

`myq add myquery <<< count obj {1} >>> === <<< eval expression 'count true' on temp query bus {1} * * >>>`

> You might asking question to yourself, what is this {1} ? :+1:  Let's talk about this topic in section **What is number macro**  

So, once, you execute this command, it will add a new node in SuperMQL.MyQuery.xml file like this :

```XML
<Query>
    <MyQuery>count obj {1}</MyQuery>
    <NativeQuery>eval expression 'count true' on temp query bus {1} * *</NativeQuery>
</Query>
```
You can also manually edit SuperMQL.MyQuery.xml file and add your own queries.

Now, you can execute newly added my query like this : 

`myq count obj "Part"`

You have to replace number macro with value which you want to pass to native query. 
> Note : You always have to surround number macro replaced value in double quote like "Part" . 

# What is number macro 

Number macros are like variables, which catch the values from My query and pass it to the native query. 

For example, in above example our MyQuery was : `count obj {1}`
and native query was : `eval expression 'count true' on temp query bus {1} * *`

when you will execute my query like this: `myq count obj "Part"`

Value "Part" will be stored in the number macro {1} and will be retrieved by native query so, at the end query will be executed like this :

`eval expression 'count true' on temp query bus Part * *`

:100: 

### There are 2 important things to notice: 
1. Number macro are always start with 1 and never with 0. 
2. While replacing number macro with actual value, it should be surrounded by double quotes. It means `myq count obj Part` is not a valid my query because Part is not surrounded by double quotes, but this is valid my query : `myq count obj "Part"` .

>NOTE: There is already one `SuperMQL.MyQuery.xml` provided with download package. You can copy it in the current/working path and start SuperMQL to use it.

# Where to place SuperMQL.MyQuery.xml file: 
SuperMQL.MyQuery.xml should be present on the current/working directory of SuperMQL. Working/current directory can be a directory where SuperMQL.jar is placed. 

Somehow if you can't find path of Working/current directory then you can execute command `config`, it will show you path of the config file. On the same path you have to copy the `SuperMQL.MyQuery.xml` file