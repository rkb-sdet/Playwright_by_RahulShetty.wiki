Here are your **world-class, coding-first notes** for:

# 🚀 Assertions & Multi-Browser Execution in Playwright

***

# 🎯 1. What You Will Learn

✅ How to add **Assertions (Validations)**  
✅ How to verify **Page Title**  
✅ How to run tests on **multiple browsers**  
✅ Fix common mistakes (`await`, wrong imports)  
✅ Headless vs Headed control via config

***

# 🧪 2. What Are Assertions?

***

## ✅ Definition

> Assertions are **validations** used to verify expected behavior in tests

***

### 🧠 Example

👉 “Check if page title is ‘Google’”

***

## ✅ Without Assertion (Not useful)

```javascript
console.log(await page.title());
```

👉 Only prints output ❌  
👉 Does NOT validate anything

***

## ✅ With Assertion ✅

```javascript
await expect(page).toHaveTitle('Google');
```

👉 Validates ✅  
👉 Pass/Fail decision ✅

***

# 📦 3. Importing Assertions

***

## ✅ Correct Import (VERY IMPORTANT)

```javascript
const { test, expect } = require('@playwright/test');
```

***

### ❗ Common Mistake

```javascript
const { expect } = require('chai'); // ❌ Wrong
```

👉 Playwright already provides built-in assertions  
👉 No need for external libraries (Mocha, Chai)

***

# 🔍 4. Getting Page Title

***

## ✅ Method

```javascript
await page.title();
```

***

## ✅ Example

```javascript
const title = await page.title();
console.log(title);
```

***

👉 Output in console:

```
Google
```

***

# ✅ 5. Assertion Example (Title Validation)

***

## ✅ Basic Test Example

```javascript
const { test, expect } = require('@playwright/test');

test('Validate Google Title', async ({ page }) => {

    await page.goto('https://google.com');

    await expect(page).toHaveTitle('Google');

});
```

***

## 🧠 How It Works

```text
1. Open page
2. Get title internally
3. Compare with expected value
4. PASS or FAIL
```

***

# ⚠️ 6. CRITICAL: `await` Importance (Real Failure Case)

***

## ❌ Without `await`

```javascript
expect(page).toHaveTitle('Google');
```

👉 Issue:

* Runs before page loads
* Assertion fails ❌

***

## ✅ With `await`

```javascript
await expect(page).toHaveTitle('Google');
```

👉 Fix:

* Waits for page load ✅
* Assertion passes ✅

***

# 🧠 Key Insight

> ✅ `await` ensures correct timing  
> ✅ Missing it = 90% test failures

***

# ⚙️ 7. Running Tests on Multiple Browsers

***

## ✅ Browser Configuration

Inside `playwright.config.js`:

```javascript
use: {
  browserName: 'chromium'
}
```

***

## ✅ Supported Browsers

| Browser     | Value        |
| ----------- | ------------ |
| Chrome/Edge | `'chromium'` |
| Firefox     | `'firefox'`  |
| Safari      | `'webkit'`   |

***

***

# 🔁 8. Run Same Test in Different Browsers

***

### ✅ Example 1: Chrome

```javascript
use: {
  browserName: 'chromium'
}
```

***

### ✅ Example 2: Firefox

```javascript
use: {
  browserName: 'firefox'
}
```

***

### ✅ Example 3: Safari (WebKit)

```javascript
use: {
  browserName: 'webkit'
}
```

***

## 🧠 Result

👉 Same test → Runs on different browsers  
👉 No code change required ✅

***

# 🎯 9. Real Power of Playwright

***

> ✅ Write Once → Run Everywhere

***

### 🔥 Example

```javascript
test('Cross Browser Test', async ({ page }) => {
    await page.goto('https://google.com');
    await expect(page).toHaveTitle('Google');
});
```

👉 Works on:

* Chrome ✅
* Firefox ✅
* Safari ✅

***

# 🖥️ 10. Console Debugging

***

## ✅ Print Output

```javascript
console.log(await page.title());
```

***

## ✅ Example Output

```text
Google
Login Page Practice - Rahul Shetty Academy
```

***

👉 Useful during debugging  
👉 Helps verify expected values

***

# ⚡ 11. Headless vs Headed Mode (Config-Based)

***

## ✅ Using Config Instead of CLI

```javascript
use: {
    headless: true
}
```

***

## ✅ Modes

| Mode    | Behavior        |
| ------- | --------------- |
| `true`  | No UI (faster)  |
| `false` | Browser visible |

***

***

## ✅ Example

```javascript
use: {
    browserName: 'chromium',
    headless: false
}
```

***

👉 Browser will open visibly ✅

***

# ⚠️ 12. Important Habit: Save File

***

## ❗ Common Mistake

* Run test without saving config file

👉 Result:

* Old configuration used ❌

***

✅ Always:

```text
Save → Run test
```

***

# 🧱 13. Complete Example (Final Working Code)

***

## ✅ Test File

```javascript
const { test, expect } = require('@playwright/test');

test('Google Title Validation', async ({ page }) => {

    await page.goto('https://google.com');

    console.log(await page.title());

    await expect(page).toHaveTitle('Google');

});
```

***

## ✅ Config File

```javascript
const config = {

  testDir: './tests',

  timeout: 40000,

  expect: {
    timeout: 40000
  },

  use: {
    browserName: 'chromium',
    headless: false
  }

};

module.exports = config;
```

***

# 🔑 14. Key Takeaways

***

✅ Assertions verify correctness  
✅ `expect` is built-in → no external libraries  
✅ Always use `await` with assertions

✅ Playwright supports:

* Chrome ✅
* Firefox ✅
* Safari ✅

✅ Change browser via config → no code changes

✅ `headless` controls visibility

***

# 💡 Final Insight

> 🔥 Assertions = Heart of Testing  
> Without them → Your test is just a script, not a test

***

# 🚀 What’s Next?

👉 You’re now ready for **real automation flow**:

* Filling forms
* Clicking elements
* Handling UI interactions

***
