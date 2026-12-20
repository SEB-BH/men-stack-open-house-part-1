<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">Level Up: Branding</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to personalize the branding without changing any app functionality.


Choose one, two, or all three of these optional improvements.

## 1. Add a favicon

<!-- Screenshot: 25-favicon.png — Browser tab showing the Open House house icon next to the page title. -->

Save [favicon.svg](./assets/favicon.svg) to `public/images/`. Add this line inside the head partial.

```html
<link rel="icon" type="image/svg+xml" href="/images/favicon.svg">
```

The favicon is the small icon on the browser tab. You can edit the SVG colors or use another icon.

## 2. Add an SVG logo

<!-- Screenshot: 26-brand-logo.png — Navbar close-up showing the SVG house beside Open House. -->

Use [logo.svg](./assets/logo.svg) or your own SVG. Replace the brand link in the nav partial with an inline SVG and the site name.

```html
<a class="brand" href="/">
    <svg class="logo" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" aria-hidden="true"><path d="M3 11 12 3l9 8v10h-6v-7H9v7H3z" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/></svg>
    Open House
</a>
```

The provided SVG uses `stroke="currentColor"`. Change its color from CSS instead of editing the path.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">.brand {
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.logo {
    width: 2rem;
    height: 2rem;
    color: var(--accent);
}</code></pre>

</details>
<br>

## 3. Add a gradient

<!-- Screenshot: 27-gradient.png — Navbar with the optional two-color gradient and readable brand/navigation. -->

Add a gradient variable inside your existing `html` color rules. Use two of your existing variables.

<details>
<summary><strong>💡 Suggested variable</strong></summary>

<p><strong>public/style.css – inside html</strong></p>
<pre><code class="language-css">--gradient: linear-gradient(120deg, var(--primary), var(--secondary));</code></pre>

</details>
<br>

Replace the navbar background with:

```css
background: var(--gradient);
```

Use `background`, which accepts both solid colors and gradients. Check that the links are readable.
