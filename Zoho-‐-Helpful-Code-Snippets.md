### Code to get the Active Users based on Role Name

```
roleName = "'Role Name'";
queryMap = Map();
queryMap.put("select_query", "select id, first_name, last_name, role.name, status from users where ((role.name="+roleName+") and (status = 'active'))");
response = invokeurl
[
	url :"https://www.zohoapis.in/crm/v6/coql"
	type :POST
	parameters: queryMap.toString()
	connection:"userconn"
];
info response;
```