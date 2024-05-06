# Get Page Parameter in Zoho Creator

```
<script type="text/javascript">
 $(document).ready(function () {
 ZOHO.CREATOR.init().then(function (data) {
  var pageParams = ZOHO.CREATOR.UTIL.getQueryParams();
  console.log(pageParams);
 });
});
</script>
```