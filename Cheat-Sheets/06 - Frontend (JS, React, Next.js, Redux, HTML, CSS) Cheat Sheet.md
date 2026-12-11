# ⚡ Frontend (JS, React, Next.js, Redux, HTML, CSS) — Complete Cheat Sheet (171 Q&As)

> Every single question from **Frontend (JS, React, Next.js, Redux, HTML, CSS)** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - JavaScript

### 1. [JS01. What is Event Loop? (Microtasks, Macrotasks & Timers)](../Frontend/Answers/01%20-%20JavaScript/JS01%20-%20What%20is%20Event%20Loop.md)
The **event loop** is a mechanism in JS that manages asynchronous code. It keeps checking the call stack, and when the stack is empty, it runs waiting tasks — first promises (**microtasks**) and then timers or events (**macrotasks**).

**What are Microtasks and Macrotasks?**
- Microtasks and Macrotasks are two types of queues used by the JS event loop to handle asynchronous code.
- **Microtasks** (Promises) have higher priority and run first.
- **Macrotasks** (`setTimeout`, events) run after microtasks.

**`setTimeout` vs `setInterval`:**
- **`setTimeout`:** A JS function used to execute a function once after a specified delay.
- **`setInterval`:** A JS function used to execute a function repeatedly at fixed time intervals.

**Hindi Recall:** Event Loop JS mein async code manage karta hai: Call Stack empty hone par pehle **Microtasks (Promises - high priority)** aur phir **Macrotasks (`setTimeout`, events)** chalata hai. `setTimeout` ek baar delay ke baad chalta hai, aur `setInterval` fixed interval par baar-baar chalta hai.

### 2. [JS02. What is the difference between synchronous and asynchronous JavaScript?](../Frontend/Answers/01%20-%20JavaScript/JS02%20-%20What%20is%20the%20difference%20between%20synchronous%20and%20asynchronous%20JavaScript.md)
- **Synchronous:** Synchronous code runs step by step. Each task waits for the previous task to finish before starting (e.g., normal function calls, loops, calculations).
- **Asynchronous:** Asynchronous code allows tasks to run in the background so the program can continue without waiting (e.g., `setTimeout`, `setInterval`, API calls, Promises, `async/await`).

**Hindi Recall:** Synchronous code step-by-step chalta hai (har task pichhle ke khatam hone ka wait karta hai). Asynchronous code background mein tasks chalane deta hai taaki program bina ruke aage badh sake (`setTimeout`, Promises, `async/await`).

### 3. [JS03. What is Callback, Callback Function and Callback Hell?](../Frontend/Answers/01%20-%20JavaScript/JS03%20-%20What%20is%20Callback%2C%20Callback%20Function%20and%20Callback%20Hell.md)
A **callback function** is a function that is passed as an argument to another function and is called later after some work is done.
- **Why do we use callback functions?** To handle asynchronous operations.
- **Where are callback functions used?** `setTimeout`, `setInterval`, API calls, and Array Methods (`map`, `filter`, `forEach`).
- **Callback Hell:** Deeply nested callbacks inside callbacks (pyramid of doom) that become hard to read and debug—solved using **Promises** or **`async/await`**.

**Hindi Recall:** Callback function woh function hai jo kisi doosre function mein argument ki tarah pass hota hai aur kaam poora hone ke baad call hota hai (`setTimeout`, API calls, `map`/`filter`/`forEach`). Bahut zyada nested callbacks ko **Callback Hell** kehte hain, jise Promises/`async-await` se solve karte hain.

### 4. [JS04. What is Promise? (3 States, Why Use It & Promise Chaining)](../Frontend/Answers/01%20-%20JavaScript/JS04%20-%20What%20is%20Promise%20(3%20States%2C%20Why%20Use%20It%20%26%20Promise%20Chaining).md)
A **Promise** is a JavaScript object representing the eventual completion (or failure) of an asynchronous operation and its resulting value.
It has **3 states**: **`pending`** (initial state), **`fulfilled`** (completed successfully with a value), and **`rejected`** (failed with an error).
We use Promises to avoid **Callback Hell** and write clean, readable async code using **Promise Chaining** (`.then().then().catch()`), where each `.then()` returns a new Promise and `.catch()` handles errors from any step in the chain.

**Hindi Recall:** Promise ek object hai jo future mein complete hone wale async kaam ka result represent karta hai. Iske **3 states** hote hain: `pending`, `fulfilled`, aur `rejected`. Callback Hell se bachne ke liye Promise use karte hain, aur **Promise Chaining** (`.then().then().catch()`) se multiple async steps clean tarike se run hote hain.

### 5. [JS05. What is Async/Await and Difference Between Promise and Async/Await?](../Frontend/Answers/01%20-%20JavaScript/JS05%20-%20What%20is%20Async-Await%20and%20Difference%20Between%20Promise%20and%20Async-Await.md)
`async/await` is syntactic sugar that allows us to write Promise-based asynchronous code in a simpler and more readable way.
- **`async`:** Makes a function return a Promise.
- **`await`:** Waits for the Promise to finish.

**Hindi Recall:** `async/await` Promises ke upar syntactic sugar hai jo async code ko simple aur readable banata hai (`async` function hamesha Promise return karta hai, aur `await` Promise complete hone ka wait karta hai — `.then()` chaining aur `try/catch` clean ho jaate hain).

### 6. [JS06. What is Closure, Lexical Scope and Scope?](../Frontend/Answers/01%20-%20JavaScript/JS06%20-%20What%20is%20Closure%2C%20Lexical%20Scope%2C%20Scope%20and%20Types%20of%20Scope.md)
- **Lexical Scope:** Lexical Scope means a function can access variables from its parent scope because of where it is defined in the code.
- **Closure:** A closure is a function that remembers and accesses variables from its outer scope, even after the outer function has finished execution.
- **Why we use Closures:** Used for **data privacy**, **state management**, and **modular code**.

**Hindi Recall:** **Lexical Scope** matlab function code mein jahan likha hai wahan ke parent scope ke variables access kar sakta hai. **Closure** matlab inner function outer function ke khatam hone ke baad bhi uske variables yaad rakhta hai (data privacy aur state management ke liye use hota hai).

### 7. [JS07. What is Hoisting and Temporal Dead Zone (TDZ)?](../Frontend/Answers/01%20-%20JavaScript/JS07%20-%20What%20is%20Hoisting%20and%20Temporal%20Dead%20Zone%20(TDZ).md)
- **Hoisting:** Hoisting is a JS mechanism where variable and function declarations are moved to the top of their containing scope during the compilation phase, before code execution.
- **TDZ (Temporal Dead Zone):** TDZ is the time where `let` and `const` variables exist, but cannot be used before they are initialized.

**Hindi Recall:** **Hoisting** mein variable aur function declarations execution se pehle scope ke top par move ho jaate hain. **TDZ** woh time period hai jab `let`/`const` exist toh karte hain par initialization se pehle use karne par `ReferenceError` aata hai.

### 8. [JS08. What is the difference between var, let and const?](../Frontend/Answers/01%20-%20JavaScript/JS08%20-%20What%20is%20the%20difference%20between%20var%2C%20let%20and%20const.md)
- **`var`:** Function-scoped, allows re-declaration and re-assignment.
- **`let`:** Block-scoped, allows re-assignment but not re-declaration.
- **`const`:** Block-scoped, does not allow re-assignment or re-declaration.

**Hindi Recall:** `var` function-scoped hai aur re-declare + re-assign dono allow karta hai. `let` block-scoped hai aur sirf re-assign allow karta hai. `const` block-scoped hai aur na re-declare na re-assign allow karta hai.

### 9. [JS09. What is the difference between == and ===?](../Frontend/Answers/01%20-%20JavaScript/JS09%20-%20What%20is%20the%20difference%20between%20%3D%3D%20and%20%3D%3D%3D.md)
Both are comparison operators in JS:
- **`==`:** Is a loose equality operator; checks only values (performs type coercion).
- **`===`:** Is a strict equality operator; checks both value and type.

**Hindi Recall:** `==` loose equality operator hai jo sirf values check karta hai (type convert karke), jabki `===` strict equality operator hai jo **value aur type dono** check karta hai.

### 10. [JS10. What is the difference between map(), filter() and reduce()?](../Frontend/Answers/01%20-%20JavaScript/JS10%20-%20What%20is%20the%20difference%20between%20map()%2C%20filter()%20and%20reduce().md)
`map()`, `filter()`, and `reduce()` are array methods and also higher-order functions, because they take a function as an argument:
1. **`map()`:** `map()` is a higher-order array method that iterates over each element of an array, applies a transformation function, and returns a new array of the same length without mutating the original.
2. **`filter()`:** `filter()` is a higher-order array method that iterates over an array and returns a new array containing only elements that satisfy a given condition.
3. **`reduce()`:** `reduce()` is a higher-order array method that iterates over an array and reduces its elements into a single value by applying a reducer function with an accumulator.

**Hindi Recall:** Teeno higher-order array methods hain jo original array ko change nahi karte: `map()` har element ko transform karke same length ka naya array deta hai, `filter()` condition pass karne wale elements ka naya array deta hai, aur `reduce()` accumulator se poora array ek single value mein reduce kar deta hai.

### 11. [JS11. What is the difference between forEach() and map()?](../Frontend/Answers/01%20-%20JavaScript/JS11%20-%20What%20is%20the%20difference%20between%20forEach()%20and%20map().md)
- **`forEach()`:** `forEach()` is a JS array method that iterates over each element of an array and executes a callback function for every element. It does not return a new array.
  - **Why we use `forEach()`:** We use `forEach()` when we want to loop through an array to perform actions, not to return data.
- **`map()`:** Iterates over each element, applies a transformation function, and returns a new array of the same length (so it can be chained with `.filter()` or `.reduce()`).

**Hindi Recall:** `forEach()` sirf array par loop chalakar actions perform karne ke liye hota hai aur naya array return nahi karta (`undefined`). `map()` har element ko transform karke ek **naya array** return karta hai.

### 12. [JS12. What is Spread Operator and Rest Operator?](../Frontend/Answers/01%20-%20JavaScript/JS12%20-%20What%20is%20Spread%20Operator%20and%20Rest%20Operator.md)
- **Rest Operator (`...`):** Rest operator is used to collect multiple values into a single array. It is mainly used in function parameters and destructuring to handle an unknown number of arguments.
- **Spread Operator (`...`):** Spread operator is used to expand an array or object into individual elements. It is commonly used to copy, merge, or pass values.

**Hindi Recall:** **Rest (`...`)** multiple values ko ek single array mein collect karta hai (function parameters & destructuring mein). **Spread (`...`)** array ya object ko individual elements mein expand karta hai (copy, merge, ya arguments pass karne ke liye).

### 13. [JS13. What is Destructuring?](../Frontend/Answers/01%20-%20JavaScript/JS13%20-%20What%20is%20Destructuring.md)
Destructuring is an ES6 syntax that lets you unpack values from arrays or properties from objects into distinct variables in a single, concise statement. Array destructuring matches values by position, while object destructuring matches properties by key name. It also supports default values, variable renaming, and nested extraction.

**Hindi Recall:** Destructuring ek ES6 feature hai jisse hum array ke elements ya object ki properties ko seedhe alag-alag variables mein nikal sakte hain. Isme default values, renaming, aur nested values nikalne ka support hota hai, jo code ko kaafi clean banata hai.

### 14. [JS14. What is Shallow Copy and Deep Copy?](../Frontend/Answers/01%20-%20JavaScript/JS14%20-%20What%20is%20Shallow%20Copy%20and%20Deep%20Copy.md)
- **Shallow Copy:** Creates a new object or array, but nested objects still share the same reference. So changes in nested data affect the original (`{ ...obj }`, `Object.assign()`, `[...arr]`).
- **Deep Copy:** Creates a completely new object/array, including all nested objects. So changes do not affect the original (`structuredClone(obj)`).

**Hindi Recall:** **Shallow Copy** naya object/array banata hai par nested objects same reference share karte hain (nested change original ko affect karta hai). **Deep Copy** (`structuredClone`) nested objects ki bhi nayi copy banata hai.

### 15. [JS15. What is the difference between null and undefined?](../Frontend/Answers/01%20-%20JavaScript/JS15%20-%20What%20is%20the%20difference%20between%20null%20and%20undefined.md)
- **`undefined`:** Means a variable is declared but has not been assigned any value yet.
- **`null`:** Means an intentional absence of value (value is empty on purpose).

**Hindi Recall:** `undefined` matlab variable declare hua hai par abhi koi value assign nahi hui. `null` matlab jaan-boojhkar value ko empty rakha gaya hai.

### 16. [JS16. What are JavaScript Data Types?](../Frontend/Answers/01%20-%20JavaScript/JS16%20-%20What%20are%20JavaScript%20Data%20Types.md)
JavaScript has 8 built-in data types divided into two categories: **7 Primitive types** and **1 Non-Primitive (Reference) type**. Primitive types are immutable and stored/copied by value, while Objects are mutable and stored/copied by reference. Because JavaScript is dynamically typed, variables can hold values of any type without explicit type annotations.

**Hindi Recall:** JavaScript mein total 8 data types hote hain: 7 Primitive (`String`, `Number`, `BigInt`, `Boolean`, `undefined`, `null`, `Symbol`) jo immutable hote hain aur by-value copy hote hain, aur 1 Non-Primitive (`Object`, jisme Arrays aur Functions bhi aate hain) jo by-reference kaam karta hai.

### 17. [JS17. What is Type Coercion?](../Frontend/Answers/01%20-%20JavaScript/JS17%20-%20What%20is%20Type%20Coercion.md)
Type Coercion is the automatic or implicit conversion of a value from one data type to another by JavaScript during operations or comparisons. For example, adding a number to a string converts the number into a string, while subtracting them converts the string into a number. Understanding coercion explains quirks in loose equality (`==`), `+` vs `-`, and truthy/falsy conditions.

**Hindi Recall:** Type Coercion ka matlab hai jab JavaScript kisi operation ya comparison ke dauran ek data type ko automatically doosre data type mein convert kar deta hai. Jaise `"5" + 2` mein `2` string ban kar `"52"` deta hai, jabki `"5" - 2` mein `"5"` number ban kar `3` deta hai.

### 18. [JS18. What is Debouncing?](../Frontend/Answers/01%20-%20JavaScript/JS18%20-%20What%20is%20Debouncing.md)
Debouncing is a technique that ensures a function is executed only after a specified time has passed since the last event.

**Think like this (Real life):**
- **Debouncing = lift button:** You press many times, but the lift moves only after you stop pressing. The function runs only after the event stops.
- **Simple meaning:** `"Wait... wait... ok now run"`

**Use Cases:**
1. Search input
2. Form validation
3. Auto-save

**Hindi Recall:** Debouncing mein function tabhi chalta hai jab user event rukne ke baad specified time beet jaye — jaise lift ka button: jab tak dabate rahoge lift nahi chalegi, rukne ke baad chalegi (`"Wait... wait... ok now run"`).

### 19. [JS19. What is Throttling?](../Frontend/Answers/01%20-%20JavaScript/JS19%20-%20What%20is%20Throttling.md)
Throttling is a technique that ensures a function is executed at most once in a specified time interval, even if the event occurs multiple times.

**Think like this (Real life):**
- **Throttling = water tap:** You can open the tap, but water comes only little-little at a fixed time. The function runs again and again, but slowly.
- **Simple meaning:** `"Run... wait... run... wait..."`

**Use Cases:**
1. Infinite scrolling, scroll event
2. Button spam protection

**Hindi Recall:** Throttling mein event chahe jitni baar aaye, function fixed time interval mein sirf ek baar chalta hai — jaise water tap (`"Run... wait... run... wait..."`). Scroll aur button-spam rokne ke liye best hai.

### 20. [JS20. What is Webpack?](../Frontend/Answers/01%20-%20JavaScript/JS20%20-%20What%20is%20Webpack.md)
**Webpack** is a tool that bundles all frontend assets like JS, CSS, and images into optimized files for production.

**Hindi Recall:** Webpack ek module bundler tool hai jo saare frontend assets (JS, CSS, images) ko production ke liye optimized files mein bundle karta hai.

### 21. [JS21. Event Bubbling, Capturing and Event Delegation in JavaScript](../Frontend/Answers/01%20-%20JavaScript/JS21%20-%20Event%20Bubbling%2C%20Capturing%20and%20Event%20Delegation%20in%20JavaScript.md)
- **Event Bubbling:** Event starts from the target element and moves upward to parent elements (default behavior).
- **Event Capturing:** Event starts from the outer parent and moves downward to the target element.
- **In one line:** Event bubbling propagates events from child to parent, while event capturing propagates events from parent to child.

**Direction:**
- **Capturing:** Parent -> Child
- **Bubbling:** Child -> Parent

**Hindi Recall:** Event Bubbling (default) mein event **Child -> Parent** upar jaata hai, jabki Event Capturing mein **Parent -> Child** neeche aata hai. Isi bubbling ko use karke **Event Delegation** mein sirf parent par 1 listener lagate hain.

### 22. [JS22. this Keyword, call(), apply(), bind() and Polyfills](../Frontend/Answers/01%20-%20JavaScript/JS22%20-%20this%20Keyword%2C%20call%2C%20apply%2C%20bind%20and%20Polyfills.md)
- **`this` keyword:** `this` is a keyword that refers to the object that is currently calling the function.
  - **Why use `this`?** We use `this` to identify the current execution context and make functions reusable and dynamic.
- **`call()`, `apply()`, and `bind()`:** Used to explicitly control/change the value of `this` while calling a function:
  - **`call()`:** Calls a function immediately. Passes arguments **one by one**.
  - **`apply()`:** Calls a function immediately. Passes arguments **as an array**.
  - **`bind()`:** Does **not** call immediately. Returns a new function; arguments can be passed later.

**Hindi Recall:** `this` us object ko refer karta hai jo function ko call kar raha hai. `call()`, `apply()`, aur `bind()` se hum `this` ki value control karte hain (`call` = ek-ek arg, `apply` = array args, `bind` = naya function return karta hai). **Polyfill** purane browsers mein modern JS methods (jaise `bind`, `map`) ki fallback implementation dene ke liye likha jaata hai.

### 23. [JS23. Browser Storage (Local Storage, Session Storage, Cookies) and Reflow vs Repaint](../Frontend/Answers/01%20-%20JavaScript/JS23%20-%20Browser%20Storage%20(localStorage%20vs%20sessionStorage%20vs%20Cookies)%20and%20Reflow%20vs%20Repaint.md)
- **Local Storage:** Stores data in browser permanently; does not expire even after browser close. Limit: **~5–10 MB**, stored as key-value (string). **Used for:** Theme setting, user preferences.
- **Session Storage:** Stores data for one browser tab/session; deleted when the tab is closed. Limit: **~5 MB**. **Used for:** Temporary form data.
- **Cookies:** Stores small data sent with every HTTP request; can have an expiry time. Limit: **~4 KB**. **Used for:** Authentication, session management, tracking.

**Reflow vs Repaint:**
- **Reflow (Layout):** Happens when element size/position changes (`width`, `top`, `font-size`)—expensive!
- **Repaint:** Visual style change (`color`, `background`) without changing layout. Animate `transform` and `opacity` for 60fps.

**Hindi Recall:** **Local Storage** (~5–10MB) permanently save karta hai (theme/preferences), **Session Storage** (~5MB) tab close hone par delete hota hai (temp form), aur **Cookies** (~4KB) har HTTP request ke saath jaati hain (Auth/Session ke liye).

### 24. [JS24. What is a First-Class Function?](../Frontend/Answers/01%20-%20JavaScript/JS24%20-%20What%20is%20a%20First-Class%20Function.md)
JavaScript functions are first-class citizens. This means that you can:
- Store functions in variables
- Pass them to other functions as arguments
- Return them from other functions as values

**Hindi Recall:** JavaScript mein functions first-class citizens hote hain—yani aap unhe variables mein store kar sakte hain, doosre functions mein argument ki tarah pass kar sakte hain, aur return bhi kar sakte hain.

### 25. [JS25. What is Currying in JavaScript?](../Frontend/Answers/01%20-%20JavaScript/JS25%20-%20What%20is%20Currying%20in%20JavaScript.md)
Currying means breaking a function with multiple arguments into a chain of functions, each taking one argument.
Currying uses HOF (Higher-Order Functions) because a function returns another function.

**Hindi Recall:** Currying ka matlab multiple arguments wale function ko single-argument functions ki chain mein todna (`f(a)(b)(c)`). Ismein Higher-Order Functions (HOF) aur Closures use hote hain kyunki ek function doosra function return karta hai.

### 26. [JS26. What is Prototype in JavaScript?](../Frontend/Answers/01%20-%20JavaScript/JS26%20-%20What%20is%20Prototype%20in%20JavaScript.md)
Prototype is a mechanism by which JavaScript objects can access properties and methods of another object.

**Hindi Recall:** Prototype ek aisa mechanism hai jiske zariye JavaScript objects kisi doosre object ki properties aur methods ko access kar sakte hain (Prototype Chain ke through).

### 27. [JS27. What is Higher Order Function (HOF) in JavaScript?](../Frontend/Answers/01%20-%20JavaScript/JS27%20-%20What%20is%20Higher%20Order%20Function%20(HOF)%20in%20JavaScript.md)
A **Higher Order Function (HOF)** is a function that takes another function as an argument or returns a function.

**Hindi Recall:** Higher Order Function (HOF) woh function hota hai jo kisi doosre function ko argument ke roop mein leta hai ya ek function return karta hai — jaise `greet(sayHello)` ya built-in `map()`, `filter()`, `reduce()`.

### 28. [JS28. What is try-catch in JavaScript?](../Frontend/Answers/01%20-%20JavaScript/JS28%20-%20What%20is%20try-catch%20in%20JavaScript.md)
`try...catch` is used to handle runtime errors in JS so the program doesn't crash.
- **Why use it?** `try` tests risky code, and `catch` handles errors without crashing the program.

**Hindi Recall:** `try...catch` JS mein runtime errors handle karne ke liye use hota hai taaki program crash na ho: `try` mein risky code run hota hai aur error aane par `catch` use gracefully handle kar leta hai.

### 29. [JS29. What is Ternary Operator in JavaScript?](../Frontend/Answers/01%20-%20JavaScript/JS29%20-%20What%20is%20Ternary%20Operator%20in%20JavaScript.md)
The **ternary operator** (`condition ? valueIfTrue : valueIfFalse`) is a shorthand for `if-else`. It evaluates a condition and returns one value if true and another if false.

**Hindi Recall:** Ternary operator (`condition ? trueVal : falseVal`) `if-else` ka shorthand hai jo condition check karke true ya false value return karta hai (React JSX mein bahut use hota hai).

### 30. [JS30. Arrow Function, Anonymous Function and Call Stack in JavaScript](../Frontend/Answers/01%20-%20JavaScript/JS30%20-%20Arrow%20Function%2C%20Anonymous%20Function%20and%20Call%20Stack%20in%20JavaScript.md)
- **Arrow Function:** An Arrow function is a shorter syntax for writing functions in JS that **does not have its own `this`**.
  - **Why use:** Cleaner and more readable than regular functions.
  - **Use case:** Callbacks (with `map`, `filter`, `reduce`) and `setTimeout`.
- **Anonymous Function:** A function without a name.
  - **Why use:** Used for one-time functions without a name (callbacks, event handlers, one-time execution).
- **Call Stack:** The **call stack** is where JS stores and executes function calls one by one. It follows **LIFO** (Last In, First Out).

**Hindi Recall:** **Arrow Function** short syntax hai jiska apna `this` nahi hota (`map`/`filter`/`setTimeout` mein best). **Anonymous Function** bina naam ka one-time function hota hai. **Call Stack** LIFO order mein function calls execute karta hai.

### 31. [JS31. What is Template Literal in JavaScript?](../Frontend/Answers/01%20-%20JavaScript/JS31%20-%20What%20is%20Template%20Literal%20in%20JavaScript.md)
A **template literal** is a way to create strings using backticks (`` ` ``) that allows variables and expressions to be embedded easily.

**Hindi Recall:** Template literal backticks (`` ` ``) use karke strings banane ka ES6 tarika hai jismein `${variable}` se variables/expressions aur multi-line strings easily likh sakte hain.

### 32. [JS32. What is Memory Leak in JavaScript?](../Frontend/Answers/01%20-%20JavaScript/JS32%20-%20What%20is%20Memory%20Leak%20in%20JavaScript.md)
A **memory leak** in JS occurs when memory that is no longer needed is not released, causing the application's memory usage to grow over time.

**Hindi Recall:** Memory leak tab hota hai jab unused memory release nahi hoti aur app ki RAM badhti jaati hai—jisse app slow ya crash ho sakti hai. Iske common reasons uncleared `setInterval`/`setTimeout` aur unremoved event listeners hain.

### 33. [JS33. Array Methods in JavaScript](../Frontend/Answers/01%20-%20JavaScript/JS33%20-%20Array%20Methods%20(find%2C%20findIndex%2C%20slice%2C%20splice%2C%20sort).md)
1. **`find()`**
   - Returns only the **first** matching element. Returns `undefined` if no match is found.
2. **`findIndex()`**
   - Returns the index (number) of the first matching element. Returns `-1` if no match is found.
3. **`slice()`**
   - Returns a **new** array by copying a portion of an array (does not mutate original).
4. **`splice()`**
   - Adds, removes, or replaces elements in an array (**mutates** the original array).
5. **`sort()`**
   - Arranges array elements in ascending or descending order (**mutates** the original array; pass `(a, b) => a - b` for numbers).
6. **`some()`**
   - Returns `true` if **at least one** element satisfies the condition, otherwise `false`.
7. **`every()`**
   - Returns `true` only if **all** elements satisfy the condition, otherwise `false`.
8. **`includes()`**
   - Checks if an array contains a specific value and returns `true` or `false`.
9. **`indexOf()`**
   - Returns the first index of a value in the array, or `-1` if not found.
10. **`push()`**
    - Adds one or more elements to the **end** of an array (**mutates** original).
11. **`pop()`**
    - Removes and returns the **last** element of an array (**mutates** original).
12. **`unshift()`**
    - Adds one or more elements to the **beginning** of an array (**mutates** original).
13. **`shift()`**
    - Removes and returns the **first** element of an array (**mutates** original).
14. **`concat()`**
    - Merges two or more arrays and returns a **new** array without mutating originals.
15. **`join()`**
    - Converts all elements of an array into a **string**, separated by a given separator.
16. **`flat()`**
    - Flattens nested sub-arrays into a single array up to a specified depth.
17. **`flatMap()`**
    - Maps each element using a function and flattens the result by one level.
18. **`toSorted()` / `toReversed()` (ES2023)**
    - Modern **non-mutating** versions of `sort()` and `reverse()` that return a new array (safe for React state).

**Hindi Recall:** `find()` pehla match deta hai aur `findIndex()` uska index. `slice()` naya copy deta hai jabki `splice()` original array ko modify karta hai. `some()` (koi ek match), `every()` (sab match), `includes()` (hai ya nahi), `join()` (array se string), `flat()` (nested array seedha karna), aur `push`/`pop`/`shift`/`unshift` interviews mein sabse zyada pooche jaate hain.

### 34. [JS34. String Methods in JavaScript](../Frontend/Answers/01%20-%20JavaScript/JS34%20-%20String%20Methods%20(slice%2C%20split%2C%20trim).md)
Strings in JavaScript are **immutable** — every string method returns a new string without changing the original.

1. **`slice()`**
   - Extracts a portion of a string and returns a new string (supports negative indices).
2. **`substring()`**
   - Similar to `slice()`, extracts characters between two indices, but treats negative indices as `0`.
3. **`split()`**
   - Divides a string into an **array** of substrings based on a separator.
4. **`trim()`**
   - Removes whitespace from both the **beginning and end** of a string (`trimStart()` / `trimEnd()` for one side).
5. **`includes()`**
   - Checks if a string contains a given substring and returns `true` or `false`.
6. **`startsWith()`**
   - Returns `true` if the string starts with the specified characters.
7. **`endsWith()`**
   - Returns `true` if the string ends with the specified characters.
8. **`indexOf()`**
   - Returns the index of the **first** occurrence of a substring, or `-1` if not found.
9. **`lastIndexOf()`**
   - Returns the index of the **last** occurrence of a substring, or `-1` if not found.
10. **`replace()`**
    - Replaces the **first** matching substring (or regex match) with a new value.
11. **`replaceAll()`**
    - Replaces **all** occurrences of a matching substring with a new value.
12. **`toUpperCase()`**
    - Converts the entire string to **uppercase** letters.
13. **`toLowerCase()`**
    - Converts the entire string to **lowercase** letters.
14. **`charAt()` / `at()`**
    - Returns the character at a specific index (`at(-1)` supports negative indexing for the last character).
15. **`padStart()` / `padEnd()`**
    - Pads the start or end of a string until it reaches a target length.
16. **`repeat()`**
    - Returns a new string repeated a specified number of times.

**Hindi Recall:** JavaScript mein strings **immutable** hoti hain. `slice()` aur `substring()` string ka hissa nikaalte hain, `split()` string ko array mein todta hai, `trim()` extra spaces hatata hai, `includes()`/`startsWith()`/`endsWith()` text check karte hain, `replace()`/`replaceAll()` text badalte hain, aur `toUpperCase()`/`toLowerCase()` case change karte hain.

### 35. [JS35. What is IIFE (Immediately Invoked Function Expression)?](../Frontend/Answers/01%20-%20JavaScript/JS35%20-%20What%20is%20IIFE%20(Immediately%20Invoked%20Function%20Expression).md)
**IIFE** (Immediately Invoked Function Expression) is a function that runs immediately after it is defined.

**Use Case:**
- To avoid polluting the global scope
- To create a private scope

**Hindi Recall:** IIFE ek aisa function hai jo define hote hi turant execute ho jaata hai—global scope ko pollute hone se bachane aur private scope banane ke liye use hota hai.

### 36. [JS36. What are Events in JavaScript?](../Frontend/Answers/01%20-%20JavaScript/JS36%20-%20What%20are%20Events%20in%20JavaScript.md)
**Events** are actions or occurrences that happen in the browser and can be handled using JavaScript.

**Hindi Recall:** Events browser mein hone wale actions hote hain (jaise Mouse click, Keyboard press, Form submit, Input change) jinhe JavaScript `addEventListener` se handle karta hai.

## 01 - JavaScript / JS Practical

### 37. [JP01. Find Min and Max in Array](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP01%20-%20Find%20Min%20and%20Max%20in%20Array.md)
Initialize `min` and `max` with the first element (`arr[0]`), then loop through the array from index `1` and update `min` if `arr[i] < min` and `max` if `arr[i] > max`.

**Hindi Recall:** `min` aur `max` dono ko `arr[0]` se initialize karke loop chalate hain: chhota number milne par `min` update karte hain aur bada number milne par `max`.

### 38. [JP02. Remove Duplicates from Array](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP02%20-%20Remove%20Duplicates%20from%20Array.md)
Create an empty `result` array, loop through the input array, and push each element only if `result.indexOf(arr[i]) === -1` (not already present).

**Hindi Recall:** Ek khali `result` array banakar loop chalate hain aur element ko tabhi push karte hain jab woh `result` mein pehle se maujood na ho (`indexOf === -1`).

### 39. [JP03. Find Most Frequent Element in Array](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP03%20-%20Find%20Most%20Frequent%20Element%20in%20Array.md)
Use a frequency object `freq` to count occurrences of each element while tracking `maxCount` and `mostFreq` whenever a count exceeds `maxCount`.

**Hindi Recall:** Ek `freq` object mein har item ki count store karte hain aur saath-saath `maxCount` aur `mostFreq` update karte rehte hain.

### 40. [JP04. Find Duplicate Elements in Array](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP04%20-%20Find%20Duplicate%20Elements%20in%20Array.md)
Use nested loops to compare each element `arr[i]` with elements after it (`arr[j]`); if they match and aren't already in `duplicates`, push to `duplicates`.

**Hindi Recall:** Nested loop se har element ko aage ke elements se compare karte hain; agar match mile aur woh `duplicates` array mein na ho toh push kar dete hain.

### 41. [JP05. Find Second Highest Number in Array](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP05%20-%20Find%20Second%20Highest%20Number%20in%20Array.md)
Track `max` and `second` initialized to `-Infinity`. In one loop, if `arr[i] > max`, shift `max` to `second` and update `max`; otherwise if `arr[i] > second && arr[i] !== max`, update `second`.

**Hindi Recall:** `max` aur `second` ko `-Infinity` se start karke ek hi loop mein check karte hain: naya `max` milne par purana `max`, `second` ban jaata hai, warna agar element `second` se bada aur `max` se alag ho toh `second` update hota hai.

### 42. [JP06. Reverse a String](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP06%20-%20Reverse%20a%20String.md)
Loop backwards from `str.length - 1` down to `0` and append each character to an empty `reversed` string.

**Hindi Recall:** String ke last index (`str.length - 1`) se `0` tak ulta loop chalakar har character ko `reversed` string mein jodte jaate hain.

### 43. [JP07. Count Vowels in String](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP07%20-%20Count%20Vowels%20in%20String.md)
Define `vowels = "aeiou"`, loop through each character of the string, and increment `count` whenever `vowels.includes(str[i])` is true.

**Hindi Recall:** `vowels = "aeiou"` lekar string ke har character ko check karte hain; agar character `vowels` mein hai toh `count++` karte hain.

### 44. [JP08. Find Missing Number in Sorted Array](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP08%20-%20Find%20Missing%20Number%20in%20Sorted%20Array.md)
Loop through the sorted sequence array and check if the gap between consecutive elements (`arr[i + 1] - arr[i]`) is greater than `1`; if so, `arr[i] + 1` is the missing number.

**Hindi Recall:** Sorted array mein loop chalakar check karte hain ki agle aur current element ka difference `1` se zyada hai ya nahi — jahan difference > 1 ho wahan `arr[i] + 1` missing number hota hai.

### 45. [JP09. Frequency Count in Array](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP09%20-%20Frequency%20Count%20in%20Array.md)
Create an empty `freq` object, iterate through the array, and increment each element's count using `freq[item] = (freq[item] || 0) + 1`.

**Hindi Recall:** Ek khali `freq` object banakar array ke har item ki ginti `(freq[item] || 0) + 1` se store karte hain.

### 46. [JP10. Swap Two Numbers Using Temporary Variable](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP10%20-%20Swap%20Two%20Numbers%20Using%20Temp%20Variable.md)
Store `a` in a temporary variable `temp`, assign `b` to `a`, and then assign `temp` to `b`.

**Hindi Recall:** `a` ki value `temp` mein save karke `a = b` aur `b = temp` karne se dono numbers swap ho jaate hain.

### 47. [JP11. Factorial of a Number](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP11%20-%20Factorial%20of%20a%20Number.md)
Initialize `result = 1`, loop from `1` to `n`, and multiply `result` by `i` in each iteration.

**Hindi Recall:** `result = 1` lekar `1` se `n` tak loop chalate hain aur har step par `result = result * i` multiply karte hain.

### 48. [JP12. Swap Two Variables Without Using Third Variable](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP12%20-%20Swap%20Two%20Variables%20Without%20Third%20Variable.md)
Use arithmetic operations: set `a = a + b`, then `b = a - b` (original `a`), and finally `a = a - b` (original `b`).

**Hindi Recall:** Bina teesre variable ke `a = a + b`, `b = a - b`, aur `a = a - b` arithmetic logic se dono variables swap ho jaate hain.

### 49. [JP13. Leap Year Program](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP13%20-%20Leap%20Year%20Program.md)
A year is a leap year if it is divisible by `400`, OR divisible by `4` and not divisible by `100`.

**Hindi Recall:** Agar year `400` se divide ho, ya `4` se divide ho aur `100` se na ho, toh woh Leap Year hota hai.

### 50. [JP14. Debounce Function Implementation](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP14%20-%20Debounce%20Function%20Implementation.md)
Use a closure storing `timer`. Each call clears any pending timer with `clearTimeout(timer)` and schedules a new `setTimeout` that invokes `func.apply(this, args)` after `delay` ms.

**Hindi Recall:** Closure mein `timer` rakhkar har call par purana timer `clearTimeout` se cancel karte hain aur naya `setTimeout` set karte hain taaki function sirf event rukne ke `delay` ms baad chale.

### 51. [JP15. Throttle Function Implementation](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP15%20-%20Throttle%20Function%20Implementation.md)
Use a closure storing `lastCall = 0`. On each call, compare `Date.now() - lastCall >= limit`; if enough time has passed, update `lastCall` and invoke `func.apply(this, args)`.

**Hindi Recall:** Closure mein `lastCall` timestamp rakhkar check karte hain ki `now - lastCall >= limit` hua hai ya nahi; agar limit poori ho gayi hai tabhi function execute karte hain.

### 52. [JP16. Check Palindrome String](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP16%20-%20Check%20Palindrome%20String.md)
Compare characters from the start and end moving inward using two pointers (`left` and `right`), or reverse the string and compare with the original.

**Hindi Recall:** Do pointers (`left = 0`, `right = length - 1`) se start aur end ke characters compare karte hain; agar kahin mismatch mile toh `false`, warna `true`.

### 53. [JP17. Check if Two Strings are Anagrams](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP17%20-%20Check%20if%20Two%20Strings%20are%20Anagrams.md)
Two strings are anagrams if they have the exact same character frequencies. First check equal lengths, count characters of the first string in an object, then decrement counts using the second string.

**Hindi Recall:** Pehle length check karte hain, fir pehli string ke characters ki count object mein store karke doosri string se match karke ghatate hain; sab match ho toh Anagram hai.

### 54. [JP18. Fibonacci Series Program](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP18%20-%20Fibonacci%20Series%20Program.md)
Start with `a = 0` and `b = 1`. In each loop iteration up to `n`, store/print `a`, compute `next = a + b`, and shift `a = b`, `b = next`.

**Hindi Recall:** `a = 0` aur `b = 1` se start karke har step par `next = a + b` nikaalte hain aur values ko aage shift karte jaate hain.

### 55. [JP19. Check Prime Number](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP19%20-%20Check%20Prime%20Number.md)
Numbers less than `2` are not prime. Loop `i` from `2` up to `Math.sqrt(n)`; if `n % i === 0`, return `false`, otherwise `true`.

**Hindi Recall:** Agar number `< 2` ho toh prime nahi hota. `2` se `Math.sqrt(n)` tak loop chalakar check karte hain; kisi se bhi divide ho jaaye toh `false`, warna `true`.

### 56. [JP20. Flatten a Nested Array (Without .flat())](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP20%20-%20Flatten%20a%20Nested%20Array.md)
Use recursion: loop through each item; if `Array.isArray(item)` is true, recursively flatten it and push into `result`, otherwise push the item directly.

**Hindi Recall:** Recursion ka use karke har item check karte hain: agar woh array hai (`Array.isArray`) toh use dobara flatten karke spread (`...`) se `result` mein push karte hain, warna seedha push kar dete hain.

### 57. [JP21. Deep Clone an Object (Custom Recursion)](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP21%20-%20Deep%20Clone%20an%20Object.md)
If the value is `null` or not an object, return it as-is. Otherwise create a new array or object and recursively clone each key/property.

**Hindi Recall:** Primitive ya `null` value ko seedha return karte hain, aur object/array ke liye nayi copy banakar har property ko recursively `deepClone` karte hain taaki nested reference share na ho.

### 58. [JP22. First Non-Repeating Character in String](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP22%20-%20First%20Non-Repeating%20Character%20in%20String.md)
First count each character's frequency in an object, then loop through the string again and return the first character whose count is `1`.

**Hindi Recall:** Pehle har character ki frequency object mein store karte hain, fir dobara string par loop chalakar pehla character return karte hain jiski count `1` ho.

### 59. [JP23. Two Sum Problem in JavaScript](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP23%20-%20Two%20Sum%20Problem.md)
Use a `seen` map/object to store each number's index as you loop. For each number, check if `target - nums[i]` already exists in `seen`; if yes, return both indices in $O(n)$ time.

**Hindi Recall:** Ek `seen` object mein har number aur uska index store karte hain; har element par check karte hain ki `target - nums[i]` pehle se `seen` mein hai ya nahi — milte hi dono indices return kar dete hain.

### 60. [JP24. Capitalize First Letter of Each Word](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP24%20-%20Capitalize%20First%20Letter%20of%20Each%20Word.md)
Split the sentence by space (`" "`), capitalize `word[0].toUpperCase() + word.slice(1)` for each word, and join them back with `" "`.

**Hindi Recall:** String ko `" "` se `split()` karke har word ka pehla letter `toUpperCase()` aur baaki `slice(1)` se jodte hain, fir `join(" ")` se sentence bana dete hain.

### 61. [JP25. Custom Polyfill for `Array.prototype.myMap` and `myFilter`](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP25%20-%20Custom%20Polyfill%20for%20myMap%20and%20myFilter.md)
Create a `result` array, loop through `this` (the calling array), invoke the callback `(this[i], i, this)`, and push either the transformed value (`myMap`) or elements passing the condition (`myFilter`).

**Hindi Recall:** `Array.prototype` par custom `myMap` aur `myFilter` banakar `this` par loop chalate hain: `myMap` har transformed item ko push karta hai aur `myFilter` sirf condition pass karne wale items ko.

### 62. [JP26. Custom `Promise.all` Implementation](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP26%20-%20Custom%20Promise.all%20Implementation.md)
Return a new `Promise` that tracks a `results` array and `completed` counter. Wrap each item in `Promise.resolve(p)`: store its value at the original index `i`, resolve when `completed === promises.length`, and reject immediately if any promise fails.

**Hindi Recall:** Har promise ko `Promise.resolve()` se chalakar uska result original index par save karte hain; jab sab complete ho jaayein toh `results` resolve karte hain, aur koi ek fail ho toh turant `reject` kar dete hain.

### 63. [JP27. Group Array of Objects by Property (`groupBy`)](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP27%20-%20Group%20Array%20of%20Objects%20by%20Property.md)
Use `reduce()` (or a `for` loop) with an accumulator object `acc`. For each item, check `item[key]`; if that group key doesn't exist yet, initialize `acc[groupKey] = []`, then push the item.

**Hindi Recall:** `reduce()` ki madad se har object ki `item[key]` value ko group key banate hain aur us array mein matching objects push karke grouped object return karte hain.

### 64. [JP28. Find Longest Word in a Sentence](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP28%20-%20Find%20Longest%20Word%20in%20a%20Sentence.md)
Split the sentence into words using `split(" ")`, track `longest = ""`, and update `longest` whenever `word.length > longest.length`.

**Hindi Recall:** Sentence ko `" "` se `split()` karke loop chalate hain aur jis word ki `length` sabse zyada ho use `longest` mein store kar lete hain.

### 65. [JP29. Chunk an Array into Smaller Arrays](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP29%20-%20Chunk%20an%20Array%20into%20Smaller%20Arrays.md)
Loop through the array incrementing by `size` (`i += size`) and push `arr.slice(i, i + size)` into the `result` array.

**Hindi Recall:** Loop ko `i += size` se badhakar har step par `arr.slice(i, i + size)` ko `result` array mein push karte jaate hain.

### 66. [JP30. Find Intersection of Two Arrays](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP30%20-%20Find%20Intersection%20of%20Two%20Arrays.md)
Store elements of the first array in a `Set`, then loop through the second array and collect elements that exist in the `Set` (removing them from the `Set` to avoid duplicates).

**Hindi Recall:** Pehle array ke elements `Set` mein daalte hain, fir doosre array par loop chalakar jo elements `Set` mein milte hain unhe `result` mein push karke `Set` se delete kar dete hain taaki duplicate na aayein.

### 67. [JP31. Rotate an Array by K Steps](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP31%20-%20Rotate%20an%20Array%20by%20K%20Steps.md)
Normalize `k = k % arr.length`, then slice the last `k` elements and concatenate them with the remaining first elements (`arr.slice(-k).concat(arr.slice(0, arr.length - k))`).

**Hindi Recall:** `k = k % arr.length` karke last `k` elements ko `slice()` se aage laate hain aur baaki elements ko peeche jod dete hain.

### 68. [JP32. Move All Zeros to End of Array](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP32%20-%20Move%20All%20Zeros%20to%20End%20of%20Array.md)
Keep a `pos` pointer starting at `0`. Loop through the array: whenever a non-zero element is found, swap it with `arr[pos]` and increment `pos`.

**Hindi Recall:** Ek `pos = 0` pointer rakhkar loop chalate hain: jab bhi non-zero number mile use `arr[pos]` se swap karke `pos++` karte hain, jisse saare zeros end mein chale jaate hain.

### 69. [JP33. Memoize Function Implementation (Caching)](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP33%20-%20Memoize%20Function%20Implementation.md)
Use a closure with a `cache` object. Generate a key from `JSON.stringify(args)`; if `key in cache`, return the cached result, otherwise compute, store in `cache`, and return it.

**Hindi Recall:** Closure mein `cache` object rakhkar arguments ki key banate hain; agar result pehle se `cache` mein hai toh wahi return kar dete hain, warna function run karke cache mein save kar lete hain.

### 70. [JP34. Infinite Currying (`sum(1)(2)(3)()`)](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP34%20-%20Infinite%20Currying.md)
Return an inner function that accumulates `a + b` when called with an argument `b`, and returns `a` when called with no argument (`b === undefined`).

**Hindi Recall:** Inner function return karte hain: jab tak naya argument `b` mile tab tak `sum(a + b)` return hota rehta hai, aur khali call `()` par final `a` return ho jaata hai.

### 71. [JP35. Custom Polyfills for `call`, `apply` and `bind`](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP35%20-%20Custom%20Polyfills%20for%20call%2C%20apply%20and%20bind.md)
Attach the function temporarily as a property on the `context` object (`context.fn = this`), invoke it with the arguments, delete the temporary property, and return the result.

**Hindi Recall:** `context` par temporary `Symbol` key se function attach karke call karte hain aur fir key delete kar dete hain; `myBind` ek naya function return karta hai jo baad mein args ke saath chalta hai.

### 72. [JP36. Retry Async API Call N Times](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP36%20-%20Retry%20Async%20API%20Call%20N%20Times.md)
Write an `async` function that runs `await fn()` inside `try-catch`. If it fails and `retries > 0`, recursively call `retry(fn, retries - 1)`; otherwise throw the error.

**Hindi Recall:** `try-catch` mein `await fn()` chalate hain; agar error aaye aur `retries > 0` ho toh recursively `retry(fn, retries - 1)` call karte hain, warna error throw kar dete hain.

### 73. [JP37. Flatten a Nested Object](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP37%20-%20Flatten%20a%20Nested%20Object.md)
Use recursion passing a `prefix` key. For each key, build `newKey = prefix ? prefix + "." + key : key`; if the value is a nested plain object, recurse, otherwise assign `result[newKey] = value`.

**Hindi Recall:** Recursion aur `prefix` key ki madad se nested objects ko dot-notation keys (jaise `"a.b.c": 1`) mein flatten karte hain.

### 74. [JP38. Armstrong Number & Sum of Digits](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP38%20-%20Armstrong%20Number%20and%20Sum%20of%20Digits.md)
Extract each digit using `num % 10` and `Math.floor(num / 10)` in a `while` loop. For **Sum of Digits**, add each digit; for **Armstrong Number**, raise each digit to the power of the total digit count and compare with the original number.

**Hindi Recall:** `while` loop mein `temp % 10` se last digit nikaal kar uski power (`digits` count) sum mein jodte hain aur `Math.floor(temp / 10)` se number chhota karte hain; agar `sum === num` ho toh Armstrong number hai.

### 75. [JP39. Sort Array of Objects by Property](../Frontend/Answers/01%20-%20JavaScript/JS%20Practical/JP39%20-%20Sort%20Array%20of%20Objects%20by%20Property.md)
Use `[...arr].sort()` (copying first so the original array isn't mutated) with a comparator that compares `a[key]` and `b[key]` (using subtraction for numbers or `localeCompare` for strings).

**Hindi Recall:** `[...arr]` se copy banakar `.sort()` mein property ke type ke hisaab se string ke liye `localeCompare()` aur numbers ke liye `a[key] - b[key]` use karte hain.

## 02 - React.js

### 76. [RC01. What is React and Why Use React?](../Frontend/Answers/02%20-%20React.js/RC01%20-%20What%20is%20React%20and%20Why%20Use%20React.md)
**React** is a JS library for building reusable UI components and fast single-page applications (SPAs).

**Hindi Recall:** React ek JavaScript library hai jo reusable UI components aur fast Single Page Applications (SPAs) banane ke liye use hoti hai. Virtual DOM ki wajah se React sirf badla hua UI part update karta hai, poora page reload nahi hota.

### 77. [RC02. What is SPA (Single Page Application)?](../Frontend/Answers/02%20-%20React.js/RC02%20-%20What%20is%20SPA%20(Single%20Page%20Application).md)
**SPA (Single Page Application)** is a web app that loads a single HTML page and updates the content dynamically without page reload.

**Hindi Recall:** SPA ek aisi web app hai jo sirf ek HTML page load karti hai aur bina page reload kiye JavaScript se content dynamically update karti hai (jaise Gmail, React apps).

### 78. [RC03. What is JSX and Why Use JSX?](../Frontend/Answers/02%20-%20React.js/RC03%20-%20What%20is%20JSX%20and%20Why%20Use%20JSX.md)
**JSX** is a JavaScript syntax extension used in React that allows us to write HTML-like code inside JS.

**Hindi Recall:** JSX ek JavaScript syntax extension hai jo JS ke andar HTML-like code likhne deta hai. Yeh padhne/likhne mein aasaan hai aur `{ }` ke andar variables ya expressions daal kar dynamic UI banata hai.

### 79. [RC04. What is Props and Why Use Props?](../Frontend/Answers/02%20-%20React.js/RC04%20-%20What%20is%20Props%20and%20Why%20Use%20Props.md)
**Props** (short for "properties") are used to pass data from a parent component to a child component in React.
- Props is **read-only**, meaning child components cannot modify props.
- **Data flow:** Supports one-way data binding (`parent -> child`).

**Hindi Recall:** Props (properties) parent component se child component ko data pass karne ke liye use hote hain. Yeh read-only hote hain (one-way data flow: `parent -> child`) aur components ko reusable aur dynamic banate hain.

### 80. [RC05. What is State and Why Use State in React?](../Frontend/Answers/02%20-%20React.js/RC05%20-%20What%20is%20State%20and%20Why%20Use%20State%20in%20React.md)
A **state** is an object that holds data that can change over time and affect the behavior of the component.
- State is **mutable** (changeable via its setter function).
- When state changes, the component **re-renders**.

**Hindi Recall:** State component ka internal data hota hai jo time ke saath badal sakta hai. State change hone par component automatically re-render hota hai, jisse UI user actions ke hisaab se dynamic banti hai.

### 81. [RC06. Virtual DOM vs Real DOM and How Virtual DOM Works](../Frontend/Answers/02%20-%20React.js/RC06%20-%20Virtual%20DOM%20vs%20Real%20DOM%20and%20How%20Virtual%20DOM%20Works.md)
- **Virtual DOM:** Virtual DOM is a lightweight copy of the real DOM that React stores in memory. React updates this first, compares it with the previous one (diffing), and then efficiently updates only the changed parts in the real DOM.
- **Real DOM:** Real DOM is a tree-like structure in the browser that represents all the HTML elements of a webpage.

**Hindi Recall:** **Real DOM** browser ka HTML tree hai jisko direct update karna slow hota hai. **Virtual DOM** memory mein Real DOM ki lightweight copy hai—React pehle usse compare (diff) karke sirf badle hue part ko Real DOM mein update karta hai.

### 82. [RC07. Function Component vs Class Component and Why Use Function Component?](../Frontend/Answers/02%20-%20React.js/RC07%20-%20Function%20Component%20vs%20Class%20Component%20and%20Why%20Use%20Function%20Component.md)
- **Function Component:** A function component is a JS function that returns JSX and uses React Hooks to manage state and side effects.
- **Class Component:** A class component is a JS class that extends `React.Component` and uses state, props, and lifecycle methods to manage and render the UI.

**Hindi Recall:** Function Component ek simple JS function hai jo JSX return karta hai aur Hooks use karta hai. Class Component `React.Component` extend karta hai. Function Component kam code, Hooks support, no `this` keyword, aur better readability ki wajah se use karte hain.

### 83. [RC08. What is React Lifecycle and Its 3 Phases?](../Frontend/Answers/02%20-%20React.js/RC08%20-%20What%20is%20React%20Lifecycle%20and%20Its%203%20Phases.md)
**React lifecycle** is the process of how a component is created, updated, and removed from the UI.

**Lifecycle Phases (3 phases):**
1. **Mounting:** Component is created and added to the DOM.
2. **Updating:** Component re-renders when state or props change.
3. **Unmounting:** Component is removed from the DOM.

**Lifecycle with `useEffect` (Functional Components):**
In functional components, React lifecycle is handled using `useEffect`:

```javascript
// 1. Mounting — runs once when component loads:
useEffect(() => {
  console.log("Component mounted");
}, []);

// 2. Updating — runs on initial mount AND whenever `state` changes:
useEffect(() => {
  console.log("State changed:", state);
}, [state]);

// 3. Unmounting — runs when component is removed:
useEffect(() => {
  return () => {
    console.log("Component unmounted");
  };
}, []);
```

**Hindi Recall:** React lifecycle mein 3 phases hote hain: **Mounting** (DOM mein add hona), **Updating** (state/props badalne par re-render), aur **Unmounting** (DOM se remove hona). Functional components mein yeh teeno `useEffect` hook se handle hote hain.

### 84. [RC09. Why does a component re-render when state or props change?](../Frontend/Answers/02%20-%20React.js/RC09%20-%20Why%20does%20a%20component%20re-render%20when%20state%20or%20props%20change.md)
A component re-renders when state or props change because React needs to update the UI with the new data. New data means updated values of state or props.

**Hindi Recall:** Jab state ya props badalte hain toh component ke paas naya data aata hai—isliye UI ko naye data ke hisaab se update karne ke liye React component ko re-render karta hai.

### 85. [RC10. Controlled vs Uncontrolled Component and Form Inputs in React](../Frontend/Answers/02%20-%20React.js/RC10%20-%20Controlled%20vs%20Uncontrolled%20Component%20and%20Form%20Inputs%20in%20React.md)
- **Controlled Component (`useState`):** A form element whose value is controlled by React state.
- **Uncontrolled Component (`useRef`):** A form element whose value is managed by the DOM, accessed by React via `useRef` when needed.
- **Controlled component** -> React manages | **Uncontrolled** -> DOM manages.

**Hindi Recall:** Controlled component mein input ki value React `useState` + `onChange` se control hoti hai. Uncontrolled component mein DOM khud value manage karta hai aur zaroorat padne par `useRef` se value padhte hain.

### 86. [RC11. What is Lifting State Up?](../Frontend/Answers/02%20-%20React.js/RC11%20-%20What%20is%20Lifting%20State%20Up.md)
**Lifting state up** means moving state from a child component to its parent component using props, so multiple sibling components can share and stay in sync with the same data.

**Hindi Recall:** Lifting state up ka matlab child component ki state ko uske parent component mein le jaana aur props se share karna, taaki sibling components same data sync mein use kar sakein.

### 87. [RC12. What is React.memo and How Does It Work?](../Frontend/Answers/02%20-%20React.js/RC12%20-%20What%20is%20React.memo%20and%20How%20Does%20It%20Work.md)
`React.memo` is a Higher-Order Component (HOC) that memoizes a component. It prevents re-render if props haven't changed (using shallow comparison).
- **Purpose:** Component optimization — skip unnecessary re-renders.

**Hindi Recall:** `React.memo` ek HOC hai jo component ko memoize karta hai—agar props change nahi hue toh parent ke re-render hone par bhi child component re-render nahi hota.

### 88. [RC13. How to do performance optimization in React?](../Frontend/Answers/02%20-%20React.js/RC13%20-%20How%20to%20performance%20optimization%20in%20React.md)
To optimize performance in React and avoid unnecessary re-renders or slow initial loads, use:
1. **`useMemo`** — memoizes expensive computed values
2. **`useCallback`** — memoizes function references
3. **`React.memo`** — prevents unnecessary child component re-renders when props haven't changed
4. **Lazy Loading** (`React.lazy` + `Suspense`) — loads heavy components/images only when needed

**Hindi Recall:** React performance optimize karne ke 4 main tarike hain: `useMemo` (values), `useCallback` (functions), `React.memo` (components), aur **Lazy Loading** (heavy components/images zaroorat par load karna).

### 89. [RC14. What is Lazy Loading?](../Frontend/Answers/02%20-%20React.js/RC14%20-%20What%20is%20Lazy%20Loading.md)
**Lazy loading** is a technique where data or components are loaded only when they are needed, not at the initial load.

**Use Cases:**
- To load heavy components (charts, modals, admin dashboards via `React.lazy` + `Suspense`)
- To load images (`<img loading="lazy" />`)

**Hindi Recall:** Lazy Loading mein heavy components ya images ko shuru mein load karne ke bajay tabhi load karte hain jab unki zaroorat hoti hai—jisse initial page load fast ho jaata hai.

### 90. [RC15. How to call API in React?](../Frontend/Answers/02%20-%20React.js/RC15%20-%20How%20to%20call%20API%20in%20React.md)
We usually call APIs in React using **`useEffect`** with **`fetch`** or **`axios`** (and in modern production apps, libraries like TanStack Query / RTK Query for caching).

**Hindi Recall:** React mein APIs usually `useEffect` hook ke andar `fetch` ya `axios` se call karte hain, aur saath mein `loading` aur `error` state handle karte hain.

### 91. [RC16. What is HOC (Higher-Order Component) and Why Use It?](../Frontend/Answers/02%20-%20React.js/RC16%20-%20What%20is%20HOC%20(Higher-Order%20Component)%20and%20Why%20Use%20It.md)
A **Higher-Order Component (HOC)** is a function that takes a component and returns a new enhanced component.

**Hindi Recall:** HOC ek function hai jo ek component ko input lekar naya enhanced component return karta hai—multiple components mein common logic (jaise Auth check) reuse karne ke liye use hota hai.

### 92. [RC17. What is Pure Component and Why Use It?](../Frontend/Answers/02%20-%20React.js/RC17%20-%20What%20is%20Pure%20Component%20and%20Why%20Use%20It.md)
A **Pure Component** is a component that only re-renders when its props or state change (using shallow comparison).
Pure components in React are of two types:
1. **Class-based** -> using `React.PureComponent`
2. **Functional** -> using `React.memo`

**Hindi Recall:** Pure Component tabhi re-render hota hai jab uske props ya state change hon (class mein `React.PureComponent` aur function mein `React.memo` se banta hai), jisse unnecessary re-renders rukte hain aur performance badhti hai.

### 93. [RC18. What is Fragment in React?](../Frontend/Answers/02%20-%20React.js/RC18%20-%20What%20is%20Fragment%20in%20React.md)
A **Fragment** (`<>...</>` or `<React.Fragment>`) in React groups multiple elements without adding extra DOM nodes.

**Hindi Recall:** Fragment (`<>...</>`) multiple elements ko group karta hai bina extra `<div>` DOM node add kiye—jisse DOM clean rehta hai aur CSS layouts break nahi hote.

### 94. [RC19. What is React Fiber?](../Frontend/Answers/02%20-%20React.js/RC19%20-%20What%20is%20React%20Fiber.md)
**React Fiber** is the new rendering engine of React (introduced in React 16).
- Rendering is **asynchronous** (interruptible).
- It renders components in **small chunks** (units of work), allowing React to pause low-priority updates so high-priority user interactions (typing, clicks, animations) stay smooth at 60fps.

**Hindi Recall:** React Fiber React ka modern rendering engine hai jo asynchronous hai aur rendering ko chhote chunks mein tod kar karta hai, taaki heavy renders ke beech user clicks/typing lag na hon.

### 95. [RC20. What is Reconciliation?](../Frontend/Answers/02%20-%20React.js/RC20%20-%20What%20is%20Reconciliation.md)
**Reconciliation** is the process React uses to compare the old UI (previous Virtual DOM) with the new UI (updated Virtual DOM) and update **only** what changed in the Real DOM.

**Hindi Recall:** Reconciliation woh process hai jismein React purane Virtual DOM ko naye Virtual DOM se compare (diff) karta hai aur sirf badle hue part ko Real DOM mein update karta hai.

### 96. [RC21. What is React Router, Link vs <a> and useNavigate?](../Frontend/Answers/02%20-%20React.js/RC21%20-%20What%20is%20React%20Router%2C%20Link%20and%20useNavigate.md)
**React Router** handles client-side routing in React SPAs.
- **`Link` vs `<a>`:** `Link` is used for client-side navigation in React **without page reload**, while the `<a>` tag reloads the entire page.
- **Why use `Link` instead of `<a>` in React?** `Link` enables instant client-side navigation without refreshing the page (preserving React state and avoiding re-downloading JS/CSS).
- **`useNavigate()`:** Programmatic navigation hook (e.g., redirect to `/dashboard` after login).

**Hindi Recall:** React mein `<a>` tag poora page reload karta hai, jabki `<Link>` bina page refresh kiye client-side navigation karta hai. Code ke andar redirect karne ke liye `useNavigate()` hook use karte hain.

### 97. [RC22. List & Key (Why Index as Key is Bad), Components, Error Boundaries and Suspense](../Frontend/Answers/02%20-%20React.js/RC22%20-%20React%20Keys%20(Why%20Index%20as%20Key%20is%20Bad)%2C%20Error%20Boundaries%20and%20Suspense.md)
- **Components in React:** Components are the core building blocks of the UI, created in two main ways: **Function Component** (modern way) and **Class Component** (older way).
- **List & Key:** **List** is used to show multiple items (`map()`), and **Key** is a unique identifier (`item.id`) for each item so React's Reconciliation tracks updates accurately. Never use array `index` as `key` on dynamic lists (causes state bugs on insert/delete/sort).
- **Error Boundaries & `<Suspense>`:** Error Boundaries catch render errors in child components and show a fallback UI; `<Suspense>` shows a loading fallback for lazy-loaded components.

**Hindi Recall:** Components UI ke building blocks hain (Function/Class). List render karte waqt har item ko unique `key` (`item.id`) dena zaroori hai (`index` nahi). Error Boundary crash pakadta hai aur Suspense lazy loading spinner dikhata hai.

## 02 - React.js / Hooks

### 98. [HK01. What is Hooks in React?](../Frontend/Answers/02%20-%20React.js/Hooks/HK01%20-%20What%20is%20Hooks%20in%20React.md)
**Hooks** are functions that allow functional components to have state, lifecycle methods, and other React features without using classes.

**Hindi Recall:** Hooks aise functions hain jo functional components mein bina class likhe state, lifecycle aur React features use karne dete hain (jaise `useState`, `useEffect`, `useContext`, `useMemo`, `useCallback`).

### 99. [HK02. What is useState?](../Frontend/Answers/02%20-%20React.js/Hooks/HK02%20-%20What%20is%20useState.md)
`useState` is a hook that allows you to add state in a functional component.
It returns an array with 2 items:
- **1st:** Current value
- **2nd:** A function to update the current value
- **`initialValue`:** The starting value of the state (accepts any data type).

**Syntax & Example:**
```javascript
const [state, setState] = useState(initialValue);

// Example:
const [count, setCount] = useState(0);
// Functional update when depending on previous state:
setCount((prev) => prev + 1);
```

**Hindi Recall:** `useState` functional component mein state add karne ka hook hai. Yeh 2 cheezein return karta hai: `[currentValue, updateFunction]`, aur `initialValue` mein koi bhi data type pass kar sakte hain.

### 100. [HK03. What is `useEffect`, Side Effects and Dependency Array?](../Frontend/Answers/02%20-%20React.js/Hooks/HK03%20-%20What%20is%20useEffect%2C%20Side%20Effects%20and%20Dependency%20Array.md)
`useEffect` is a React Hook that allows functional components to perform **side effects** and manage lifecycle behavior after rendering.

**What are side effects?**
Side effects are actions that happen after rendering, such as:
1. API calls
2. Direct DOM manipulation
3. Using Timers/Interval — `setTimeout` / `setInterval`
4. Subscriptions

**Dependency array in `useEffect`:**
Dependency array controls **when** the effect runs:
1. **Empty (`[]`)** -> runs **once** after first render (Mounting)
2. **With value (`[state]`)** -> runs when that value changes (Updating)
3. **No array** -> runs on **every render**

**Hindi Recall:** `useEffect` functional components mein rendering ke baad **side effects** (API calls, DOM manipulation, timers, subscriptions) aur lifecycle handle karne ke liye use hota hai. Dependency array: empty `[]` (sirf first render par), `[value]` (value change par), aur no array (har render par chalta hai).

### 101. [HK04. What is useRef, Does It Re-render and useState vs useRef?](../Frontend/Answers/02%20-%20React.js/Hooks/HK04%20-%20What%20is%20useRef%2C%20Does%20It%20Re-render%20and%20useState%20vs%20useRef.md)
`useRef` is a React Hook that allows you to persist a value across renders without causing re-renders and also to access DOM elements directly.
- **Does `useRef` cause re-render?** **No**, `useRef` does not cause a re-render when its value changes.

**Hindi Recall:** `useState` update hone par re-render karta hai (async update, UI state ke liye), jabki `useRef` bina re-render kiye turant (sync) update hota hai aur `ref.current` se direct DOM element (focus/scroll) access karne ke kaam aata hai.

### 102. [HK05. What is `useContext`, Why and How to Use It?](../Frontend/Answers/02%20-%20React.js/Hooks/HK05%20-%20What%20is%20useContext%2C%20Why%20and%20How%20to%20Use%20It.md)
`useContext` is a React hook used to share data globally between components without **prop drilling** (`parent -> child -> grandchild`).

**What problem does `useContext` solve?**
- `useContext` solves the problem of **prop drilling** (passing data down through multiple intermediate components that do not need it).

**Hindi Recall:** `useContext` React hook global data (jaise theme ya auth user) ko components ke beech bina **prop drilling** (`parent -> child -> grandchild`) ke share karne ke liye use hota hai. Pehle `createContext` se context banate hain, fir `Provider` se wrap karte hain, aur child mein `useContext` se data access karte hain.

### 103. [HK06. What is useReducer and When-Why to Use It?](../Frontend/Answers/02%20-%20React.js/Hooks/HK06%20-%20What%20is%20useReducer%20and%20When-Why%20to%20Use%20It.md)
`useReducer` is a React hook used to manage complex state logic using **actions** and **reducer** functions. It is similar to Redux.

**When/why should we use `useReducer`?**
1. When state has multiple related values
2. When state updates are complex
3. When the next state depends on the previous state

**Hindi Recall:** `useReducer` complex state logic ko actions aur reducer function ke through manage karne ka hook hai (Redux jaisa). Jab state mein multiple related values hon ya next state previous state par depend kare, tab yeh best hai.

### 104. [HK07. `useMemo` vs `useCallback` (with Real-World Examples)](../Frontend/Answers/02%20-%20React.js/Hooks/HK07%20-%20useMemo%20vs%20useCallback%20(with%20Real-World%20Examples).md)
`useMemo` and `useCallback` are React hooks used for performance optimization:
- **`useMemo` -> memoizes values:** Memoizes the result of an expensive calculation so it only recomputes when its dependencies change, avoiding unnecessary recalculation.
- **`useCallback` -> memoizes functions:** Stores a function and returns the same function reference across renders (unless dependencies change), which helps improve performance when passing callbacks to child components.

**Hindi Recall:** `useMemo` expensive calculation ka **result (value)** memoize karta hai (jaise table filter/sort ya API response transform karna), jabki `useCallback` **function reference** ko stable rakhta hai (jaise edit/delete handlers reusable child components ko pass karna ya `useEffect` mein fetch function use karna).

### 105. [HK08. What is Custom Hook, Why Use It and Examples?](../Frontend/Answers/02%20-%20React.js/Hooks/HK08%20-%20What%20is%20Custom%20Hook%2C%20Why%20Use%20It%20and%20Examples.md)
A **Custom Hook** is a reusable function in React (starting with `use`) that allows you to use built-in hooks (like `useState`, `useEffect`) and share logic across components.
- **Why use Custom Hook?** To reuse logic and simplify components.
- **Have you used custom hooks?** Yes—for example, `useFetch` (API fetching + loading/error) and `useToggle` (boolean modal/dropdown state).

**Hindi Recall:** Custom Hook ek reusable `use...` function hai jo built-in hooks (`useState`, `useEffect`) ko wrap karke components ke beech logic share karta hai—jaise `useFetch` aur `useToggle`.

## 02 - React.js / New React

### 106. [RN01. React 19 New Features (`ref` as Prop, Actions, Metadata & React Compiler)](../Frontend/Answers/02%20-%20React.js/New%20React/RN01%20-%20React%2019%20New%20Features%20(ref%20as%20Prop%2C%20Metadata%2C%20Actions%20%26%20React%20Compiler).md)
**React 19** simplifies state updates, forms, refs, and performance with several built-in improvements:
1. **`ref` as a regular prop:** Function components can now accept `ref` directly as a prop — `forwardRef` is no longer needed in most cases. Refs can also return a **cleanup function**.
2. **Actions (`<form action={...}>`):** Async functions can be passed directly to `<form action={fn}>` or `useTransition`, with automatic pending state and error handling.
3. **`<Context>` as a Provider:** You can render `<ThemeContext value="dark">` directly instead of `<ThemeContext.Provider value="dark">`.
4. **Native Document Metadata:** `<title>`, `<meta>`, and `<link>` tags rendered inside components are automatically hoisted to `<head>`.
5. **React Compiler (opt-in):** Automatically memoizes components and values at build time, reducing the need for manual `useMemo`, `useCallback`, and `React.memo`.

**Hindi Recall:** **React 19** mein ab `forwardRef` ki zaroorat nahi (seedha `ref` prop ki tarah pass hota hai), `<Context.Provider>` ki jagah seedha `<Context value={...}>` likh sakte hain, `<form action={asyncFn}>` built-in hai, `<title>`/`<meta>` tags automatic `<head>` mein chale jaate hain, aur **React Compiler** automatic memoization kar deta hai.

### 107. [RN02. React 19 Hooks (`useActionState`, `useFormStatus`, `useOptimistic` & `use()`)](../Frontend/Answers/02%20-%20React.js/New%20React/RN02%20-%20React%2019%20Hooks%20(useActionState%2C%20useFormStatus%2C%20useOptimistic%20and%20use).md)
React 19 introduced new hooks/APIs specifically designed for **forms, async actions, optimistic UI, and reading resources**:

1. **`useActionState(fn, initialState)`:**
   - Manages form/action state automatically and returns `[state, formAction, isPending]`.
   - Replaces manual `loading`, `error`, and `data` state boilerplate for form submissions.
2. **`useFormStatus()`** (from `react-dom`):
   - Lets a child component (like a `<SubmitButton />`) read the `pending` status of its parent `<form>` without prop drilling.
3. **`useOptimistic(state, updateFn)`:**
   - Shows an **optimistic (instant) UI update** while an async request is in flight, and automatically reverts if the request fails.
4. **`use(resource)` API:**
   - Reads a **Promise** (integrating with `<Suspense>`) or **Context** — and unlike normal hooks, `use()` can be called **conditionally** inside `if` blocks or loops.

**Hindi Recall:** React 19 ke 4 main hooks/APIs: **`useActionState`** form submission ka `state` aur `isPending` handle karta hai; **`useFormStatus`** child button ko parent `<form>` ka `pending` status deta hai; **`useOptimistic`** API complete hone se pehle instant UI update dikhata hai; aur **`use()`** Promise (Suspense ke saath) ya Context ko conditionally bhi read kar sakta hai.

### 108. [RN03. React Compiler and Automatic Memoization (React 19)](../Frontend/Answers/02%20-%20React.js/New%20React/RN03%20-%20React%20Compiler%20and%20Automatic%20Memoization%20(React%2019).md)
The **React Compiler** is an opt-in build-time compiler introduced for React 19 that **automatically memoizes** components, values, and callbacks so developers don't have to manually wrap everything in `useMemo`, `useCallback`, and `React.memo`.

**Hindi Recall:** **React Compiler** ek build-time tool hai jo React 19 mein components aur values ko **automatically memoize** kar deta hai. Isse baar-baar manually `useMemo`, `useCallback`, aur `React.memo` lagane ki zaroorat kam ho jaati hai, bas code ko **Rules of React** follow karna hota hai (pure components, no direct mutation).

### 109. [RN04. React 19 Actions, Ref Cleanup & Asset Loading (`preload`, `preinit`)](../Frontend/Answers/02%20-%20React.js/New%20React/RN04%20-%20React%2019%20Actions%2C%20Ref%20Cleanup%20%26%20Asset%20Loading%20(preload%2C%20preinit).md)
Beyond new hooks, React 19 upgrades how async transitions, refs, and assets work:
1. **Async Actions in `useTransition`:** `startTransition(async () => { ... })` now supports `async` functions directly and tracks `isPending` automatically until the async work finishes.
2. **Ref Cleanup Functions:** `ref` callbacks can return a cleanup function that runs when the element unmounts (just like `useEffect` cleanup).
3. **Resource Preloading APIs (`react-dom`):** Built-in helpers like `preload`, `preinit`, `prefetchDNS`, and `preconnect` let React load fonts, stylesheets, and scripts early for faster rendering.
4. **Stylesheet & Async Script Support:** React 19 deduplicates async `<script>` tags and manages `<link rel="stylesheet" precedence="...">` ordering automatically.

**Hindi Recall:** React 19 mein `useTransition` ab seedha `async` functions support karta hai (`isPending` automatic track hota hai), `ref` callback se cleanup function return kar sakte hain, aur `react-dom` ke `preload` / `preinit` APIs se fonts, CSS aur scripts ko pehle load karke performance fast bana sakte hain.

### 110. [RN05. React Server Components (RSC) & Server Actions (`use client` / `use server`)](../Frontend/Answers/02%20-%20React.js/New%20React/RN05%20-%20React%20Server%20Components%20(RSC)%20and%20Server%20Actions%20(use%20client%2C%20use%20server).md)
**React Server Components (RSC)** run **only on the server** and send rendered UI (without their JavaScript bundle) to the client, reducing client bundle size and enabling direct backend/database access. **Server Actions** (`"use server"`) are async functions that run on the server and can be called directly from Client Components or `<form action={...}>`.

**Hindi Recall:** **React Server Components (RSC)** sirf server par run hote hain aur browser mein unka JavaScript bundle nahi jaata (direct DB access possible hota hai). Interactive UI ke liye **`"use client"`** aur server-side form mutations/functions ke liye **`"use server"`** (Server Actions) use hota hai.

### 111. [RN06. Concurrent Rendering, Automatic Batching & `useTransition` / `useDeferredValue`](../Frontend/Answers/02%20-%20React.js/New%20React/RN06%20-%20Concurrent%20Rendering%2C%20Automatic%20Batching%20and%20Transitions.md)
Modern React (18 & 19) uses **Concurrent Rendering**, allowing React to interrupt low-priority UI updates so urgent user interactions (typing, clicking) stay smooth:
1. **Automatic Batching:** Multiple `setState` calls inside `setTimeout`, Promises, or native event handlers are automatically batched into a **single re-render** (not just inside React event handlers).
2. **`useTransition` / `startTransition`:** Marks a state update as **non-urgent** (e.g., filtering a huge list or switching tabs) so typing stays responsive; in React 19, `startTransition` also supports **`async` functions**.
3. **`useDeferredValue(value, initialValue)`:** Defers updating a derived value (like search results) until urgent renders finish; React 19 added an optional `initialValue` parameter for the initial render.

**Hindi Recall:** Modern React mein **Automatic Batching** Promises aur `setTimeout` ke andar bhi multiple state updates ko ek hi render mein batch karta hai. **`useTransition`** non-urgent updates (jaise heavy list filter) ko background mein run karta hai (React 19 mein async support ke saath), aur **`useDeferredValue`** slow UI updates ko defer karke typing smooth rakhta hai.

### 112. [RN07. Modern React Hooks (`useId`, `useSyncExternalStore`, `useInsertionEffect`) & Error Handling](../Frontend/Answers/02%20-%20React.js/New%20React/RN07%20-%20Modern%20React%20Hooks%20(useId%2C%20useSyncExternalStore)%20and%20Error%20Handling.md)
Alongside React 19 hooks, modern React includes specialized hooks and better root error handling:
1. **`useId()`:** Generates unique, deterministic IDs that match between server (SSR) and client hydration — ideal for `<label htmlFor={id}>` and `<input id={id}>`. Never use it for list `key`s.
2. **`useSyncExternalStore(subscribe, getSnapshot)`:** Safely subscribes to external non-React stores (browser APIs like `navigator.onLine`, Redux, Zustand) without **tearing** in concurrent rendering.
3. **`useInsertionEffect`:** Fires before DOM mutations; meant only for CSS-in-JS libraries to inject `<style>` tags before layout reads.
4. **React 19 Error Handling & Hydration Diffs:** `createRoot` supports `onUncaughtError`, `onCaughtError`, and `onRecoverableError`, plus React 19 prints a clear **single diff** for hydration mismatches instead of multiple vague warnings.

**Hindi Recall:** **`useId()`** SSR aur client hydration ke liye matching unique IDs banata hai (accessibility `htmlFor` ke liye); **`useSyncExternalStore`** external stores (Redux/browser APIs) ko concurrent mode mein safely read karta hai; aur React 19 mein `createRoot` par `onUncaughtError`/`onCaughtError` callbacks aur clean hydration mismatch diffs milte hain.

### 113. [RN08. React 19 Breaking Changes & Removed APIs (Migration Guide)](../Frontend/Answers/02%20-%20React.js/New%20React/RN08%20-%20React%2019%20Breaking%20Changes%20and%20Removed%20APIs%20(Migration%20Guide).md)
When upgrading to **React 19**, several legacy APIs and patterns were removed or changed:
1. **Removed `ReactDOM.render` & `ReactDOM.hydrate`:** Must use `createRoot` and `hydrateRoot` from `react-dom/client`.
2. **Removed `propTypes` and `defaultProps` on Function Components:** Use TypeScript interfaces and ES6 default parameters (`function Btn({ size = "md" })`) instead.
3. **Removed String Refs (`ref="myInput"`):** Replaced by callback refs or `useRef`.
4. **Removed `ReactDOM.findDOMNode`:** Use `useRef` directly on DOM elements.
5. **`useRef()` Requires an Argument in TypeScript:** Must pass an initial value like `useRef(null)` or `useRef<HTMLInputElement>(null)`.
6. **Removed Legacy Context (`contextTypes` / `getChildContext`):** Use `createContext` + `useContext` (or `use()`).

**Hindi Recall:** React 19 mein purane APIs hata diye gaye hain: `ReactDOM.render` ki jagah `createRoot`, `propTypes`/`defaultProps` (function components par) ki jagah TypeScript + default parameters, string refs aur `findDOMNode` ki jagah `useRef`, aur TypeScript mein `useRef(null)` mein initial argument dena zaroori hai.

## 02 - React.js / React Router

### 114. [RR01. `BrowserRouter` vs `HashRouter` vs `MemoryRouter`](../Frontend/Answers/02%20-%20React.js/React%20Router/RR01%20-%20BrowserRouter%20vs%20HashRouter%20vs%20MemoryRouter.md)
- **`BrowserRouter`:** Uses the HTML5 History API (`pushState`) for clean URLs like `example.com/profile`. Requires server fallback (`index.html`) for unknown paths on page refresh.
- **`HashRouter`:** Uses the URL hash (`example.com/#/profile`). The part after `#` is never sent to the server, so it works on static hosts without server config (worse for SEO).
- **`MemoryRouter`:** Keeps history in memory (no browser URL bar change) — mainly used in **unit tests** and React Native.

**Hindi Recall:** **`BrowserRouter`** clean URLs (`/profile`) deta hai (History API se, production mein server fallback chahiye); **`HashRouter`** `#` wale URLs (`/#/profile`) use karta hai (static hosting par bina config chalta hai); aur **`MemoryRouter`** URL bar change kiye bina memory mein routing rakhta hai (testing ke liye).

### 115. [RR02. `Routes`, `Route`, `Navigate` & `404` Wildcard Route](../Frontend/Answers/02%20-%20React.js/React%20Router/RR02%20-%20Routes%2C%20Route%2C%20Navigate%20and%20404%20Wildcard.md)
- **`<Routes>`:** Replaces v5 `<Switch>` and automatically picks the **best matching** `<Route>` (order doesn't matter like v5).
- **`<Route path="..." element={<Component />} />`:** Maps a URL path to a React element.
- **`<Navigate to="/login" replace />`:** Declarative redirect component (`replace` overwrites the current history entry so Back button doesn't loop).
- **404 Page (`path="*"`):** Catches any unmatched URL.

**Hindi Recall:** React Router v6+ mein `<Routes>` best matching `<Route>` select karta hai, `<Navigate replace />` declarative redirect karta hai, aur `path="*"` se **404 Not Found** page handle hota hai.

### 116. [RR03. Dynamic Routes (`:id`), `useParams` & `useSearchParams`](../Frontend/Answers/02%20-%20React.js/React%20Router/RR03%20-%20Dynamic%20Routes%2C%20useParams%20and%20useSearchParams.md)
- **Dynamic Routes (`:id`):** Define URL path parameters like `/users/:id` to render detail pages dynamically.
- **`useParams()`:** Hook that extracts route parameters (`const { id } = useParams()`).
- **`useSearchParams()`:** Hook that reads and updates URL query strings (`?page=2&sort=asc`), working like `useState` synced with the URL.

**Hindi Recall:** Dynamic URL parameters (`/users/:id`) ko read karne ke liye **`useParams()`** use hota hai, aur query strings (`?page=2`) ko read/update karne ke liye **`useSearchParams()`** use karte hain.

### 117. [RR04. Nested Routes, `<Outlet />` & `NavLink` Active Styling](../Frontend/Answers/02%20-%20React.js/React%20Router/RR04%20-%20Nested%20Routes%2C%20Outlet%20and%20NavLink.md)
- **Nested Routes & `<Outlet />`:** Let parent routes render shared layouts (Navbar, Sidebar) and place `<Outlet />` where the matched child route renders.
- **`NavLink` vs `Link`:** `NavLink` is a special `<Link>` that knows whether it is **active** (`isActive`), making it easy to highlight the current navigation tab.

**Hindi Recall:** **Nested Routes** mein parent layout (Sidebar/Navbar) ke andar **`<Outlet />`** lagate hain jahan child routes render hote hain. **`NavLink`** automatically `isActive` state deta hai jisse active menu link highlight kar sakte hain.

### 118. [RR05. Protected Routes & Role-Based Routing in React Router](../Frontend/Answers/02%20-%20React.js/React%20Router/RR05%20-%20Protected%20Routes%20and%20Role-Based%20Routing.md)
Create a wrapper route component that checks authentication (and optionally user role). If authenticated, render `<Outlet />` (or `children`); otherwise redirect using `<Navigate to="/login" state={{ from: location }} replace />`.

**Hindi Recall:** Protected routes mein ek wrapper component check karta hai ki user logged-in hai aur uska role valid hai ya nahi — agar nahi toh `<Navigate to="/login" replace />` se redirect kar deta hai, warna `<Outlet />` render karta hai.

### 119. [RR06. `useLocation`, Route State & Lazy-Loaded Routes](../Frontend/Answers/02%20-%20React.js/React%20Router/RR06%20-%20useLocation%2C%20Route%20State%20and%20Lazy-Loaded%20Routes.md)
- **`useLocation()`:** Returns the current location object (`pathname`, `search`, `hash`, `state`), useful for analytics, checking current path, or reading state passed via `<Link state={...}>` / `navigate(path, { state })`.
- **Lazy-Loaded Routes:** Combine `React.lazy()` and `<Suspense>` on `<Route>` elements so page bundles load only when the user visits that route.

**Hindi Recall:** **`useLocation()`** current URL ki details (`pathname`, `search`, `state`) deta hai, aur **`React.lazy()` + `<Suspense>`** se route-level code splitting hoti hai taaki heavy pages sirf visit karne par hi load hon.

## 03 - Next.js

### 120. [NA01. Route Handlers (route.ts) vs Server Actions](../Frontend/Answers/03%20-%20Next.js/NA01%20-%20Route%20Handlers%20(route.ts)%20vs%20Server%20Actions.md)
In Next.js App Router, both **Route Handlers** and **Server Actions** run backend code, but they solve different problems:
- **Server Actions (`"use server"`):** Best for **form submissions and UI mutations** called directly from your Next.js React components (supports `revalidatePath`, progressive enhancement, and `useActionState`).
- **Route Handlers (`app/api/.../route.ts`):** Standard REST endpoints (`GET`, `POST`, `PUT`, `DELETE`)—required for **Stripe/Razorpay webhooks**, **mobile apps / external clients**, **OAuth callbacks**, and **SSE streaming** (`GET /api/chat/stream`).

**Hindi Recall:** Apne Next.js UI se form submit ya data mutate karne ke liye **Server Actions** best hain. Lekin external webhooks (Stripe), mobile app APIs, OAuth callbacks, ya SSE streaming ke liye **Route Handlers (`route.ts`)** banate hain.

### 121. [NP01. Image, Font and Script Optimization (next-image, next-font)](../Frontend/Answers/03%20-%20Next.js/NP01%20-%20Image%2C%20Font%20and%20Script%20Optimization%20(next-image%2C%20next-font).md)
Next.js includes built-in components that dramatically improve **Core Web Vitals (LCP & CLS)**:
- **`next/image` (`<Image />`):** Automatically resizes images for the user's screen, converts to **WebP/AVIF**, lazy-loads below-the-fold images, and reserves exact `width`/`height` (preventing layout shift / CLS). Use `priority` on the above-the-fold hero image for fast LCP!
- **`next/font`:** Downloads Google Fonts at build time and self-hosts them with zero external Google network requests and zero font-flash / CLS.
- **`next/script`:** Controls when third-party scripts (Google Analytics, Stripe) load (`afterInteractive`, `lazyOnload`).

**Hindi Recall:** `<Image />` automatic WebP/AVIF conversion, lazy loading aur CLS prevention deta hai (hero image par `priority` lagayein). `next/font` Google Fonts ko build time par self-host karke zero layout shift deta hai.

### 122. [NR01. CSR vs SSR vs SSG vs ISR (When to Use Which)](../Frontend/Answers/03%20-%20Next.js/NR01%20-%20CSR%20vs%20SSR%20vs%20SSG%20vs%20ISR%20(When%20to%20Use%20Which).md)
Next.js supports four rendering strategies:
- **CSR (Client-Side Rendering):** The browser renders the page using JavaScript after receiving data from the server. Provides better performance after the initial load (best for private dashboards).
- **SSR (Server-Side Rendering):** The server renders the complete HTML and sends it to the browser on every request. Improves **SEO** and **initial load performance** (triggered by `cookies()`, `headers()`, or `force-dynamic`).
- **SSG (Static Site Generation):** The page is generated at **build time**. Best for **Blogs, Documentation sites, and Marketing pages**.
- **ISR (Incremental Static Regeneration):** Also creates static pages, but allows them to **update automatically after a certain time** without rebuilding the whole app. Best for **E-Commerce product pages and News websites**.

**Hindi Recall:** **SSG** build time par static HTML banata hai (blogs, docs, marketing pages), **ISR** static pages ko fixed time ke baad bina poora app rebuild kiye update karta hai (e-commerce products, news sites), **SSR** har request par server par HTML render karta hai (better SEO & initial load), aur **CSR** browser mein JS se page render karta hai.

### 123. [NX01. What is Next.js and Why Use It Over Plain React (CRA or Vite)](../Frontend/Answers/03%20-%20Next.js/NX01%20-%20What%20is%20Next.js%20and%20Why%20Use%20It%20Over%20Plain%20React%20(CRA%20or%20Vite).md)
Plain **React (Vite)** is a UI library that runs **Client-Side Rendering (CSR)**—the browser downloads an empty HTML shell + JS bundle and then fetches data, which hurts **SEO** and initial **LCP** speed. **Next.js** is a full-stack React framework that adds **Server-Side Rendering (SSR), Static Generation (SSG), Server Components, file-based routing, built-in API Route Handlers/Server Actions, and automatic image/font/code-splitting optimizations** out of the box.

**Hindi Recall:** Plain React sirf Client-Side Rendering deta hai jisse SEO aur initial load slow ho sakta hai. **Next.js** React ke upar full-stack framework hai jo **SSR/SSG, Server Components, File Routing, APIs aur Image/SEO optimization** built-in deta hai.

### 124. [NA02. Next.js Middleware (Auth Redirects, A-B Testing, Rate Limiting)](../Frontend/Answers/03%20-%20Next.js/NA02%20-%20Next.js%20Middleware%20(Auth%20Redirects%2C%20A-B%20Testing%2C%20Rate%20Limiting).md)
**`middleware.ts`** (placed at the root or `src/`) runs **before** a request completes—allowing you to redirect unauthenticated users, rewrite URLs for A/B testing or multi-tenancy (`subdomain.app.com`), add security headers, or run lightweight rate limiting. Use `export const config = { matcher: [...] }` so Middleware only runs on protected paths (skipping `_next/static`, images, and favicon).

**Hindi Recall:** `middleware.ts` request poori hone se pehle chalta hai—auth redirects, multi-tenant rewrites, aur headers ke liye use hota hai. Ismein heavy DB calls nahi karte, sirf fast cookie/JWT check karte hain aur `matcher` zaroor lagate hain.

### 125. [NP02. Metadata API, Dynamic OG Images, Sitemap and SEO in Next.js](../Frontend/Answers/03%20-%20Next.js/NP02%20-%20Metadata%20API%2C%20Dynamic%20OG%20Images%2C%20Sitemap%20and%20SEO%20in%20Next.js.md)
Next.js App Router replaces the old `<Head>` component with the **Metadata API**:
- **Static Metadata:** Export `export const metadata: Metadata = { title: "...", description: "..." }` in `layout.tsx` or `page.tsx`.
- **Dynamic Metadata (`generateMetadata`):** Async function in dynamic routes (`/blog/[slug]`) that fetches the post title/description from DB for SEO and social previews.
- **Built-in SEO Files:** Drop `sitemap.ts` and `robots.ts` in `app/` to auto-generate `/sitemap.xml` and `/robots.txt`, and `opengraph-image.tsx` (`ImageResponse`) to generate dynamic social share cards!

**Hindi Recall:** App Router mein `<Head>` ki jagah static `metadata` object ya dynamic `generateMetadata()` export karte hain. `sitemap.ts`, `robots.ts` aur `opengraph-image.tsx` se complete SEO built-in milta hai.

### 126. [NR02. Streaming SSR and React Suspense in Next.js](../Frontend/Answers/03%20-%20Next.js/NR02%20-%20Streaming%20SSR%20and%20React%20Suspense%20in%20Next.js.md)
In traditional SSR, if one slow API call (like `getRecommendations()`) takes 4 seconds, the **entire page** is blocked and the user sees a blank screen for 4 seconds. **Streaming SSR** breaks the HTML into chunks: Next.js immediately streams the fast shell (Navbar + Product Info) to the browser, while slow parts wrapped in **`<Suspense fallback={<Skeleton />}>`** stream in seamlessly as soon as their server data resolves—without blocking the rest of the page!

**Hindi Recall:** Normal SSR mein ek slow DB query poori page load ko rok deti hai. **Streaming SSR + `<Suspense>`** se fast part turant browser par stream ho jaata hai aur slow widget ready hone par baad mein fill hota hai.

### 127. [NX02. App Router vs Pages Router (File-Based Routing, Layouts, Templates)](../Frontend/Answers/03%20-%20Next.js/NX02%20-%20App%20Router%20vs%20Pages%20Router%20(File-Based%20Routing%2C%20Layouts%2C%20Templates).md)
**Pages Router** (`pages/about.tsx`) is the older Next.js architecture where every component was client-rendered/hydrated and data fetching used `getServerSideProps` / `getStaticProps`. **App Router** (`app/about/page.tsx`) is the modern React 18/19 architecture built on **React Server Components**, nested **`layout.tsx`** (preserves state across child route changes), **`loading.tsx`**, **`error.tsx`**, and **Streaming SSR**. Note that **`template.tsx`** looks like `layout.tsx`, except it **re-mounts** and resets state on every navigation (great for enter animations or per-page analytics).

**Hindi Recall:** Purana **Pages Router** `getServerSideProps` use karta tha, jabki naya **App Router** Server Components, nested `layout.tsx` (state preserve karta hai), `loading.tsx`, aur Streaming par chalta hai. `template.tsx` har navigation par re-mount hota hai.

### 128. [NA03. Authentication in Next.js (Auth.js, JWT, HttpOnly Cookies)](../Frontend/Answers/03%20-%20Next.js/NA03%20-%20Authentication%20in%20Next.js%20(Auth.js%2C%20JWT%2C%20HttpOnly%20Cookies).md)
In Next.js, store authentication tokens in **`HttpOnly`, `Secure`, `SameSite=Lax` cookies** (never `localStorage`, because Server Components and Middleware cannot read `localStorage` and `localStorage` is vulnerable to XSS!). You can either use **Auth.js (NextAuth)** / **Clerk** for OAuth (Google/GitHub) + Credentials, or connect to your custom Node.js/Express auth backend by forwarding/setting `HttpOnly` cookies via `cookies()` from `next/headers`.

**Hindi Recall:** Next.js mein auth ke liye `localStorage` nahi, balki **`HttpOnly` Cookies** use karte hain kyunki Server Components aur Middleware sirf cookies read kar sakte hain (aur XSS se bhi safe rehta hai). OAuth ke liye **Auth.js (NextAuth)** ya Clerk popular hain.

### 129. [NP03. Edge Runtime vs Node.js Runtime in Next.js](../Frontend/Answers/03%20-%20Next.js/NP03%20-%20Edge%20Runtime%20vs%20Node.js%20Runtime%20in%20Next.js.md)
Next.js supports two server runtimes (`export const runtime = "nodejs" | "edge"`):
- **Node.js Runtime (Default):** Full access to all Node.js APIs (`fs`, `crypto`, `child_process`), Prisma/Mongoose/PostgreSQL drivers, and npm packages.
- **Edge Runtime:** Lightweight V8-based runtime (Web Standard APIs only: `fetch`, `Request`, `Response`, `crypto.subtle`) that runs globally close to users with **near-zero cold starts**—used by `middleware.ts` by default, though Node.js middleware is also supported in newer Next.js versions.

**Hindi Recall:** **Node.js Runtime** (default) mein saare npm packages, `fs`, aur PostgreSQL/MongoDB drivers chalte hain. **Edge Runtime** ultra-fast global V8 hai (zero cold start), lekin usmein sirf Web APIs chalti hain (`fs` ya normal DB pools nahi).

### 130. [NR03. Data Fetching in Server Components and Request Memoization](../Frontend/Answers/03%20-%20Next.js/NR03%20-%20Data%20Fetching%20in%20Server%20Components%20and%20Request%20Memoization.md)
In App Router, Server Components are `async` functions—you can `await fetch(...)` or query PostgreSQL/MongoDB directly inside them with zero API route boilerplate. If two components on the same page (like `<Header />` and `<Profile />`) both call the exact same `fetch(url)` during one render pass, Next.js **automatically deduplicates** it via **Request Memoization** so only 1 network request runs. For direct DB/ORM queries (Prisma/Drizzle), wrap the function in React's **`cache()`** to get the same deduplication!

**Hindi Recall:** Server Components `async` hote hain—aap seedha `await fetch()` ya DB query chala sakte hain. Ek hi render mein duplicate `fetch()` calls ko Next.js **Request Memoization** se 1 baar hi chalata hai, aur DB queries ke liye React `cache()` use karte hain.

### 131. [NX03. Dynamic Routes, Catch-All Routes, Route Groups and Link Navigation](../Frontend/Answers/03%20-%20Next.js/NX03%20-%20Dynamic%20Routes%2C%20Catch-All%20Routes%2C%20Route%20Groups%20and%20Link%20Navigation.md)
Next.js App Router uses folder naming conventions for routing:
- **Dynamic Route (`app/blog/[slug]/page.tsx`):** Matches `/blog/hello`, receiving `params.slug`.
- **Catch-All (`[...slug]`):** Matches `/docs/a/b/c`; **Optional Catch-All (`[[...slug]]`)** also matches `/docs`.
- **Route Groups (`(auth)/login/page.tsx`):** Parentheses organize folders or share separate layouts **without** adding `(auth)` to the URL (`/login`).
- **Navigation:** Use `<Link href="/about">` for client-side prefetching & instant transitions, and `useRouter()` (`"use client"`) for programmatic redirects.

**Hindi Recall:** `[slug]` dynamic route banata hai, `[...slug]` catch-all, aur `(group)` folder URL mein dikhe bina routes organize/layout share karne deta hai. Navigation ke liye `<Link>` prefetching deta hai aur `useRouter()` programmatic redirect ke liye use hota hai.

### 132. [NA04. Parallel Routes (@slot) and Intercepting Routes (Modal Pattern)](../Frontend/Answers/03%20-%20Next.js/NA04%20-%20Parallel%20Routes%20(%40slot)%20and%20Intercepting%20Routes%20(Modal%20Pattern).md)
Two advanced App Router patterns power modern dashboards and Instagram-style modals:
- **Parallel Routes (`@analytics`, `@team`):** Render **multiple independent pages** simultaneously inside the same `layout.tsx`—each slot gets its own `loading.tsx` and `error.tsx`!
- **Intercepting Routes (`(.)photo/[id]`):** When a user clicks a photo card inside `/feed`, it opens as a **Modal** over `/feed` while changing the URL to `/photo/123`. If the user refreshes the page or shares the URL, Next.js renders the full standalone `/photo/123` page!

**Hindi Recall:** **Parallel Routes (`@slot`)** ek hi layout mein multiple independent sections (alag loading/error states ke saath) dikhate hain. **Intercepting Routes (`(.)`)** Instagram jaisa modal pattern banate hain—click par modal khulta hai, refresh par poora page!

### 133. [NP04. Hydration Mismatch Errors in Next.js (Causes and Fixes)](../Frontend/Answers/03%20-%20Next.js/NP04%20-%20Hydration%20Mismatch%20Errors%20in%20Next.js%20(Causes%20and%20Fixes).md)
**Hydration** is when React attaches event listeners to the server-rendered HTML in the browser. A **Hydration Mismatch Error** (*"Text content / Hydration failed because initial UI does not match what was rendered on the server"*) happens when a Client Component renders **different HTML on the server vs the first browser render**.
Common causes: `Date.now()`, `Math.random()`, reading `window` / `localStorage` during render, invalid HTML nesting (`<p>` inside `<p>` or `<div>` inside `<p>`), or browser extensions modifying the DOM.

**Hindi Recall:** Hydration Mismatch tab aata hai jab server HTML aur browser ka pehla render match na kare (jaise `Date.now()`, `Math.random()`, `localStorage` ya `<p>` ke andar `<div>`). Fix karne ke liye browser-only logic `useEffect` mein daalein ya `ssr: false` use karein.

### 134. [NR04. Next.js Caching Layers and Revalidation (revalidatePath, revalidateTag)](../Frontend/Answers/03%20-%20Next.js/NR04%20-%20Next.js%20Caching%20Layers%20and%20Revalidation%20(revalidatePath%2C%20revalidateTag).md)
Next.js has 4 caching layers, and knowing how to bust stale cache is a classic interview question:
1. **Request Memoization:** Deduplicates identical `fetch` calls during one render.
2. **Data Cache:** Persistent server cache across requests for `fetch(..., { cache: "force-cache", next: { tags: ["products"] } })`.
3. **Full Route Cache:** Pre-rendered HTML/RSC payload cached on the server at build/ISR time.
4. **Router Cache:** Client-side in-memory cache for visited routes.

When data changes (e.g., inside a Server Action), you trigger **On-Demand Revalidation** using **`revalidatePath("/products")`** (clears a route) or **`revalidateTag("products")`** (clears all fetches tagged `"products"`).

**Hindi Recall:** Next.js mein Request Memoization, Data Cache, Full Route Cache aur Router Cache hote hain. Jab data update ho, tab **`revalidatePath()`** ya **`revalidateTag()`** call karke turant fresh data serve karte hain.

### 135. [NX04. Server Components (RSC) vs Client Components (use client)](../Frontend/Answers/03%20-%20Next.js/NX04%20-%20Server%20Components%20(RSC)%20vs%20Client%20Components%20(use%20client).md)
In App Router, every component is a **Server Component** by default—it executes **only on the server**, can `await` databases or read secrets directly, and ships **zero component JavaScript** to the browser. Add **`"use client"`** at the top of a file only when you need interactivity (`useState`, `useEffect`, `onClick`) or browser APIs (`window`, `localStorage`). Note that Client Components are still pre-rendered to HTML on the server for initial load, then hydrated in the browser!

**Hindi Recall:** App Router mein components default **Server Components** hote hain (0 JS bundle, direct DB access). Sirf interactivity (`useState`/`onClick`) ya browser APIs ke liye `"use client"` lagate hain—aur Server Component ko Client wrapper ke `children` ke roop mein pass kar sakte hain.

### 136. [NA05. Environment Variables in Next.js (NEXT_PUBLIC_ vs Server-Only)](../Frontend/Answers/03%20-%20Next.js/NA05%20-%20Environment%20Variables%20in%20Next.js%20(NEXT_PUBLIC_%20vs%20Server-Only).md)
In Next.js, environment variables in `.env.local` are **server-only by default**—meaning `process.env.DATABASE_URL` or `OPENAI_API_KEY` is completely hidden from the browser. Only variables prefixed with **`NEXT_PUBLIC_`** (like `NEXT_PUBLIC_API_URL`) are inlined into the client JavaScript bundle at build time. Never put secret keys under `NEXT_PUBLIC_`, and use the **`server-only`** package to prevent accidental imports of DB/secret modules inside `"use client"` files.

**Hindi Recall:** Next.js mein normal env vars sirf server par rehte hain. Jo variable **`NEXT_PUBLIC_`** se start hota hai wahi browser JS bundle mein jaata hai—isliye kabhi DB ya AI secret keys par `NEXT_PUBLIC_` na lagayein!

### 137. [NP05. Deploying Next.js (Vercel vs Docker Self-Hosting Standalone Output)](../Frontend/Answers/03%20-%20Next.js/NP05%20-%20Deploying%20Next.js%20(Vercel%20vs%20Docker%20Self-Hosting%20Standalone%20Output).md)
You can deploy Next.js in three main ways depending on your infrastructure:
1. **Vercel (Zero-Config):** Built by the Next.js team—automatically handles SSR, ISR caching, Image Optimization, Edge Middleware, and preview deployments per PR.
2. **Docker / AWS ECS / Azure ACA (Self-Hosted):** Set **`output: "standalone"`** in `next.config.mjs`—Next.js bundles only the minimal `server.js` and required `node_modules`, shrinking your Docker image from 1GB+ down to **~120MB**!
3. **Static Export (`output: "export"`):** Generates pure HTML/CSS/JS (`out/`) for S3 + CloudFront or GitHub Pages (only when you don't use SSR, Middleware, or Server Actions).

**Hindi Recall:** Vercel par Next.js zero-config chalta hai. Docker/AWS/Azure par deploy karne ke liye `next.config.mjs` mein **`output: "standalone"`** lagayein (image size ~120MB ho jaati hai), aur pure static sites ke liye `output: "export"` use karein.

### 138. [NR05. Server Actions (use server), Form Handling and Optimistic UI](../Frontend/Answers/03%20-%20Next.js/NR05%20-%20Server%20Actions%20(use%20server)%2C%20Form%20Handling%20and%20Optimistic%20UI.md)
**Server Actions (`"use server"`)** are async functions that execute securely on the server when triggered by a React `<form action={...}>` or button click—eliminating the need to manually create a `POST /api/...` route and `fetch()` call. Next.js handles the RPC POST request automatically, integrates with **`useActionState`** (loading/error state) and **`useOptimistic`** (instant UI feedback before server confirms), and works even with progressive enhancement.

**Hindi Recall:** **Server Actions (`"use server"`)** bina alag API route banaye form submit ya button click par seedha server par DB mutation chalane dete hain. Dhyaan rakhein: har Server Action ke andar Auth aur Zod validation zaroor lagayein!

### 139. [NX05. Loading UI, Error Handling (error.tsx) and Not Found (not-found.tsx)](../Frontend/Answers/03%20-%20Next.js/NX05%20-%20Loading%20UI%2C%20Error%20Handling%20(error.tsx)%20and%20Not%20Found%20(not-found.tsx).md)
App Router provides special file conventions for resilient UX:
- **`loading.tsx`:** Automatically wraps `page.tsx` in a React `<Suspense>` boundary, showing an instant skeleton UI while server data loads.
- **`error.tsx`:** Must be a **`"use client"`** component! It wraps the route segment in an Error Boundary, receives `{ error, reset }`, and lets users retry (`reset()`) without crashing the whole app or parent layout.
- **`not-found.tsx`:** Triggered automatically for unknown URLs or manually by calling `notFound()` when a DB record doesn't exist.

**Hindi Recall:** `loading.tsx` automatic Suspense skeleton dikhata hai, `error.tsx` (`"use client"`) route crash hone par `reset()` retry button deta hai, aur `not-found.tsx` 404 UI handle karta hai.

## 04 - React Practical and Scenario-Based

### 140. [RP01. How do you handle API errors?](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP01%20-%20How%20do%20you%20handle%20API%20errors.md)
To handle API errors cleanly in React:
1. Use `try-catch` with `async/await`.
2. Show **user-friendly error messages** in the UI.
3. Handle **loading states** properly (e.g., inside `finally`).
4. Use a **global error handler** with **Axios Interceptors** (e.g., for `401`, `403`, `500` errors).

**Hindi Recall:** API errors handle karne ke liye `async/await` ke saath `try-catch` use karte hain, user ko clear error message dikhate hain, loading state manage karte hain (`finally` mein), aur global errors (`401`, `403`, `500`) ke liye Axios Interceptors use karte hain.

### 141. [RP02. Explain Authentication Flow in Frontend?](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP02%20-%20Explain%20Authentication%20Flow%20in%20Frontend.md)
In a typical frontend authentication flow:
1. User logs in (submits credentials).
2. Server sends a JWT token.
3. Token is stored in `localStorage` or cookies (`HttpOnly` cookies are safest against XSS).
4. Token is sent in the `Authorization` header (`Bearer <token>`) with API requests.
5. Protected routes check the token before allowing access (redirecting unauthenticated users to login).

**Hindi Recall:** Frontend authentication flow mein user login karta hai -> server JWT token bhejta hai -> frontend token ko `localStorage` ya cookies mein store karta hai -> har API request ke `Authorization` header mein token bhejta hai -> aur protected routes token check karke access dete hain.

### 142. [RP03. If API is slow, what will you do?](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP03%20-%20If%20API%20is%20slow%2C%20what%20will%20you%20do.md)
If an API is slow, I improve UX and performance on the frontend using:
1. **Show loading spinner or skeleton loader** so the user gets immediate visual feedback.
2. **Optimize API calls** (avoid unnecessary duplicate calls, use debouncing on search inputs).
3. **Use Pagination** (or infinite scroll) instead of fetching thousands of records at once.
4. **Use Caching** (e.g., React Query / TanStack Query, RTK Query, or browser/memory cache).
5. **Use Lazy Loading** for heavy components and images.

**Hindi Recall:** Agar API slow ho toh frontend par loading spinner ya skeleton loader dikhate hain, API calls optimize karte hain (debounce/avoid duplicate calls), large data ke liye **Pagination**, repeat calls bachane ke liye **Caching**, aur heavy UI ke liye **Lazy Loading** use karte hain.

### 143. [RP04. What is Virtualization in React?](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP04%20-%20What%20is%20Virtualization%20in%20React.md)
**Virtualization** is a performance optimization technique where only the visible items in a large list are rendered instead of rendering the entire list. This reduces DOM nodes and improves application performance.

**Hindi Recall:** Virtualization ek performance optimization technique hai jisme badi list ke saare items render karne ke bajaye sirf screen par dikhne wale (visible) items hi render kiye jaate hain (jaise 10,000 mein se sirf 20). Isse DOM nodes kam hote hain aur performance fast hoti hai (`react-window`, `react-virtualized`).

### 144. [RP05. Access Token vs Refresh Token and Expiry Detection in Frontend](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP05%20-%20Access%20Token%20vs%20Refresh%20Token%20and%20Expiry%20Detection%20in%20Frontend.md)
An **Access Token** is a short-lived credential (e.g., 5–15 minutes) sent with every API request to prove the user is authorized, while a **Refresh Token** is a long-lived credential (e.g., 7–30 days) stored securely and used solely to obtain a new Access Token when the current one expires. The frontend detects access token expiry in two ways: **reactively** when the backend returns `401 Unauthorized` (handled in an API interceptor to refresh and retry), or **proactively** by decoding the JWT payload and checking its `exp` timestamp before sending a request (noting that frontend decoding never verifies the signature).

**Hindi Recall:** Access Token ek short-lived token hota hai (jaise 15 minute) jo har API request ke saath authentication ke liye jaata hai, jabki Refresh Token ek long-lived token hota hai (jaise 7-30 din) jo sirf tab use hota hai jab Access Token expire ho jaaye aur naya Access Token lena ho. Frontend ko token expire hone ka pata do tareekon se chalta hai: jab backend `401 Unauthorized` error bheje (reactive, interceptor se refresh karke retry karna) ya JWT payload decode karke `exp` timestamp check karne se (proactive). Agar token `HttpOnly` cookie mein ho, toh JS use padh nahi sakta, isliye `401` response par refresh trigger kiya jaata hai.

### 145. [RP06. Why don't we send email and password in GET API?](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP06%20-%20Why%20don't%20we%20send%20email%20and%20password%20in%20GET%20API.md)
We should **NEVER** send email and password in a `GET` request; login credentials must always be sent in a `POST` request body over HTTPS. In a `GET` request, parameters are appended to the URL query string, which gets exposed in browser history, server access logs, proxy logs, and `Referer` headers. `POST` places credentials inside the encrypted request body, keeping them hidden from URLs and caches.

**Hindi Recall:** Email aur password kabhi bhi `GET` API mein nahi bhejne chahiye, hamesha `POST` API use karni chahiye. `GET` request mein data URL ke query string mein dikhta hai, jo browser history, server logs, aur proxies mein save ho jaata hai. `POST` request mein data encrypted HTTPS body ke andar jaata hai jo secure rehta hai.

### 146. [RP07. What are HTML Entities?](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP07%20-%20What%20are%20HTML%20Entities.md)
HTML entities are special character sequences starting with `&` and ending with `;` used to display reserved HTML characters (like `<`, `>`, `&`) or special symbols (like `©`, `₹`, non-breaking space) without the browser interpreting them as HTML tags. They are also essential for security: escaping user input into HTML entities prevents Cross-Site Scripting (XSS) attacks.

**Hindi Recall:** HTML entities special codes hote hain jo `&` se shuru aur `;` par khatam hote hain, jaise `&lt;` ya `&copy;`. Inka use reserved HTML characters (`<`, `>`, `&`) ko normal text ki tarah dikhane aur special symbols print karne ke liye hota hai. Yeh XSS attacks se bachne ke liye user input ko escape karne mein bhi kaam aate hain.

### 147. [RP08. What is Hydration in React and State Hydration?](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP08%20-%20What%20is%20Hydration%20in%20React%20and%20State%20Hydration.md)
**Hydration in React** is the process where client-side React attaches event listeners and internal state to static HTML already rendered by the server (SSR), making the page interactive without re-creating the DOM from scratch. **State Hydration** is the related step of restoring pre-fetched server state (serialized JSON embedded in the HTML) into the client-side store (like Redux, Zustand, or React Query) so the client matches the server's initial data without refetching.

**Hindi Recall:** React Hydration wo process hai jisme server se aayi static HTML ke upar client-side React event listeners aur interactivity attach karta hai, bina poora DOM dubara banaye. State Hydration ka matlab hai server par fetch kiye gaye data ko client ke store (jaise Redux ya React Query) mein load karna taaki client aur server ka initial data match kare.

### 148. [RP09. React 18-19 Concurrent Features (useTransition, useDeferredValue) and TanStack Query](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP09%20-%20React%2018-19%20Concurrent%20Features%20(useTransition%2C%20useDeferredValue)%20and%20TanStack%20Query.md)
- **`useTransition`:** Marks a state update (like filtering 10,000 rows) as **non-urgent**, keeping typing in the input box super responsive while React renders the heavy list in the background (`isPending` shows a subtle indicator).
- **`useDeferredValue`:** Defers updating a derived value (like search results) so urgent UI updates finish first—great when you don't own the `setState` call.
- **TanStack Query (React Query) vs Redux:** Redux is for **client UI state**; TanStack Query is purpose-built for **server/API state**—giving automatic caching, background refetching, deduplication, stale-while-revalidate, retries, and pagination out of the box.

**Hindi Recall:** `useTransition` aur `useDeferredValue` heavy UI updates ko non-urgent mark karke typing ko lag-free rakhte hain. Server API data (caching, retries, refetching) ke liye manual `useEffect`/Redux ke bajay **TanStack Query** best hai.

### 149. [RP10. Core Web Vitals (LCP, CLS, INP), Tree Shaking and Vite vs Webpack](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP10%20-%20Core%20Web%20Vitals%20(LCP%2C%20CLS%2C%20INP)%2C%20Tree%20Shaking%20and%20Vite%20vs%20Webpack.md)
Google measures real-world frontend performance using **Core Web Vitals**:
- **LCP (Largest Contentful Paint < 2.5s):** How fast the main hero image/heading loads (fix with CDN, `priority` image preloading, SSR).
- **CLS (Cumulative Layout Shift < 0.1):** Visual jumping while loading (fix by setting explicit `width`/`height` on images and skeleton placeholders).
- **INP (Interaction to Next Paint < 200ms):** How fast the page responds to clicks/typing (fix with code splitting, `useTransition`, Web Workers).
- **Tree Shaking & Bundlers:** Tree Shaking removes unused ES module exports (`import { map }`). **Vite** uses native ESM in dev (instant startup) + Rollup for prod, making it much faster than legacy **Webpack**.

**Hindi Recall:** Core Web Vitals: **LCP** (main content load speed), **CLS** (page jump na ho — image width/height set karein), aur **INP** (click/input responsiveness). **Tree Shaking** unused code hatata hai, aur **Vite** native ESM ki wajah se Webpack se bahut fast hai.

### 150. [RP11. What is Axios and Interceptors in React?](../Frontend/Answers/04%20-%20React%20Practical%20and%20Scenario-Based/RP11%20-%20What%20is%20Axios%20and%20Interceptors%20in%20React.md)
- **Axios:** Axios is a JS library used to make HTTP requests (`GET`, `POST`, `PUT`, `DELETE`) and get data from a server.
  - **Why do we use Axios?** Easier to use than `fetch`, automatically handles JSON data, and supports **request and response interceptors**.
- **Interceptor (feature of Axios):** An **Interceptor** allows us to intercept and modify HTTP requests and responses globally—essentially **middleware for API calls**.
  - **Why do we use Interceptors?**
    1. Add `Authorization` tokens automatically to every request
    2. Global error handling (`401`, `403`, `500`) and auto-refreshing expired tokens

**Hindi Recall:** Axios ek HTTP client library hai jo `fetch` se easy hai, automatic JSON parse karti hai, aur **Interceptors** deti hai. Interceptors API calls ka middleware hai—har request mein token lagane aur globally `401`/`500` errors handle karne ke kaam aata hai.

## 05 - Redux and Redux Toolkit

### 151. [RX01. What is Redux, Why Use It and Redux Data Flow?](../Frontend/Answers/05%20-%20Redux%20and%20Redux%20Toolkit/RX01%20-%20What%20is%20Redux%2C%20Why%20Use%20It%20and%20Redux%20Data%20Flow.md)
**Redux** is a state management library used to manage and share global application state in a predictable way.
- **What problem does Redux solve?** Managing and sharing global state in large applications, and avoiding **prop drilling**.
- **Small apps** -> `useState` / `useContext`; **Large apps** -> Redux.

**Hindi Recall:** Redux global state ko predictable tarike se manage karta hai aur **prop drilling** se bachata hai. Ismein one-way data flow hota hai: `UI -> Action -> Reducer -> Store -> UI`. Chhoti apps mein `useContext` kaafi hai, badi apps mein Redux best hai.

### 152. [RX02. What is useSelector and useDispatch?](../Frontend/Answers/05%20-%20Redux%20and%20Redux%20Toolkit/RX02%20-%20What%20is%20useSelector%20and%20useDispatch.md)
`useSelector` is used to access Redux state, and `useDispatch` is used to trigger state changes.

**Easy to Remember:**
- **Selector** = Read (select)
- **Dispatch** = Update (send)

**Hindi Recall:** `useSelector` Redux store se state read (select) karne ke liye aur `useDispatch` action bhej kar state update karne ke liye use hota hai.

### 153. [RX03. What is Redux Toolkit (RTK) and Why Use It?](../Frontend/Answers/05%20-%20Redux%20and%20Redux%20Toolkit/RX03%20-%20What%20is%20Redux%20Toolkit%20(RTK)%20and%20Why%20Use%20It.md)
**Redux Toolkit (RTK)** is the modern standard way to use Redux that helps you write simpler, cleaner, and less repetitive Redux code.

**Hindi Recall:** Redux Toolkit (RTK) Redux likhne ka modern standard tarika hai—yeh boilerplate code kam karta hai, `createSlice` mein actions aur reducers ek saath deta hai, aur async API calls ke liye built-in support deta hai.

### 154. [RX04. What is Action, Reducer and Store?](../Frontend/Answers/05%20-%20Redux%20and%20Redux%20Toolkit/RX04%20-%20What%20is%20Action%2C%20Reducer%20and%20Store.md)
- **Action:** An action is a plain JS object that describes what happened in the application.
- **Reducer:** A reducer is a pure function that takes the current state and an action, and returns a new state.
- **Store:** The store holds the entire application state and manages state updating using reducers.

**In one line:**
Action tells what happened, reducer decides how state changes, store holds the state.

**Hindi Recall:** **Action** ek plain JS object hai jo batata hai ki app mein kya hua; **Reducer** ek pure function hai jo current state aur action lekar nayi state return karta hai; aur **Store** poore app ki state ko hold aur manage karta hai.

### 155. [RX05. What is Redux Persist?](../Frontend/Answers/05%20-%20Redux%20and%20Redux%20Toolkit/RX05%20-%20What%20is%20Redux%20Persist.md)
**Redux Persist** is a library that saves Redux state to storage (like browser `localStorage`) and restores it automatically when the app reloads.

**Hindi Recall:** **Redux Persist** ek library hai jo Redux ki state ko browser storage (jaise `localStorage`) mein save kar deti hai aur page reload hone par automatically wapas restore kar deti hai.

### 156. [RX06. Redux Middleware, Redux Thunk and Async Operations](../Frontend/Answers/05%20-%20Redux%20and%20Redux%20Toolkit/RX06%20-%20Redux%20Middleware%2C%20Redux%20Thunk%20and%20Async%20Operations.md)
- **How Redux handles async operations:** Redux handles async operations using middleware like `redux-thunk`.
- **What is Redux Thunk?** Redux Thunk is a middleware that allows us to write asynchronous logic (like API calls) in Redux. (`Thunk = middleman between API and Store`). Without Thunk, Redux can only handle synchronous actions.
- **What is Middleware in Redux?** Middleware is a bridge between action and reducer that allows extra logic like async calls, logging, or validations. (Example: **Redux Thunk** -> handle async actions).

**Hindi Recall:** Redux mein async operations (jaise API calls) handle karne ke liye middleware use hota hai, jaise **Redux Thunk** (`Thunk = API aur Store ke beech middleman`). Bina Thunk ke Redux sirf synchronous actions handle kar sakta hai. Middleware action aur reducer ke beech ek bridge hota hai jo async calls, logging ya validation handle karta hai.

## 06 - HTML

### 157. [HT01. What is DOCTYPE and Why Use It?](../Frontend/Answers/06%20-%20HTML/HT01%20-%20What%20is%20DOCTYPE%20and%20Why%20Use%20It.md)
**Doctype** (`<!DOCTYPE html>`) tells the browser what type and version of HTML the page is, like HTML5.

**Hindi Recall:** `<!DOCTYPE html>` browser ko batata hai ki page HTML ke kis type aur version (jaise HTML5) mein likha gaya hai. Iska use isliye hota hai taaki browser page ko sahi tarah (Standards Mode mein) display kare.

### 158. [HT02. What are Semantic and Non-Semantic Tags?](../Frontend/Answers/06%20-%20HTML/HT02%20-%20What%20are%20Semantic%20and%20Non-Semantic%20Tags.md)
- **Semantic tag:** Clearly shows the meaning of content, like `<header>`, `<footer>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`.
- **Non-semantic tag:** Only used for layout, no meaning, like `<div>`, `<span>`.

**Hindi Recall:** **Semantic tags** content ka clear matlab batate hain (jaise `<header>`, `<footer>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`), jabki **Non-semantic tags** ka koi meaning nahi hota aur woh sirf layout ke liye use hote hain (jaise `<div>`, `<span>`).

### 159. [HT03. What is `<div>` and `<span>`?](../Frontend/Answers/06%20-%20HTML/HT03%20-%20What%20is%20div%20and%20span.md)
- `<div>` is a **block-level** element that occupies the full width.
- `<span>` is an **inline** element that occupies only the space required.

**Hindi Recall:** `<div>` ek block-level element hai jo poori width leta hai, jabki `<span>` ek inline element hai jo sirf utni hi jagah leta hai jitni zaroorat hoti hai.

### 160. [HT04. What are Block-level Elements and Inline Elements?](../Frontend/Answers/06%20-%20HTML/HT04%20-%20What%20are%20Block-level%20Elements%20and%20Inline%20Elements.md)
- **Block-level Elements:** Occupy the full width and start on a new line.
  - **Examples:** `<div>`, `<p>`, `<h1>`–`<h6>`, `<section>`, `<article>`
- **Inline Elements:** Occupy only the space needed and stay on the same line.
  - **Examples:** `<span>`, `<a>`, `<strong>`, `<em>`, `<b>`, `<i>`

**Hindi Recall:** **Block-level elements** poori width lete hain aur nayi line se start hote hain (`<div>`, `<p>`, `<h1>`-`<h6>`, `<section>`, `<article>`), jabki **Inline elements** sirf zaroorat bhar ki jagah lete hain aur same line mein rehte hain (`<span>`, `<a>`, `<strong>`, `<em>`, `<b>`, `<i>`).

### 161. [HT05. What are Self-closing Tags (Void Elements)?](../Frontend/Answers/06%20-%20HTML/HT05%20-%20What%20are%20Self-closing%20Tags%20(Void%20Elements).md)
**Self-closing tags (Void Elements)** are HTML tags that do not have a closing tag and cannot contain any child content.

**Hindi Recall:** Self-closing tags (Void Elements) aise HTML tags hote hain jinka koi closing tag nahi hota aur unke andar content nahi likha ja sakta—jaise `<br>`, `<hr>`, `<img>`, `<input>`, `<meta>`, `<link>`.

### 162. [HT06. What is `<iframe>`?](../Frontend/Answers/06%20-%20HTML/HT06%20-%20What%20is%20iframe.md)
`<iframe>` (Inline Frame) is an HTML tag used to embed another webpage inside the current webpage.

**Hindi Recall:** `<iframe>` ek HTML tag hai jiska use current webpage ke andar kisi doosre webpage (jaise YouTube video ya Google Map) ko embed karne ke liye hota hai.

### 163. [HT07. What is `<section>` Tag?](../Frontend/Answers/06%20-%20HTML/HT07%20-%20What%20is%20Section%20Tag.md)
`<section>` is a semantic HTML tag used to group related content into a meaningful section of a webpage.

**Hindi Recall:** `<section>` ek semantic HTML tag hai jo related content ko webpage ke ek meaningful section mein group karne ke liye use hota hai.

## 07 - CSS

### 164. [CS01. What is CSS Box Model?](../Frontend/Answers/07%20-%20CSS/CS01%20-%20What%20is%20CSS%20Box%20Model.md)
The **CSS Box Model** is the structure of an element including its **content**, **padding**, **border**, and **margin**.

**Hindi Recall:** CSS Box Model har HTML element ka structure hota hai jisme 4 parts hote hain: **Content**, **Padding**, **Border**, aur **Margin**.

### 165. [CS02. Difference between Margin and Padding?](../Frontend/Answers/07%20-%20CSS/CS02%20-%20Difference%20between%20Margin%20and%20Padding.md)
- **Margin:** Space **outside** an element (creates distance between neighboring elements).
- **Padding:** Space **inside** an element (creates distance between the content and the element's border).

**Hindi Recall:** **Margin** element ke **bahar** ka space hota hai aur **Padding** element ke **andar** (content aur border ke beech) ka space hota hai.

### 166. [CS03. What are Display Properties in CSS?](../Frontend/Answers/07%20-%20CSS/CS03%20-%20What%20are%20Display%20Properties%20in%20CSS.md)
The CSS `display` property controls how an element is rendered and how it behaves in the layout flow.

**Hindi Recall:** CSS `display` property decide karti hai ki element page par kaise render aur layout hoga. Common values hain: `block`, `inline`, `inline-block`, `flex`, `grid`, aur `none`.

### 167. [CS04. Difference between `display: none` and `visibility: hidden`?](../Frontend/Answers/07%20-%20CSS/CS04%20-%20Difference%20between%20display%20none%20and%20visibility%20hidden.md)
- **`display: none`:** The element is completely removed from the page layout and **does not take any space**.
- **`visibility: hidden`:** The element is invisible, but **still takes up space** on the page.

**Hindi Recall:** `display: none` element ko page se poori tarah hata deta hai aur woh koi space nahi leta, jabki `visibility: hidden` element ko sirf invisible karta hai lekin uski jagah page par bani rehti hai.

### 168. [CS05. What is a Position Property in CSS?](../Frontend/Answers/07%20-%20CSS/CS05%20-%20What%20is%20a%20Position%20Property%20in%20CSS.md)
The CSS `position` property specifies how an element is positioned in a document (`relative`, `absolute`, `fixed`, `sticky`, plus default `static`).

**Position Values:**
1. **`relative`:** Positioned relative to its normal position.
2. **`absolute`:** Positioned relative to the nearest positioned parent (non-static ancestor).
3. **`fixed`:** Stays fixed on the screen (viewport), even when scrolling.
4. **`sticky`:** Scrolls normally, then stays fixed at a defined scroll offset (e.g., `top: 0`).

**Hindi Recall:** CSS `position` property element ki positioning set karti hai: `relative` (apni normal position ke hisab se), `absolute` (nearest positioned parent ke hisab se), `fixed` (screen par fixed rehta hai scroll ke bawajood), aur `sticky` (pehle scroll hota hai aur ek point par chipak jaata hai).

### 169. [CS06. Difference between Bootstrap and Tailwind CSS?](../Frontend/Answers/07%20-%20CSS/CS06%20-%20Difference%20between%20Bootstrap%20and%20Tailwind%20CSS.md)
| Bootstrap | Tailwind CSS |
| --- | --- |
| 1) Component-based framework | 1) Utility-first framework |
| 2) Pre-designed components (buttons, cards, modals) | 2) No pre-built components |
| 3) Less flexible in design (sites often look similar) | 3) Highly flexible & custom designs |

**Hindi Recall:** **Bootstrap** ek component-based framework hai jisme pre-designed components milte hain par customization kam flexible hota hai, jabki **Tailwind CSS** ek utility-first framework hai jisme pre-built components nahi hote aur aap utility classes se highly custom design bana sakte hain.

### 170. [CS07. Flexbox vs CSS Grid (Complete Guide)](../Frontend/Answers/07%20-%20CSS/CS07%20-%20Flexbox%20vs%20CSS%20Grid%20(Complete%20Guide).md)
- **What is Flexbox?** **Flexbox** is a CSS layout model that makes it easy to arrange elements in a row or column (**1D**).
  - **Important Flexbox Properties:**
    1. **Flex Container Properties (on parent):** `display: flex`, `flex-direction`, `justify-content`, `align-items`, `flex-wrap`, `gap`
    2. **Flex Item Properties (on children):** `flex-grow`, `flex-shrink`, `flex-basis`, `align-self`, `order`
- **What is Grid in CSS?** **CSS Grid** is a **two-dimensional** layout system used to design layouts using rows and columns.
  - **Why use CSS Grid?** We use CSS Grid to design complex, responsive layouts using rows and columns.
- **Difference between Flexbox and Grid:** Flexbox is used for **one-direction** layouts (row *or* column), while Grid is used for **two-direction** layouts (rows *and* columns).

**Hindi Recall:** **Flexbox** one-direction (row ya column) layout ke liye use hota hai (container properties parent par aur item properties children par lagti hain), jabki **CSS Grid** two-direction (rows aur columns dono) complex responsive layouts banane ke liye use hota hai.

### 171. [CS08. CSS Specificity, Units (px-rem-em), Accessibility (a11y) and React Testing](../Frontend/Answers/07%20-%20CSS/CS08%20-%20CSS%20Specificity%2C%20Units%20(px-rem-em)%2C%20Accessibility%20(a11y)%20and%20React%20Testing.md)
- **CSS Specificity Order:** Inline styles `(1,0,0,0)` > ID `(0,1,0,0)` > Class/Attribute/Pseudo-class `(0,0,1,0)` > Element/Pseudo-element `(0,0,0,1)` (compared column-by-column, so 1 ID always beats any number of classes). Avoid `!important` unless overriding third-party styles.
- **CSS Units:** `px` (fixed), **`rem`** (relative to root `<html>` font-size—best for typography & spacing accessibility), **`em`** (relative to parent element's font-size), `vw/vh` (viewport %).
- **Accessibility (`a11y`):** Use semantic HTML (`<button>`, `<nav>`, `<main>`), `alt` text on images, proper `<label htmlFor>`, keyboard Tab navigation, and `aria-label` for icon-only buttons.
- **Frontend Testing:** Use **Jest / Vitest + React Testing Library** (test user behavior like `getByRole` & clicks, not internal state) and **Cypress / Playwright** for End-to-End (E2E) flows.

**Hindi Recall:** CSS Specificity: Inline > ID > Class > Element. Responsive typography ke liye `rem` best hai, Accessibility ke liye semantic tags (`<button>`, `<label>`, `aria-label`) use karein, aur testing ke liye **React Testing Library + Playwright/Cypress** use hota hai.

