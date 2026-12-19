# Stored XSS into anchor href attribute with double quotes HTML-encoded

## Lab Description
This lab contains a cross-site scripting vulnerability in the comment section functionality. Our goal is to submit a comment that invokes the `alert()` function when the author's name is clicked.

---

## My Approach
When I first came across this lab, since this lab contains a stored XSS, I first went straight to the comments functionality and tried posting a comment with normal comments to check where my comment details are going after I post it. Since the lab is named `Stored XSS into anchor href`, I specifically paid attention to this `href` attribute. When I first posted a random alphanumeric string in the comment without using safe schemes like `http://` or `https://`, I found that the application is not checking whether the hould contains safe protocols or not. Also, since the double quotes (`"`) are HTML-encoded, I cannot get out of the `href` attribute either. Therefore, I decided to use the JavaScript URI scheme and input `javascript:alert(1)`, and it worked.

---

## Entire Pipeline & Solution
1. Go to the lab's website by clicking the `ACCESS THE LAB` button.
2. Open any post on the recommendations and scroll down to the comment functionality
3. Type random alphanumeric characters in all the comment fields EXCEPT the `Website` field like this:
4. In the `Website` field, type:

```
javscript:alert(1)
```

5. Post that comment and your lab will be marked complete.
---

## The Vulnerability
The main vulnerability here is that the application does not validate the user-inputted URL with the safe schemes like `http://` & `https://`; it allows the user to submit native pseudo-protocols like `javascript:` and deliver the payload like `javascript:alert(1)`. 

So, the browser parses the `href` attribute normally, reading it as `javascript:alert(1)`. When the user clicks on the author name, instead of opening a new webpage, the browser passes everything after the `javascript:` to the JavaScript engine, which executes the `alert(1)` payload or any of the payloads that are passed to it. 

---

## What Developers can do (Mitigations)
1. Validate the URL with safe schemes like `http://` and `https://` before storing or rendering the link supplied by the user.
2. HTML-encode every dangerous character like `"`, `'`, `<`, `>` and `&` into `&quot;`, `&#x27;`, `&lt;`, `&gt;`, `&amp;`.
3. Implement a strict `Content-Security-Policy` header in the HTTP response of the website with `script-src 'self'`.

