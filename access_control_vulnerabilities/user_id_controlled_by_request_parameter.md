# User ID controlled by request parameter

## Lab Description
In this lab, there is a horizontal privilege escalation vulnerability on the user account page; we need to leverage this vulnerability to access Carlos's account page and submit the API key assigned to him.

---

## My First Move
When I first accessed the lab as written in the description, I logged in with the given `wiener:peter` credentials and tried to find the parameter that handles what information should be displayed to the logged-in user. As per the name of this lab, `user id controlled by request parameter`, I thought I should search for some `id` parameter. And then I saw that the `id` is itself in the URL of the website, written as `<parent-url>/my-account?id=wiener`. After that, I tried changing the `id` parameter from `wiener` to `carlos` and hit enter. That worked, and I got access to the account page of Carlos on my first try. 

---

## The Vulnerability & Solution
1. Click on `My Account` in the top right corner of the lab's website. Log in with the given `wiener:peter` credentials.
2. You will be logged into the `wiener` account and will see the `API Key` of `wiener`. Then see the URL of the website in the search bar, and you will see `?id=wiener` parameter.

<img width="1366" height="736" alt="Screenshot 2026-11-29 112916" src="https://github.com/user-attachments/assets/4d4b7994-4039-428f-afcc-88c4338c1bf9" />

3. Try changing that parameter to `?id=carlos` and hit Enter.

<img width="1366" height="736" alt="Screenshot 2026-11-29 112932" src="https://github.com/user-attachments/assets/11bf148f-93d4-4b48-9500-0d68b98c7cfe" />

4. You will be shown Carlos's account information.

<img width="1366" height="736" alt="Screenshot 2026-11-29 112943" src="https://github.com/user-attachments/assets/78f2fc88-6413-49b5-b670-02127a522c8d" />

This means that the `my-account` page's entire information shown to the user is dependent on this `id` parameter, and it blindly trusts the user-supplied parameter. The website doesn't have any Authorisation check for any user, which means the website doesn't verify if any user is displayed with information they don't have access to.

5. Now, copy the API Key of carlos account and click on the `Submit Solution` button at the top and submit the API key.

<img width="1366" height="736" alt="Screenshot 2026-11-29 112954" src="https://github.com/user-attachments/assets/89b71089-f947-4cab-8e50-7a85a3ff5014" />

6. You will complete the lab.

<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/ded549d0-311f-4bbc-97de-13a325b40dcc" />

---

## What Defenders Can Do (Mitigations)
1. The Most Effective way to mitigate this type of vulnerability is to never use the `id` parameter. The `my-account` page should be strictly for logged-in users only.
2. But if the parameter is required, the Website should never accept client-supplied parameters and should always check the `sessionId` parameter against the client-supplied parameter and deny by default if it doesn't match.
3. Another way for Step 2: Use the randomly generated UUIDv4 instead of a plaintext username, which is harder to guess for anyone.

---
