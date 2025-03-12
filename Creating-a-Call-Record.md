# Mandatory Fields that are required for call Record Creation:
```
callsMap = Map();
callsMap.put("Call_Type", "Inbound");
callsMap.put("Call_Start_Time", "2018-03-26T15:17:39+05:30");
resp = zoho.crm.createRecord("Calls", callsMap);
info resp;
```