Get a field Value: <br>
```var cgpid = ZDK.Page.getField('Cust_Grp_ID').getValue();```

Set a field Value: <br>
```ZDK.Page.getField('Customer_Group_Name').setValue(cgpid.name);```

Fetch Records from different module and set values in various fields: <br>
```var gprec = ZDK.Apps.CRM.Customer_Group.fetchById(cgpid.id);
ZDK.Page.getField('Account_Type').setValue(gprec.Customer_Type);
ZDK.Page.getField('Round_off_Amount_Required').setValue(gprec.Round_off_Amount_Required);
ZDK.Page.getField('Invoice_Whatsapp_Required').setValue(gprec.Invoice_Whatsapp_Required);
ZDK.Page.getField('Digitally_Signed_Invoice_Required').setValue(gprec.Digitally_Signed_Invoice_Required);
```

Syntax to traverse maps: <br>
```collection_Variable_Name.field_API_Name```

Disable fields code: <br>
```ZDK.Page.getField("Cust_Grp_ID").setReadOnly(true);```

Setting a field mandatory based on conditions: <br>
```ZDK.Page.getField('Whatsapp_Number').setMandatory(true);```