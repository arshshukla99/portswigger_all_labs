# User ID controlled by request parameter with password disclosure

## Lab Description
This lab has a user account page that contains the current user's existing password prefilled with a masked input. Our goal is to retrieve the password of the administrator account and then delete the user carlos.

---

## My First Move & What worked

When I first saw this lab, I had no idea how the password can be disclosed on the account page itself, but when I got logged in with `wiener:peter` credentials. I saw that there are two input fields: one is for updating email and the other is for updating the current account password itself. But I saw that the `Update Password` input field has some prefilled input, which strangely has the same 5-character length as my current password: `peter`. So, I immediately thought to have a look inside the HTML body in `DevTools` of this page, and I found that the password for the current user's existing account is in plain text inside the HTML Body of this page.

From this I get to know that the website uses the current user's existing password as a prefilled masked value inside the `Update Password` input field.

Then, I thought to change the `id` parameter in the URL as the lab name says `User ID controlled by request parameter...`. When I changed the `id` parameter from `?id=wiener` to `?id=administrator`, I landed on the `administrator` user account page which has the same prefilled value inside the masked password input field. So, I did the same thing again, opened `DevTools` and inspected the HTML Body of this page and got the `administrator's password`.

---

## Entire Pipeline and Solution

### Solution 1:

1. Log in using `wiener:peter` on the lab's website.
<img width="1366" height="736" alt="Screenshot 2026-12-07 093148" src="https://github.com/user-attachments/assets/1fe88aa7-70c6-4f2f-b787-a333678c1d97" />

2. Change the `id` parameter in the URL from `?id=wiener` to `?id=administrator` and Hit Enter. 
<img width="1366" height="736" alt="Screenshot 2026-12-07 093202" src="https://github.com/user-attachments/assets/5f881f3d-35c2-4b51-92ed-a41f4ece9128" />
<img width="1366" height="736" alt="Screenshot 2026-12-07 093211" src="https://github.com/user-attachments/assets/25b967da-3117-4042-82aa-1864f39f6991" />

This server accepts our supplied parameter and displays the `administrator`'s account data; this vulnerability is called IDOR (Insecure Direct Object Reference).

3. Open `Devtools` using `F12` or `Fn + F12` and inspect the input fields HTML response Body.
4. You will see the password for the `administrator` account in the `value = "tt3n6valoii3u4p3aikk"` [your password can be different].
<img width="1365" height="729" alt="Screenshot 2026-12-07 093238" src="https://github.com/user-attachments/assets/e29015d4-e651-4094-ac32-8c20763728dd" />

5. Now log in to the `administrator` account using this password and delete the user `carlos`. Hence, we successfully performed `Vertical Privilege Escalation` using `IDOR` and deleted the user `carlos`.

### Solution 2:

1. Open your `Burp Suite` and set it up to capture the HTTP requests from your Current Browser.
2. Log in using `wiener:peter` on the lab's website.
<img width="1366" height="736" alt="Screenshot 2026-12-07 093148" src="https://github.com/user-attachments/assets/a80dc667-0334-476f-b0ff-18195aa30af8" />

2. Now Open `HTTP Proxy` in the `Proxy` section and find your recent HTTP Request that display current logged in user's existing information.
<img width="1366" height="736" alt="Screenshot 2026-12-07 100902" src="https://github.com/user-attachments/assets/ce27cb3c-db83-4c77-9a6e-e3260512efb5" />

3. Right click on that request and click `Send to Repeater` option and go to `Repeater` tab.
5. Now, in the first line of the HTTP Request, change the `id` parameter from `?id=wiener` to `?id=administrator` and click `Send`.
6. You will see a `Response` of the request you send. Scroll down to a few lines above from the bottom of the Response and you will find the `administrator` account password written in plain text in the response inside `value=tt3n6valoii3u4p3aikk`. [Your Password value can be different].
<img width="1366" height="736" alt="Screenshot 2026-12-07 093445" src="https://github.com/user-attachments/assets/2a74a33a-abe6-4952-84cf-06c2429e2b4e" />

---

## The Vulnerability
There are two major vulnerabilities that enable us to perform `Vertical Privilege Escalation` using `IDOR (Insecure Direct Object Reference)`:

1. When the page renders, the server retrieves the user's existing password and embeds it into the HTML reponse page as the prefilled masked value inside the `Update Password` input field which has `type="password"`. Meanwhile, the browser hides the password using dots and asterisks, but the password still exists in `Plain Text` inside the HTML Response Body.

2. The website uses the `id` parameter and trusts client-supplied input to determine which user's account page to display without any authentication and authorisation check, rather than verifying the identity of the currently authenticated user using its session token.

---

## What Developers can do (Mitigations)

1. The Backend Server should never rely on a client-controllable parameter to display a user's account information. The server should always verify the identity & permissions of the current authenticated user using the user's session token.
2. The website should never use the `id` parameter to display the user's account information. Always use the session token to display the current authenticated user's account information on the `server-side`.
3. The Website should never send Existing passwords or Hashes back to the HTML forms. The forms should always render empty input fields and require the user to manually enter their password to get authorised to make changes.

---


---
