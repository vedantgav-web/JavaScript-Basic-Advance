PHASE 2: DOM, BROWSER APIs & BUILDING REAL PROJECTS

Core Focus: Understanding DOM manipulation, browser APIs, event handling, data storage, and building real-world interactive projects.


1. DOM MANIPULATION

Attributes: Read, update, and remove HTML attributes using getAttribute(), setAttribute(), and removeAttribute().

Dynamic Elements: Create elements programmatically using document.createElement() and attach them to the page using appendChild().


2. EVENTS & EVENT HANDLING

Event Listeners & Coordinates: Attach interactive event listeners and read event details (such as clientX and clientY on mousemove) to move elements with the cursor.

Event Flow (Capturing vs. Bubbling): Understand how events travel top-down during the Capturing Phase (when enabled with true) and bottom-up from the target element during the Bubbling Phase.


3. FORMS, VALIDATION & TIMERS

Forms & Validation: Handle form submissions and validate user inputs.

Timers & Intervals: Control delayed execution and repeated execution using setTimeout() and setInterval().


4. BROWSER STORAGE & COOKIES

localStorage CRUD: Store data using localStorage.setItem(), fetch saved values, update existing keys by overwriting them, and remove items.

sessionStorage & Cookies: Understand how session-scoped storage and cookies differ from persistent localStorage.


5. APPLIED MINI-PROJECTS (BRINGING EVERYTHING TOGETHER)

Theme Persistence: Combine DOM class manipulation (document.body.classList) with localStorage so a user's light/dark theme choice persists across page reloads.

Live Search & Dynamic Filtering: Combine input events, filter(), and startsWith() to dynamically filter and render matching user cards in real time.