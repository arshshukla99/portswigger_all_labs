# DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded

## Lab Description
In this lab, there is a DOM XSS vulnerability in the AngularJS expression within the search functionality. Our goal is to invoke the `alert()` function using an AngularJS expression.

---

## My Approach & Why I followed this
I had to learn AngularJS event handlers and the JavaScript `Function` constructor first. So that I could attempt this lab.
When I came across this lab, I first tried `{{7*7}}` in the search box, basically trying to check whether input is reflected directly inside the `ng-app` directive. The browser returns `0 search results for '49'`, which tells us our input is directly reflected inside the `ng-app` directive. But we cannot simply put `{{alert(1)}}` and expect the browser to execute it; it will NOT. Because AngularJS stops you from executing a function like this directly inside the double curly braces.

Instead, in JavaScript you can define a function like this:

```
function test() {
  console.log("Hello Dear");
  }
test()

let test = Function("console.log('Hello Dear')")();

```
Here, both will display `Hello Dear`, but the difference here is that the second function is created dynamically and runs immediately without needing to call the function because of the `()` at the end.

In JavaScript, almost everything is an object; there is a `.constructor` property for every object, which gives the reference to the constructor function that created the instance of an object (In short, gives you the blueprint). So, if you type:

```
"hello".constructor //gives you the String blueprint

[1,2,3].constructor //gives you an Array blueprint

// Similarly
function test() {
    console.log("Hello Dear");
}
console.log(test.constructor) // gives you the 'Function' blueprint

```
So, my payload that I used to execute the `alert(1)` function is:
```
{{$on.constructor('alert(1)')()}}
```

Here,
`{{}}` - denotes that it is an expression that AngularJS needs to execute.
`$on` - it is a built-in function inside `$scope`. We just needed a built-in function of AngularJS here that returns a `Function` blueprint.
`.constructor` - property of every object in JavaScript that returns what type of object it is.
`('alert(1)')` - alert function of JavaScript in parentheses because of the `Function('')` syntax. Here single-quotes because the double-quotes are HTML-encoded in this lab.
`()` - empty parentheses at the end, which tell the browser to run this created function immediately.

After running this payload, the browser will return `$on.constructor` -> `Function` blueprint for this making the payload -> `Function('alert(1)')()`. And because of the empty round braces `()` at the end. The `alert(1)` function is immediately called by the browser.

---

## Entire Pipeline & Solution
1. Access the lab using the `ACCESS THE LAB` button.
2. In the search bar, type:

```
{{$on.constructor('alert(1)')()}}
```
3. You will see the browser's simple message dialog box with an `OK` button.
4. Your lab will be marked complete.

---

## The Vulnerability


---

## What Defenders Can Do


---
