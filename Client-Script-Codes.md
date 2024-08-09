### Phone Number Validation in Loop

```
//Creating an Array of Field Values:
var val = [];
val[1] = ZDK.Page.getField("NO1"); 
val[2] = ZDK.Page.getField("NO2");
val[3] = ZDK.Page.getField("NO3");
val[4] = ZDK.Page.getField("NO4");
val[5] = ZDK.Page.getField("NO5");

//Defining a Regular Expression for Validation:
const alphanumericRegex = /^[0-9]{10}$/;

errorCount = 0; //is initialized to 0 to keep track of validation errors.
var res = []; // is an array to store error messages.

//Looping Through Fields and Validating:
for (var i = 1; i < 25; i++) {
  // var varName = "val"+i;
  if (val[i] != null) {
    if (alphanumericRegex.test(val[i].getValue())) {
      log("correct value");
    } else {
      errorCount += 1;

    //Displaying Error Messages:
      res[0] = (i == 1) ? val[i].showError('Enter the correct value of ') : "";
      res[0] = (i == 2) ? val[i].showError('Enter the correct value of ') : "";
      res[0] = (i == 3) ? val[i].showError('Enter the correct value of ') : "";
      res[0] = (i == 4) ? val[i].showError('Enter the correct value of ') : "";
      res[0] = (i == 5) ? val[i].showError('Enter the correct value of ') : "";

      log("incorrect value" + i);
    }
  }
  
}

//Returning False if Errors Exist to stop the record from saving:
if (errorCount != 0) {
  return false;
}
```