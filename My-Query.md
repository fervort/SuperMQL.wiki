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