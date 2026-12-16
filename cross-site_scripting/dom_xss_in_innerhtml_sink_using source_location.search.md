# DOM XSS in `innerHTML` sink using source `location.search`

## Lab Description
This lab contains a DOM cross-site scripting vulnerability in the blog search functionality. The functionality uses `innerHTML` to change the content inside the `<div>` element using `location.search`. Our goal is to exploit this functionality and execute the `alert` function.

---

## My Approach
When I first came across this lab, after reading the description and reading about `innerHTML`, I kind of knew how to solve this lab. When I read about `innerHTML`, I learned that it does not treat this input as plain text, so if anyone inside the search puts a malicious script, it is treated as a new HTML tag or function indeed. So, I first tried to input the classic payload, i.e., `<script>alert(1)</script>`, but it doesn't work. At this time, I got a little confused about why my script was not executing, so I checked the `HTML` body of the lab's website to see what was wrong, but I found nothing. So, I learned more about `innerHTML` and why it is not executing the script; then I got to know that modern browsers prevent the `<script>` tag from executing. So, I changed the payload to `<svg onload=alert(1)>`, and it worked.

---

## Entire Pipeline & Solution
1. Open the lab's website by clicking the `ACCESS THE LAB` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/67409e0e-97c6-4612-8aa8-c20e3c3e1802" />

2. Type any of the payloads:

```
<svg onload=alert(1)>
```
OR
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/12816b10-abe9-4362-974b-31539c7e50a6" />

Official Portswigger Solution:
```
<img src=1 onerror=alert(1)>
```

3. You will see the browser's simple message dialog box with an `OK` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/1272f42a-234e-4d0b-b8fd-1461c7acb979" />

4. Your lab will be marked completed.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/93ff095f-9ab3-401f-84ad-29bb07cb0b31" />


---

## The Vulnerability
The main vulnerability here is that the developer of the website uses `location.search` to directly take the unsanitized, user-controlled input `?search=<svg+onload%3Dalert%281%29>` (a source) and uses `URLSearchParams` to extract the exact input after URL decoding (i.e., `<svg onload=alert(1)>`) and puts it inside the `div` element using `innerHTML` (a sink). Because `innerHTML` does not treat the input as plain text, it embeds the malicious HTML markup inside the `div`, and when the parser while parsing encounters that HTML markup: `<svg onload=alert(1)>` it treats this markup as an `svg` and triggers `onload` and execute `alert(1)` function. 

---

## What Defenders Can Do (Mitigations)
1. Replace `innerHTML` with safe sinks like `textContent` and `innerText`, which render the input as plain text completely.
2. Always sanitize the user input if it needs to render user-controlled HTML/rich text; use `DOMPurify` to sanitize the user input using a strict allowlist. It removes risky element like `<script>`, `<svg>`, `<img>` if not in allowlist.
3. Enforce defense in depth; implement `Content-Security-Policy` in the HTTP response header of the website to prevent execution of any user-input malicious JavaScript.

