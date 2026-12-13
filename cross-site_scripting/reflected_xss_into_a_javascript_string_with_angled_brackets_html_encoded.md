# Reflected XSS into a JavaScript string with angle brackets HTML encoded

---

## Lab Description
In this lab, there is a cross-site scripting vulnerability in the search query tracking functionality where angle brackets are encoded. Also, the reflection occurs inside a JavaScript string. To solve this lab, our goals is to exploit this vulnerability which break out of the JavaScript string and calls the `alert()` function.

---
## My Approach
When I first came across this lab, I knew where to look first when there is a reflected XSS vulnerability lab. To do so, I first opened the source code of the lab. I search for a normal word first to have a look how the website is treating my input and where it exists inside the HTML body of the website. I searched for a word like `security` first and searched. Then, in the source code, I found one `<script>` tag in which a variable was declared as `var searchTerms`, and my input was assigned as `var searchTerms = 'security';`.

Then I searched for `</script>` to see if I could close the `<script>` from their search query. It turns out my input was HTML-encoded, and my angle brackets `<`&`>` were encoded to `&lt;`&`&gt;`, respectively. Then I decided to not to use angle brackets and tried more different payloads like `'alert()`, `'alert()'`, `';onmouseover=alert()`, `';alert();'`, etc. But nothing seems to work. After trying different payloads for about 15 minutes, I came to one command that worked for me, which is:
```
;alert();//
```

### Disclaimer:
It worked for this lab because there is a single-line statement used while reflecting the input into a string. But for standard practice, which works for many labs that have multi-line function calls, I recommend using this query: 
```
'-alert()-'
```

---

## Entire Pipeline & Solution
1. Go to the lab's website by clicking the `ACCESS THE LAB` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/c4a693bf-245a-4391-857c-7f7238c140c4" />

2. In the search bar, type the following command:
```
'-alert()-'
```
OR you can also use 

```
';alert();//
```
OR
```
';onclick=alert();//
```
OR

```
';onmouseover=alert();//
```
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/4086c8a7-eb71-4a4b-a16c-8c3351b81b1b" />

3. Click `search`.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/175b8059-b026-4d8f-9de2-5adde9b09a70" />

4. You will be displayed with the browsers simple dialog box with the empty message and an `OK` button.
<img width="1366" height="736" alt="image" src="https://github.com/user-attachments/assets/37282167-6dc8-48b9-82fb-22ce951e31a1" />

---

## The Vulnerability
The main vulnerability in this lab is that the developer implements HTML encoding only for angle brackets like `<`&`>` but forgot to implement it for other special characters like `'`, `()`, `;`, etc. So, because the user input is directly reflected into the string, it opens the door to many XSS possibilities. Using commands like:
```
'-alert()-'
```
In this command:
1. The initial single quote `'` ends the string with an empty value as `''`.
2. The leading hyphen '-' acts as a unary negation, forcing the parser to evaluate the right-hand operand, which is `alert()`, and execute `alert()`.
3. The `alert()` function returns `undefined` in JavaScript, and `''` has `0`, so it evaluates to `0-undefined`, which is `NaN` in JavaScript.
4. Then, the trailing hyphen `-` with the `'` single quote evaluates to the final operation as `NaN-0`.
5. After that, it evaluates to the final result, which is `NaN` again.

```
;alert();//
```
In this command:
1. The `'` closes the initial template single quote.
2. `;` completes the command and makes the parser ready to execute another command.
3. Then `alert()` executes.
4. The second `;` completes this `alert()` command.
5. And lastly, `//` makes the last single quote `'`  which is added by the HTML template by default, a comment.

---

## What Defenders Can Do (Mitigations/Remediations)
1. Instead of normal HTML encoding, use JavaScript-specific encoding such as Unicode escaping instead of HTML encoding and convert all non-alphanumeric characters to the `\uXXXX` format, as it reduces the risk of string breakthrough.
2. Put the search-query parameters into a specific DOM or JSON endpoint and retrieve them using DOM APIs (such as `document.getElementById('meta-data').dataset.query`). This will never execute as code.
3. Implement a strict `Content-Security-Policy` (CSP) in your HTML Responses to block attacker-supplied script execution even when any malicious command escapes the past checks. Implement directives like `script-src` to prevent againt XSS effectively.

---
