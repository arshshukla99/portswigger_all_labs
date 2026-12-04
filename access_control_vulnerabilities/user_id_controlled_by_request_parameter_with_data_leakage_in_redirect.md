# User ID controlled by request parameter with data leakage in redirect

## Lab Description
In this lab, there is an access control vulnerability. When a user tries to gain unauthorised access to anything, it is redirected by the sensitive information gets leaked in the redirect response. Our goal is to leverage this vulnerability to get the `API Key` of user carlos. Our credentials are `wiener:peter`.

---

## MY First Move
When I first read the description of this lab, I immediately got one clear thing in my mind that is to observe the response of each page to get the sensitive information which I need i.e. user `carlos's API Key`. So, I logged into my account using the `wiener:peter` credentials and started observing the response of each page in `Burp Suite`. 

---

## What and How it Worked for Me
When I logged into my account, I immediately saw that in the Request URL for this page there is an `id` parameter, which is `?id=wiener`. This confirms to me that the page's entire information might be dependent on this parameter, and maybe by tampering with it I can get close to what my goal is in this lab. So, I have changed the parameter in my browser to `?id=carlos` because I want to get the `API Key` of `carlos's` account. When I hit Enter, I immediately got hit by a redirect response from the website, which redirected me to the login page again. As I was doing this, my `Burp Suite` was capturing this request in the background, so I thought I'd have a look at the response, as the lab name specifically mentions `data leakage in redirect`.

When I saw the response, it was a 302 response, but the response body contains the complete information about `carlos's my-account` page, including his `API Key`.


---

## Entire Pipeline and Solution
1. Log in to the website using `wiener:peter` credentials.
2. Open your `Burp Suite` and set it up to capture your `HTTP History` or `Intercept` your request.
3. Now, on the Lab's website, you will see a URL at the Top in the address bar, which has `?id=wiener`.
4. Change the parameter to `?id=carlos` and hit Enter.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/f8ad692e-c816-44f9-81a3-e31231043c90" />

5. You will be redirected to the `/login` page.
6. When you open the `HTTP History`, you will see that 3 responses were captured recently. One is `/my-account?id=carlos`, `/login` and then the normal `/academyLabheader`.
7. Open the `/my-account?id=carlos` request, and you will see that the request has `302` with `Location: /login`, but still the response contains the data of `carlos's account`. 
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/279a9391-f60a-4e94-9eac-02aea02e0d9d" />

8. Now go through that response and extract the `API Key` of user `carlos` and submit using the `Submit Solution` button at the top.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/65bca5ba-9c5d-4094-8f14-39d48820f35e" />

---

## Actual Vulnerability in this Lab
In a properly coded application, further execution of the code is prohibited when the application sets a redirect. In this lab, the backend code itself is vulnerable: when the application triggers the `302 redirect` when it encounters an unauthorised access, the developer forgot to stop the further execution of the script. Because of that, after setting `Location: /login`, the script went ahead, fetched the `API key` and other profile content, and wrote it into the HTML body of that `302` response just like a normal `200` request. And because, for a `302` response, the browser ignores the response body and jumps straight to the `Location` URL and fires a second request immediately, that's why the normal user with the browser will not be able to see the body of that `302` response.

But with `Burp Suite`, it acts as a proxy to that request and lets us read the content of that request.


## What Developers can do (Mitigations)
1. Use `exit()` after setting a `302 redirect` response.
2. Instead of relying on user-controlled parameters like `?id=carlos`, fetch data directly from the server-side authenticated user's session (like `$_SESSION['user_id']`).
3. Set a deny-by-default access control; return `403 Forbidden` or `404 Not Found` when an authorised access is detected without touching the user's data.

---
