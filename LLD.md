# LLD — Low-Level Design (Frontend Only)

*Ye document sirf diye gaye 13 frontend aur JavaScript concepts ka code-level design dikhata hai.*

## 1. Folder Structure
```text
src/
├── components/
│   ├── Header.jsx         # App title & navigation
│   ├── Form.jsx           # Controlled inputs + validation logic
│   ├── InputField.jsx     # Reusable input component (props)
│   ├── StatusMessage.jsx  # Loading / Error / Success UI
│   └── Footer.jsx         # Footer section
├── App.jsx                # Root component (composition & state)
├── main.jsx               # React entry point
└── styles.css             # Responsive styling (Flexbox/Grid)
```

## 2. Component Composition (React)
* **`App.jsx`:** Sabhi components ko combine karta hai aur main layout render karta hai.
* **`InputField.jsx`:** Reusable component jo `label`, `type`, `value`, `onChange`, aur `error` props leta hai.
* **`Form.jsx`:** Controlled inputs manage karta hai aur submit par validation chalata hai.
* **`StatusMessage.jsx`:** Condition ke hisaab se `Loading...`, error message, ya success message dikhata hai.

## 3. State Design (`useState`)
| State Variable | Type | Purpose |
| :--- | :--- | :--- |
| `formData` | `Object` | Controlled inputs ki current values (`name`, `email`, `message`) store karta hai |
| `errors` | `Object` | Har field ke validation error messages store karta hai |
| `isLoading` | `Boolean` | Async task chalte waqt Loading UI dikhata hai |
| `errorMsg` | `String` | Async task fail hone par Error UI dikhata hai |
| `submitted` | `Boolean` | Form successfully submit hua ya nahi, track karta hai |

## 4. Form Handling & Validation Flow
1. **Controlled Input:** User type karta hai → `onChange` handler `setFormData` call karta hai → input ki `value` hamesha React state se aati hai.
2. **Submit:** `onSubmit` mein `e.preventDefault()` call hota hai taaki page reload na ho.
3. **Validation:** Helper function check karta hai ki fields khaali na hon aur email format sahi ho.
4. **Error Display:** Agar error mile toh `setErrors` update hota hai aur inline error message UI mein dikhta hai.

## 5. Side Effects (`useEffect`) & Async Flow (`async/await`)
1. Component mount hone par `useEffect(() => { ... }, [])` sirf **ek baar** chalta hai.
2. Async function ke andar `try / catch / finally` use hota hai:
   * `try`: `setIsLoading(true)` aur `await` ke saath Promise run hota hai.
   * `catch`: Error aane par `setErrorMsg(...)` update hota hai (Error UI).
   * `finally`: `setIsLoading(false)` ho jata hai.

## 6. Core JavaScript Concepts Used
* **Hoisting:** Function declarations cleanly define kiye hain aur `var` ki jagah `let`/`const` use kiya hai taaki hoisting bugs na aayein.
* **Closures:** Event handlers (`onChange`, `onSubmit`) apne outer component ki state (`formData`, `setFormData`) ko yaad rakhte hain.
* **Promises vs Callbacks:** Nested callbacks (callback hell) se bachne ke liye `new Promise` aur `async/await` use kiya hai.
* **Event Loop:** Async kaam (jaise `setTimeout` inside a Promise) background queue mein chalta hai taaki browser ka UI thread freeze na ho.

## 7. Responsive Layout & Deployment
* **Styling:** CSS **Flexbox / Grid** layout ke liye aur `@media (max-width: 768px)` mobile screen responsiveness ke liye.
* **Deployment:** `npm run build` se static frontend build banakar **Vercel / Netlify** par live host kiya jata hai.