### Argument Name:
function (String crmAPIRequest) {}

### Format body in crmAPIRequest:
This is for MailChimp Webhook
```
// var1 should be crmAPIRequest.get("body");
var1 = "type=unsubscribe&fired_at=2023-12-11+07%3A08%3A43&data%5Baction%5D=unsub&data%5Breason%5D=manual&data%5Bid%5D=9ac084f5fa&data%5Bemail%5D=deepan.tripathi%40test.io&data%5Bemail_type%5D=html&data%5Bip_opt%5D=103.89.74.49&data%5Bweb_id%5D=290630306&data%5Bmerges%5D%5BEMAIL%5D=deepan.tripathi%40test.io&data%5Bmerges%5D%5BFNAME%5D=&data%5Bmerges%5D%5BLNAME%5D=deepan+Test&data%5Bmerges%5D%5BADDRESS%5D=&data%5Bmerges%5D%5BPHONE%5D=&data%5Bmerges%5D%5BBIRTHDAY%5D=&data%5Blist_id%5D=7893145530";
decoded_var = zoho.encryption.urlDecode(var1).tolist("&");
// info bharat;
for each fu in decoded_var
{
	if ( fu.contains("data[email]") ) 
    {
		info fu.getSuffix("=") ;
    }
}
```
