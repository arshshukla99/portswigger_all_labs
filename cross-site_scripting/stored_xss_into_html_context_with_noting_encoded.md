# Stored XSS into html context with nothing encoded

## Lab Description
This lab contains a cross-site scripting vulnerability in the comment functionality. To solve this lab, we need to submit a payload in the comment section and trigger the `alert()` function.

---

## My Approach
Before getting my hands on this lab, I learned what `Stored XSS` means and where I can find vulnerabilities of this type of XSS. It turns out I can find such vulnerabilities in the part of a website where it stores the user's input. So, when I first came across this lab, I saw no search option, as the previous lab had. Instead, when I opened one of the suggested blog posts, I saw a comment functionality, as stated in the lab's description. So, I tried the same type of payload I used in the previous lab: `Reflected XSS into HTML context without any encoding`. I type `<script>alert("hello")</script>` in the comment filled out other field with gibberish inputs because why to give original details :). After posting that comment, the browser's dialog box appeared, and my lab was completed.

---

## Entire Pipeline & Solution
1. Open the lab's website by clicking the `ACCESS THE LAB` button.
2. Open one of the suggested blog posts.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/a3177a4a-e389-4819-ac95-34987d1afe1d" />

3. Scroll down, and in the comment section, type your script  to execute the `alert()` function:
```
<script>alert()</script>
```
[NOTE: You can write anything inside the `alert()` function. It will execute anyway. Even if you leave it blank.]

4. Fill out the other fields for posting that comment (you can type anything in it; just include `@` in the Gmail field and `http://` in the website field without your input).
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/b2836206-b249-4cee-9d5c-e44f178b1cd5" />

5. After posting, you will see a `Thank you for your comment` message with the banner above that says `Congratulations! you solved this lab!` and your lab will be marked completed. But if you want to check if your payload worked or not. Click on the `<Back to Blog` Button.

<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/e0c93621-93fd-4424-a57c-a29aa1cc7a71" />

You will see a pop-up on the screen because the browser displays a simple dialog box with a message and an `OK` button. This tells you your payload actually worked.

<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/2312bf62-c9a0-4c10-b1ad-6b0e26cd7207" />

---

## The Vulnerability
The main vulnerability here is that the website stores the user's comment directly inside the database without any type of sanitization or encoding. So, when the user opens that particular blog post, the database retrieves all the comments on that post into the HTML body, including your malicious script verbatim (word-for-word).

As the victim's browser parses the HTML response from top to bottom. It reads that `<script>` tag, which can be inside a `<p>` tag or `<div>` tag; the parser transitions out of text mode and executes the malicious script we injected, and after it encounters the `</script>` tag, it again transitions to normal text mode and continues reading the comments below it.

---

## What Developers Can Do (Mitigations)
1. Store the raw text in the database for the comments and HTML-encode the comments that are rendered out of the database into an HTML body (Because storing encoded text inside the database can have a chance to get double-encoded when rendered into an HTML body).
2. Pass the comments through a well-maintained HTML Sanitizer (such as DOMPurify on the frontend or bleach on the backend) using a strict allowlist of safe characters, tags, and attributes.
3. Implement a strict `Content-Security-Policy` inside the HTTP Response so that even if any payload escapes the previous checks, it still cannot execute.

---
