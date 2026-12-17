# DOM XSS in jQuery anchor `href` attribute sink using `location.search` source

## Lab Description
This lab contains the DOM-based cross-site scripting vulnerability on the submit feedback page. It uses the jQuery library's `$` selector function to find the anchor element and change the `href` attribute using the data from `location.search`. Our goal is to make the `Back` button link to alert `document.cookie`

---

## My Approach
Before solving this lab, I first reviewed what jQuery is, then I tried solving this lab. When I came across this lab, I opened `DevTools` and inspected the HTML content of the `Submit Feedback` page. There, I found a `<script>` tag after the `<form>` and `<div>` HTML markup. It uses `$` (jQuery) to execute a function that takes all the parameters after `/feedback`, extracts the `returnPath` parameter using `URLSearchParams`, and sets it directly in the `href` attribute of the anchor tag with id `#backLink`.

After seeing the `href`sink here and the path put directly into it from the `returnPath` parameter without any sanitization, I knew that the common `<script>` tag payload would not work here but if I, the browser will treat it as a URL string rather than raw HTML markup. So, I used the JavaScript URI scheme here in the URL of the website; I typed `javascript:alert()` first to check if it works, and it did. So, next I typed `javascript:(alert(document.cookie)` and then a dialog box appeared blank. I don't know why, but my lab got completed.

---

## Entire pipeline & Solution
1. Open the lab's website by clicking the `ACCESS THE LAB` button.
2. Click on the `Submit Feedback` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/d4aa3f21-6e70-4b07-919a-1f49233252ab" />

3. Type this payload in the URL after removing the default `/` path from the `returnPath` parameter:
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/6805e494-976d-40ba-8c10-e6a7bd561fe0" />


```
javascript:alert(document.cookie)
```

4. You will be displayed with the browser's simple message dialog box with an `OK` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/8b118b76-c309-4768-997b-43869acd8906" />

5. Your lab will be marked complete.
---

## The Vulnerability
The main vulnerability here is that the developer used the user-controlled parameters to directly update the `href` attribute of the anchor tag using a jQuery selector function. 

Here, the Source (`location.search`) reads the query parameter from the URL bar and extracts `returnPath` using `URLSearchParams`. The Sink (`href` attribute of the anchor (`<a>`) tag) is updated by the jQuery selector function using whatever value is supplied in the URL parameter.

---

## What Defenders Can Do (Mitigations)
1. Before passing the `returnPath` to the `href` attribute, parse it and enforce an allowlist of safe schemes only (such as `http:` & `https:`) or restrict it entirely to relative paths on the same origin.
2. Implement a strict `Content-Security-Policy` header with `script-src 'self'`. A CSP header in the HTTP response blocks the unwanted script execution entirely.

---
