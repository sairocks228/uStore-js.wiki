Hi,
With the below code we can hide color buttons by individually. Suppose, if customer dont want to see the black color button option then the code is like

**<script type="text/javascript">**
**var clrId;**
**window.setTimeout(function(){**
**clrId=$("#ctl00_cphMainContent_ucDialCustomization_Duc250831_uEditRTF_IFrame").contents().find(".btn");**
**clrId[3].style.display="none";//This is to hide black color**

**}, 1000);**
**</script>**

In the code i created **clrId** variable. this variable is holding the contents of colors that RTE contains. and array values for colors are 
for Black color array value is 3
for White color array value is 4
for Aqua color array value is 5
and so on..
like this we can count and hide desired color buttons.