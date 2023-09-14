Create a Custom Related to show data of Lead -> Properties -> Lead  (where -> is related to)


`prop_details = zoho.crm.getRelatedRecords("Properties1","Leads",Lead_ID); ` <br>
`responseXML = ""; ` <br>
`rowVal = 0;` <br>
`count = 0; ` <br>
`if(prop_details.size() > 0) ` <br>
`{ ` <br>
`	for each  prop in prop_details ` <br>
`	{ ` <br>
`		lead_details = zoho.crm.getRelatedRecords("Leads11","Properties",prop.get("Properties").get("id")); ` <br>
`		info lead_details; ` <br>
`		if(lead_details.size() > 0) ` <br>
`		{ ` <br>
`			responseXML = responseXML + "<record>"; ` <br>
`			for each  related_list in lead_details ` <br>
`			{ ` <br>
`				count = count + 1; ` <br>
`				//         property_id = related_list.get("id"); ` <br>
`				prop_name = related_list.get("Properties").get("name"); ` <br>
`				prop_owner = related_list.get("Leads").get("name"); ` <br>
`				//         property_leads = related_list.get("Leads").get("name"); ` <br>
`				responseXML = responseXML + "<row cnt='" + rowVal + "'><FL val='No'>" + count + "</FL><FL val='Property Name'>" + prop_name + "</FL><FL val='Property Owners'>" + prop_owner + "</FL></row>"; ` <br>
`				rowVal = rowVal + 1; ` <br>
`			} ` <br>
`			responseXML = responseXML + "</record>"; ` <br>
`			responseXML = "<count>" + rowVal + "</count>" + responseXML; ` <br>
`		} ` <br>
`	} ` <br>
`} ` <br>
`else ` <br>
`{ ` <br>
`	responseXML = responseXML + "<error><message>No related records found.</message></error>"; ` <br>
`} ` <br>
`return responseXML;`