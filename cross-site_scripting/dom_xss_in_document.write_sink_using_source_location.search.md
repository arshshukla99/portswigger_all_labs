# DOM XSS in `document.write` sink using source `location.search`

## Lab Description
In this lab, there is a DOM-based cross-site scripting vulnerability in the search query functionality in that there is a `document.write` function that takes the search query directly from `location.search` and places it directly into an `<img>` tag. Our goal is to leverage this vulnerability and execute the `alert` function.

---

## My Approach
When I first came across this lab, I first decided to view the source code of this lab after searching for normal string. To do so, I typed `hello` in the search bar and inspected the HTML response body of this website. I saw there is a inline Javascript that has a function named `trackSearch` which takes the `query`; then there is a `document.write` function which writes the `query` directly to a `<img>` tag which has the URL of the search results page. 
And for the search query, the script uses `window.location.search` to get the query parameters from the URL and extract the value of the `search` parameter using `URLSearchParams`; the JavaScript looks like this:

```
<script>
  function trachSearch(query) {
    document.write('<img src="/resources/images/tracker.gif?searchTerms='+query+'">');
  }
  var query = (new URLSearchParams(window.location.search).get('search'));
  if (query) {
  trackSearch(query);
  }
</script>
```

So, I first tested if there is any type of encoding that is happening inside the backend, so I inputted `<script>alert(1)</script>` and it turns out that my inputted query is directly reflected inside the `<img>` without any type of encoding. So, after that, I tried to get out of the `<img>` tag by inputting `">` and it also worked! So, after all these tests, I have a clear path on what to try next, so I inputted `"><script>alert(1)</script>` to try to call the `alert` function by creating another `<script>` tag after getting out of the `<img>` tag. And it worked indeed!

---

## Entire Pipeline and Solution
1. Open the lab's website by clicking the `ACCESS THE LAB` button.
<img width="1366" height="736" alt="Screenshot 2026-12-15 171150" src="https://github.com/user-attachments/assets/393d5474-2614-434f-bb31-d10532983edd" />

2. Type:

```
">script>alert(1)</script>
```
OR
```
"><svg onload=alert(1)>
```
3. You will see the browser's simple message dialog box with an `OK` button.
<img width="1366" height="736" alt="Screenshot 2026-12-15 171313" src="https://github.com/user-attachments/assets/4148068b-ccd3-43ae-a958-e2dd09d94d00" />

4. Your lab is marked as completed.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/f7c35fd7-0208-43f3-81b2-a3fa31e2a48e" />

---

## The Vulnerability
The main vulnerability here is that the search `query` is appended directly to the `src` attribute of the `<img>` tag inside the `document.write` function without any type of sanitization or encoding/escaping characters like double quotes (`"`)  and angle brackets (`<>`).

So, when any user types `"><svg onload=alert(1)>`, the parser interprets the first double quote(`"`) as the end of the `src` attribute and the second angle bracket(`>`) as the end of the `<img>` tag; after that, the parser executes everything as a brand new HTML element and executes the `<svg onload=alert(1)>` payload.

---

## What Defenders Can Do (Mitigations)
1. Instead of appending the string directly inside `<img>` tag, use DOM APIs like `createElement` and `setAttribute`, and use `encodeURIComponent` while adding the user's query so that double quotes (`"`) & angle brackets (`<>`) cannot break out of the tag.
2. Use proper HTML encoding to encode all dangerous characters like `"`, `'`, `<`, `>`, etc.
3. Implement defense-in-depth using the `Content-Security-Policy` header in the HTML response.

---
