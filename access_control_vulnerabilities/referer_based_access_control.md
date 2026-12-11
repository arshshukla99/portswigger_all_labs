# Referer Based Access Control

## Lab Description
This lab has flawed access control that controls access using the Referer header. We need to familiarize ourselves with how the admin panel implements access control and find the vulnerable part by logging in using the credentials `administrator:admin`. Then, we need to log in to the `wiener` account using the credentials `wiener:peter` and leverage this vulnerability to exploit the flawed access control to promote ourselves to administrator.

---

## MY First Move & What Worked
When I came across this lab, I had a rough idea about how referrer-based access control works, but by the end of this lab, I understood this concept very well. So, I went straight to the `my-account` page log in to `administrator` account using `administrator:admin` credentials given in the lab. I clicked on `Admin panel` and, again, similar to previous labs, I encountered two buttons: `Upgrade user` & `Downgrade user` with the option to select users.

Then, I opened my `Burp Suite` and set it up to capture my browser's HTTP requests in the background. I then clicked on `Upgrade user` by selecting the `carlos (NORMAL)` option, and the option changed to `carlos (ADMIN)`. Then I went straight to `Proxy` -> `HTTP history` in Burp and tried to find the most recent request from the lab's website, and I found two `GET` requests from the lab's website: `/admin` and `/admin-roles?username=carlos&action=upgrade`. The `/admin-roles` endpoint got my attention due to its parameters. When I checked that endpoint request, I found a `Referer` header in the last third line of the request, which is like:

```
Referer: https://<random-string>.web-security-academy.net/admin

```
I then sent that request to `Repeater` for further testing. At this time, I decided to take a look at how the access control is implemented using this header. I then logged out of the `administrator` account and logged in to the `wiener` account using the credentials `wiener:peter`. Then I reviewed my recent `/my-account?id=wiener` request in `HTTP history` and copied my `Session` cookie. I then went to `Repeater` and replaced the `Session` of `administrator` with mine, and I removed the whole `Referer` header to check if it says `Unauthorized` or something. When I clicked `Send`, I got the response exactly as I expected: "`Unauthorized`". And when I put the `Referer` header back, I got a `302 Found` response like this:

```
HTTP/2 302 Found
Location: /admin
X-Frame-Options: SAMEORIGIN
Content-Length: 0

```
And also, when I have changed the `Referer` header's last endpoint from `/admin` to `/my-account` or anything else, no matter what I set, I had encountered "`Unauthorized`" anyways.

This very clearly tells me that the backend access controls are entirely based on the `Referer` header and also to see if the request came from specific endpoint `/admin` then only it approves the request otherwise reject it entirely.

---

## Entire Pipeline & Solution
1. Log in to the `administrator` account using `administrator:admin` credentials.
<img width="1366" height="736" alt="Screenshot 2026-12-11 111340" src="https://github.com/user-attachments/assets/bf97f5d8-080c-4b2a-922b-8e21b4f07c42" />

2. Open `Burp Suite` and set it up to capture requests in the background.
3. Click on `Admin panel` in the top right corner of the website.
4. You will see two options: `Upgrade user` or `Downgrade user`. Click on `Upgrade user`.
<img width="1366" height="736" alt="Screenshot 2026-12-11 111347" src="https://github.com/user-attachments/assets/d715561b-bb82-4094-84b5-5ac2d2c8f77e" />

5. Now, open `Burp Suite` and in `Proxy` -> `HTTP history`, find your recent HTTP request.
<img width="1366" height="736" alt="Screenshot 2026-12-11 111603" src="https://github.com/user-attachments/assets/d2d9c819-9857-422e-831c-b430b2b51260" />

6. You will see a `/admin-roles?username=carlos&action=upgrade` request line path. Right-click on that request and click `Send to Repeater`.
<img width="1366" height="736" alt="Screenshot 2026-12-11 111617" src="https://github.com/user-attachments/assets/5f320d6c-258a-4e8b-925e-c458d51b394e" />

7. Log in to the `wiener` account using the credentials `wiener:peter`.
<img width="1366" height="736" alt="Screenshot 2026-12-11 111654" src="https://github.com/user-attachments/assets/257127d4-fa64-4897-88c8-5c34a03bcc6a" />

8. Now, go back to `HTTP history` and find your `/my-account?id=winener` request and copy your `Session` cookie from it.
<img width="1366" height="736" alt="Screenshot 2026-12-11 111709" src="https://github.com/user-attachments/assets/cc546b6b-39a0-4ce0-acc5-5d6924c2add5" />

9. Come back to `Repeater` and, in your `/admin-roles?username=carlos&action=upgrade` request, swap the existing session cookie with the session cookie you copied.
10. Change the username in the request line path parameter from `carlos` to `wiener`; the path looks like this: `admin-roles?username=wiener&action=upgrade`.
<img width="1366" height="736" alt="Screenshot 2026-12-11 111744" src="https://github.com/user-attachments/assets/784f369e-33f4-44aa-8fe2-0a44041752a3" />

11. And click `Send`. You will receive a `302 Found` response, and your lab will be completed.
<img width="1366" height="736" alt="Screenshot 2026-12-11 111754" src="https://github.com/user-attachments/assets/ebbdca34-c74d-466b-80bc-496a7eb537f0" />
<img width="1366" height="736" alt="Screenshot 2026-12-11 111803" src="https://github.com/user-attachments/assets/906e3edc-07d0-4866-92b3-2304008eb6cc" />

---

## The Vulnerability
The main vulnerability here is that the access control middleware is prioritizing a specific endpoint and implements access control based on the `Referer` header. The middleware here accepts the header as proof of authorization without checking whether the request came from a legitimate authorized user.

It also overlooks the fact that the `Referer` header is entirely controlled by the client side and can be forged and replayed using intercepting proxies like `Burp Suite`.

---

## What Developers can Have (Mitigations)
1. Never rely on client-side headers like `Referer`, `X-Forwarded-For`, `Origin` for implementing access control.
2. Always check the user's authorization and authentication using the user's session cookie stored on the server-side before implementing the request.
3. Instead of prioritizing specific privileged endpoints, implement access control for a centralized endpoint.
4. Configure servers to deny the request by default until the authorised user makes a request.
5. Implement an Anti-CSRF token with the `SameSite=strict` or `SameSite=Lax` session cookie rather than enforcing access control from the `Referer` header.

---
