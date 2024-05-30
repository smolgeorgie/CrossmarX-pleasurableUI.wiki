# Introduction

This is about knowing the basics, as defining a function and the use of `sum` and `multiply`

## Sum

This code you wrote for your JS Fundamentals course defines a function named sum that should add two numbers.
In JavaScript, the concept of `Sum` itself isn't a built-in function like Math.abs() or String.toUpperCase(). However, it represents the common operation of adding numbers together.

**Here's how you can achieve summation in JavaScript:**

Using the + operator: This is the most straightforward way. You can simply add two or more numbers using the + symbol. For example:
```jss
let sum = 10 + 20;
console.log(sum); // Output: 30
```

![opera_wmfZDpbNkC](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/081c5c7f-0b89-4750-ae2b-47f28f736acc)

## Multiply

The code defines a function called `multiply` that should multiply two numbers. This is why we use a var to define the a and b, and the multiply it in the return.

**It can help with:**

**Scaling Values:** When you need to find a product (repeated addition), use multiplication. This applies to things like calculating areas (length x width), finding volumes (length x width x height), or applying discounts (percentage * original price). Example:

```js
// Area of a rectangle (5m * 3m)
let area = 5 * 3;

// Discount applied (10% * $100)
let discount = 0.1 * 100;
```

![ePpgspsys1](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/914d718f-c697-4a2d-b0af-7003d9295671)

# Lesson 1 String Length

This code chapter is part of a JS Fundamentals course where you're learning how to define functions that take input, process it, and return a value. In this specific case, the function counts the number. 

## String Length count

The code defines a function called _getCharCount_ that takes a string as input and returns the number of characters in the string. For instance, if you call the function with the string "Sam", it should return 3 (because "Sam" has 3 characters). Example:

Imagine you're working on a social media app and have a character limit for posts, say 250 characters. You'd want to display the remaining characters available to the user as they type. Here's how getCharCount can be used:

```js
function getCharCount(str) {
  return str.length;
}

const maxCharacters = 250;
let userInput = "";

const charCountElement = document.getElementById("char-count");
etc
```

![opera_mJB1SZCKT3](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/888f032a-5a82-47d7-86c3-b19fc1985434)

## Lower and Uppercase 

The script converts text to lowercase using the `toLowerCase()` method and uppcase using the `toUpperCase()` method. This method is commonly used in JavaScript to make text lowercase, regardless of how it was originally written. This is something that is already implemented in the code and you can always use. It has a function already. 

**Here's why it's useful:**

* Ensuring Consistent Input:  By converting text to lowercase, you can ensure that comparisons and searches work as expected, regardless of the capitalization of the input. For instance, if you search for "apple" but someone typed "APPLE", converting both to lowercase makes sure they match.

* Matching User Input:  Many web forms are case-insensitive when it comes to user input. Lowercasing user input makes it easier to validate and process the data without worrying about capitalization variations.

![opera_BugcNaWpUc](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/32ff8664-e04a-4f19-a64c-9d5a99cff5cc)

![opera_5WHYLbJN84](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/5911131b-83cb-402c-980b-0579bf5f499e)




