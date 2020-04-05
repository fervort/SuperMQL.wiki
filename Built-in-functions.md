Following functions are already written in SuperMQL. You can use this in SuperMQL Script (.sms) or in Interactive script.

# * mql

**Input:** MQL query

**Output:** Result of query

**Example: **

`String str = mql("list vault *");`

# * mqlAsL 

mqlAsL (MQL as List)

**Input:** MQL query

**Output:** Return List of records. For example in case of `list attribute *` it will return all attributes in the list.

**Example: **

`List list = mqlAsL("list attribute *");`

It will return list of attributes.

# * mqlAsLL

mqlAsLL (MQL as List of List)

**Input:** MQL query

**Output:** Return List of records and every record will have result of dump . dump character should be a pipe `|` .

**Example**: 

`List list = mqlAsL("temp query bus * * * limit 10 select id type name revision dump |");`

It will return list of objects in first list and every list there will be a sub-list which will contain type name revision and id . So 3rd element will be id, 4th will be type, 5th will be name like this.

