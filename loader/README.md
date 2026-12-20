<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">Level Up: Loading Spinner</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to add optional loading feedback without changing existing routes or forms.


[W3Schools' CSS loader example](https://www.w3schools.com/howto/howto_css_loader.asp) shows how to animate a bordered circle with CSS. CSS can animate it, but cannot know when an Express form request is waiting for a response.

This optional feature requires only one EJS change, in our shared navbar partial. No changes to individual views, controllers, routes, or forms.

## 1. Create the loading message

<!-- Screenshot: 28-loader.png — Visible spinner and Working... message just below the navbar (temporarily remove hidden to capture). -->

Append these two lines **after** the closing nav tag in `views/partials/nav.ejs`:

```html
<p id="loading" hidden role="status"><span class="spinner" aria-hidden="true"></span> Working...</p>
<script src="/loader.js" defer></script>
```

Add the CSS:

```css
#loading {
    margin: 1rem;
}

.spinner {
    display: inline-block;
    width: 1rem;
    height: 1rem;
    border: 3px solid var(--border);
    border-top-color: var(--primary);
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

@keyframes spin {
    to { transform: rotate(360deg); }
}
```

Temporarily remove `hidden` to see the animation. Put it back once it works.

## 2. Show it when a form submits

The circle animates with CSS. We need a small amount of JavaScript to show it when the browser submits any form, then hide it when the page loads again.

Create `public/loader.js`:

```javascript
const loadingElement = document.querySelector('#loading')

document.addEventListener('submit', () => {
    loadingElement.hidden = false
})

window.addEventListener('pageshow', () => {
    loadingElement.hidden = true
})
```

We listen on the document so every existing or future form uses the same loader. The form still submits normally. The next page starts hidden, including when the user returns using Back.

**Check:** Submit a form. Fast local requests may finish before the loader paints. Use DevTools network throttling if you want a slower test. Do not insert an artificial delay into the server.

A CSS-only demo is possible (the first step with hidden removed), but a request-aware loader needs the short script in Step 2.
