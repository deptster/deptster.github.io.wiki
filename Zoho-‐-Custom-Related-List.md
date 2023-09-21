### Create a Custom Related 
The objective is to show data of Lead -> Properties -> Lead  (where '->' symbol is related to)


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



### Add link in the related list: <br>
`responseXML = responseXML + "<row cnt='" + rowVal + "'><FL val='No'>" + count + "</FL><FL val='Property Name'>" + prop_name + "</FL><FL val='Property Owner' link='true' url='https://crm.zoho.com/crm/org763988065/tab/Leads/"+ related_list.get("Lead_ID") +"'>" + lead_name + "</FL><FL val='Lead Status'>" + lead_status + "</FL><FL val='Priority'>" + lead_pro + "</FL><FL val='Company'>" + lead_com + "</FL><FL val='Property Type'>" + prop_type + "</FL><FL val='Property States'>" + prop_states + "</FL><FL val='Lead Mobile'>" + lead_mob + "</FL><FL val='Lead Phone'>" + lead_pho + "</FL><FL val='Other Phone'>" + lead_opho + "</FL><FL val='Home Phone'>" + lead_hpho + "</FL><FL val='Email'>" + lead_mail + "</FL></row>";`
