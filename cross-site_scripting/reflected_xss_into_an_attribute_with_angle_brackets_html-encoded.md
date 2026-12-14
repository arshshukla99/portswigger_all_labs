# Reflected XSS into an attribute with angle brackets HTML-encoded

## Lab Description
In this lab, there is a cross-site scripting vulnerability in the blog search functionality, and this functionality HTML-encodes the angle brackets. Our goal is to inject a malicious script by leveraging this functionality and call the `alert()` function.

---

## My Approach
When I first came across this lab, I didn't have a proper idea of how the lab's website is treating my input. So, I searched for a `<script>alert("hello")</script>` first, then opened the `Dev Console` to review the HTML body and get an idea of where the vulnerable code is. I know this script is not going to work in this lab, but I just want to get the overall idea.

When I opened the dev console, I saw there was a `value` attribute where my input goes. Also, my input query has angle brackets HTML-encoded, as stated in the lab description, and the whole attribute is written as: `value="<script>alert("hello")&lt; script&gt;"`. This tells me that the website encodes characters if you try to get out of the `value` attribute and specifically encodes the angle brackets `<` & `>` to `&lt;` & `&gt;`, but doesn't encode other characters like double quotes `"` and `/`. So, there is a possibility that I can get out of this attribute and execute the `alert` function. 

So, I decided to use `JavaScript` event handlers like `onmouseover` and input the payload `onmouseover="alert()"`. At this time, I thought it would work, but when I clicked the search button, nothing happened, so I again looked at the HTML body to see where I was going wrong, and it turns out the HTML template is turning my input into this: `"onmouseover="alert()""`. So, I included a double quote at the start to close the string first, then I removed the last double quote so that the template will close my function string itself, and I reconstructed my previous input into this: `"onmouseover="alert()`. And it worked.


---

## Entire Pipeline & Solution
1. Open the lab's website by clicking the `ACCESS THE LAB` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/dcaadcec-dc61-4bea-8df0-79e859599f11" />

2. Type:

```
"onmouseover="alert()
```
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/90021934-1ec0-4557-9c25-b894041edc2b" />

3. Click on `search`, and you will see a browser's simple message dialog box with a message and an `OK` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/2df8b525-5dbc-4e23-9623-e0f04551af07" />

4. Your lab will be marked completed.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/eae185d6-05a9-4035-8aaa-acdd6b6c111a" />


---

## The Vulnerability
The main vulnerability here is that the developer encoded the angle brackets `<` & `>` to `&lt;` & `&gt;`, respectively. But forgot to encode other characters like double quotes `"`, single quotes `'`, and backslashes `/`. Also, the `value` attribute in the `<input>` directly reflects the input inside it. So, using a single double quote `"` inside the input prematurely closes the `value` attribute, allowing the further attributes to be parsed inside the same `<input>` tag.

---

## What Defenders Can Do (Mitigations)
1. HTML-encode all significant characters like `&` to `&amp;`, `<` to `&lt;`, `>` to `&gt;`, `"` to `&quot` and `'` to `&#x27;` to prevent breaking out of HTML attributes.
2. Strip all unnecessary characters and restrict input to only expected character sets (like alphanumeric, spaces, and basic punctuation) by maintaining a strict allowlist of characters.
3. Implement defense in depth; use strict CSP by omitting `unsafe-inline` from `script-src`. So, modern browsers will automatically reject all inline JavaScript attempts for execution.

---
