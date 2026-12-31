# Frontend Fundamentals

## 1. Browser runtime

In a browser-based web application, the server delivers resources over HTTP. The browser loads those resources and executes client-side JavaScript. Backend code executes on the server.

| Technology | Responsibility |
| --- | --- |
| HTML | Defines the document structure and content. |
| CSS | Controls appearance and layout. |
| JavaScript | Implements behavior, interaction and client-side logic. |

A static HTML page does not require JavaScript. Interactive applications often do.

## 2. Entry points

An **entry point** is where a program or application begins its loading or initialization.

- **Document entry point:** The HTML document returned when a browser navigates to a URL.
- **JavaScript entry point:** The main JavaScript module that initializes the client application.

```html
<link rel="stylesheet" href="./styles.css">
<script type="module" src="./app.js"></script>
```

The browser loads the HTML, discovers the referenced resources, and loads the stylesheet and JavaScript module.

`index.html` is a common filename convention. It is not mandatory. A server can return other HTML documents for different URLs.

Removing the script from an otherwise unchanged page leaves the basic HTML and CSS available, but functionality implemented by that script will not initialize.

## 3. JavaScript modules (ES Modules)

**ECMAScript (ES)** is the standardized specification for JavaScript. **ES Modules (ESM)** are its standard import/export mechanism.

`calculator.js`

```javascript
export function add(a, b) {
    return a + b;
}

function internalCalculation() {
    // Private implementation detail.
}
```

`app.js`

```javascript
import { add } from './calculator.js';

console.log(add(2, 3)); // 5
```

Only exported bindings can be directly imported. The internal function is not part of the module's public interface.

**Related principles:** Modularity, encapsulation, information hiding, explicit dependencies and reusability.

## 4. Module dependencies and initialization

JavaScript modules import functionality from other modules. They do not need to contain the other files.

```text
index.html
    └── app.js
         ├── api.js
         ├── world.js
         └── renderer.js
              └── engine modules
```

The relationships between imported modules form a **dependency graph**.

The JavaScript entry point can act as a **composition root**: a central location that creates and connects application components.

Example: Sentinel Universe initializes its data source, world state, renderer and UI from `app.js`.

## 5. Single-Page Application (SPA)

A SPA normally loads one main HTML document. JavaScript changes the displayed view without loading a new document for each internal navigation.

```text
index.html
    └── app.js
         ├── Universe Viewer
         └── Control Center
```

- **Client-side navigation:** JavaScript handles navigation and changes the displayed view.
- **State preservation:** Existing application state can remain in memory when switching views.
- **API communication:** The running application can retrieve or update backend data using HTTP.

Sentinel uses this approach to preserve its running visualization and client state while switching between Universe and Control Center. Its hash-based routes include `/ui/#/control`; the fragment is interpreted by the browser application rather than sent to the server.

## 6. Multi-Page Application (MPA)

An MPA typically loads a new HTML document when navigating to another page.

```text
/home     → index.html   → app.js
/profile  → profile.html → profile.js
/orders   → orders.html  → orders.js
```

These are illustrative server routes; the actual URL does not have to match the physical HTML filename.

Opening `/profile` directly:

1. The browser sends an HTTP request to the server.
2. The server returns the requested HTML document.
3. The browser loads its referenced CSS and JavaScript.
4. The page's behavior initializes.

The user does not need to visit `index.html` first. Each document can reference its own JavaScript entry point or reuse a shared one.

## 7. SPA vs. MPA

| Area | SPA | MPA |
| --- | --- | --- |
| Internal navigation | Usually handled by client-side JavaScript | Usually loads a new document |
| Application state | Can remain in memory between views | New document normally initializes new state |
| Initial loading | May require more client-side JavaScript | Can deliver page-specific resources |
| Implementation trade-off | Client routing and state management introduce complexity | Cross-page state and repeated document loading require consideration |
| Example use cases | Interactive dashboards and editors | Content-driven websites and page-oriented applications |

Both approaches can use APIs, shared JavaScript modules, server-rendered content and caching. Hybrid approaches are also possible. Select the architecture based on UX, performance, maintainability and business requirements.

## 8. Interview revision

| Question | Short answer |
| --- | --- |
| Where does client-side JavaScript execute? | In the browser's JavaScript runtime. |
| Is index.html a required entry point? | No. It is a naming convention; a URL can return another document. |
| What is a JavaScript entry point? | The module that starts or initializes the client application. |
| What is an ES Module? | JavaScript's standardized import/export mechanism. |
| Why export only selected functionality? | To expose a focused public interface and hide implementation details. |
| What is a dependency graph? | The relationships between modules that depend on one another. |
| What is the main difference between SPA and MPA? | A SPA usually changes views within one document; an MPA usually loads a new document for navigation. |
| What is a composition root? | The central location where application components are created and wired together. |

**Remember:** Entry points initiate loading, modules organize behavior, imports declare dependencies, and navigation architecture determines how views or documents change.
