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

1. Here, the `store` variable is storing the content of the `storeId` parameter supplied by the URL and accessed using the `(new URLSearchParams(window.location.search)).get('storeId')` function.
2. The `document.write('<select name="storeId"')` creates a select tag with the name attribute set to `storeId`.
3. The `if(store)` condition creates an option inside the select HTML markup if the `store` has any content supplied to it.
4. The `for(var i=0; i<stores.length; i++)` loop creates the options for the elements inside the list stored in the `stores` variable.
5. Lastly, the `document.write('</select>')` closes the select tag initiated in `STEP 2`.

Here, the important thing is that the SOURCE is `window.location.search`, which is giving the data controlled by an attacker. And the SINK is `document.write`, which embeds our payload script into the HTML body, after which our payload will execute. 

When I see this script, I get to know that it accepts a user-supplied query in the URL and makes it an option without any type of sanitization. After `?productId=2`, I tried supplying `&storeId=abcd123` first, and I saw that my random alphanumeric string was now listed as an option in the drop-down list. Next, I tried supplying `&storeId=<script>alert(1)</select>` and the payload executed as expected, and I solved my lab.


---

## Entire Pipeline & Solution
1. Open the lab's website by clicking the `ACCESS THE LAB` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/29844e2c-1d8a-49be-8915-22fb91f87ab0" />

2. Click `View details` on any of the listed products.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/857eb041-fd97-4a25-a1f5-5deff7ab0945" />

3. In the URL bar, type:
```
&storeId="></select><img src=1 onerror=alert(1)>
```
[NOTE: I have used `"></select>` inside the payload because it is good practice, and also in many HTML contexts the `<img>` tag is NOT allowed inside the select tag, so we need to get out of any attribute and select tag first, then execute the payload. It is given in the official lab solution. But you can also use `&storeId="></select><script>alert(1)</script>`.]
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/7f49ea38-d754-4222-a0e9-eef5d0cdea8b" />

4. You will see the browser's simple message dialog box with the message `1` and an `OK` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/48efaead-944d-4801-8d30-16745ceccb87" />

5. Your lab will be marked complete.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/6e86a8f1-0fe5-44ee-8e65-8c97bcd7c924" />

---

## The Vulnerability
The main vulnerability here is that the source (`window.location.search`) extracts the user-supplied input (inside the `storeId`) directly from the URL without validation or encoding. And the sink (`document.write`) writes the user-supplied input(after `storeId`) directly in the HTML body, creating a dropdown option inside the select tag.

When you simply pass `<script>alert(1)</script>` after `&storeId=`, because the parser explicitly allows an `<script>` as valid content inside a `<select>` element, the parser switches into script-execution mode and executes the `alert(1)` and gets back to text mode after executing the script. 

But if you pass `<img src=1 onerror=alert(1)>` after `&storeId=`, your browser's HTML parser will encounter an error while parsing the `<img>` tag inside the `<select>` because it is NOT allowed in it, but then it will try to recover from that error by emitting a fake `</select>` tag to get out of the `<select>` tag and execute the `<img src=1 onerror=alert(1)>` script.

So, I recommend adding`"></select>` before the actual payload to get your script to work in all contexts. `"` to get out of the current attribute and `>` to get out of the current tag, then `</select>` to get out of the current select element and then execute the payload.

---

## What Defenders Can Do (Mitigations)
1. Avoid using `document.write`; instead, use safe DOM manipulation methods (like `createElement`, `.textContent` & `.value`) that treat the payload strictly as strings.
2. Implement a strict allowlist(like `["London","Milen","New York"]`) for the value passed inside the `storeId` and if the passed value is not in the list simply ignore or reject that value and fall back to the default store IDs.
3. Implement a strict `Content-Security-Policy` like:
```
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self';
```
It won't fix the underlying DOM XSS bug but limits what an attacker can do.

---
