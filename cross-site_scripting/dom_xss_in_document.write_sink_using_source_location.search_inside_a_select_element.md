# DOM XSS in `document.write` sink using source `location.search` inside a select element

## Lab Description
This lab contains a DOM-based cross-site scripting vulnerability in the stock checker functionality. It uses JavaScript `document.write`, which writes data out of the page, and the `document.write` function is called with data from `location.search`, which we can control directly from the website's URL. The data is enclosed within the select element.

---

## My Approach
When I first came across this lab, I at the very first opened any product page and inspected the HTML body of the response page to review the stock check functionality or the script used in the stock checker functionality. When I visited the HTML body, I found that there is a script like this:

```
var stores = ["London","Paris","Milan"];
var store = (new URLSearchParams(window.location.search)).get('storeId');
document.write('<select name="storeId">');
if(store) {
  document.write('<option selected>'+store+'</option>');
}
for(var i=0; i<stores.length; i++) {
  if(stores[i] === store) {
    continue;
  }
  document.write('<option>'+stores[i]+'</option>');
}
document.write('</select>');
```

1. Here, the `store` variable is storing the content of the `storeId` parameter supplied by the URL and accessed using the `URLSearchParams.get()` function.
2. The `document.write('<select name="storeId"')` creates a select tag with the name attribute set to `storeId`.
3. The `if(store)` condition creates an option inside the select HTML markup if the `store` has any content supplied to it.
4. The `for(var i=0; i<stores.length; i++)` loop creates the options for the elements inside the list stored in the `stores` variable.
5. Lastly, the `document.write('</select>')` closes the select tag initiated in `STEP 2`.


---

## Entire Pipeline & Solution


---

## The Vulnerability


---

## What Defenders Can Do (Mitigations)


---
