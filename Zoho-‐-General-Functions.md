### If Null
`collection_variable = ifnull(rec.get("Email")," ");` <br>
`rec.get("Email")` is visible ifNull is false. <br>
` ` is visible ifNull is true.


### To List
```
products  =  "ZohoCreator/ZohoCRM";
productList  =  products.toList("/");
info productList; // Returns ZohoCreator,ZohoCRM
```