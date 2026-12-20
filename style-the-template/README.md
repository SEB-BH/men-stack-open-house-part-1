<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">🎓 You Do: Style the Auth Template</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to style the current auth template with reusable CSS.


We already have Home, Sign In, Sign Up, and Dashboard pages. Let's give them a consistent look. Complete each small task before moving on.

## 1. Connect a stylesheet

### Prepare static files

Create the public folder, CSS file, and images folder.

```bash
mkdir public
touch public/style.css
mkdir public/images
```

Right click and save [property-placeholder.svg](./assets/property-placeholder.svg) to `public/images/`. We will use it when a listing has no image.

In `server.js`, check that you already have this middleware before your routes. Add it if it is missing.

```javascript
app.use(express.static('public'))
```

### Link the stylesheet

In `views/partials/head.ejs`, change the page title to Open House and link `/style.css` inside the head. Every page already uses this partial.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/partials/head.ejs – inside head</strong></p>
<pre><code class="language-html">&lt;title&gt;Open House&lt;/title&gt;
&lt;link rel="stylesheet" href="/style.css"&gt;</code></pre>

</details>
<br>

**Check:** Give your body a temporary background color of red, then refresh your page to check that your stylesheet is connected. Delete this rule after confirming.

## 2. Create a brand palette

<!-- Screenshot: 01-theme.png — Home page immediately after choosing the font and background (before adding the navbar). -->

### Create color variables

Pick your palette. You can use [Coolors](https://coolors.co/palettes/trending) to find inspiration. Keep these variable names, but choose your own values.  Define these variabes in an `html` rule, for example: `html {--primary: #005f73;}`

| Variable | What we use it for |
| --- | --- |
| `--primary` | Main brand color and buttons |
| `--secondary` | A second dark color |
| `--accent` | Small accents |
| `--background` | Page background |
| `--surface` | Cards and light text on dark backgrounds in our example |
| `--text` | Regular text |
| `--border` | Borders |
| `--danger` | Errors and delete buttons |

<details>
<summary><strong>💡 Suggested palette</strong></summary>

<p><strong>public/style.css – after the font import</strong></p>
<pre><code class="language-css">html {
    --primary: #005f73;
    --secondary: #001219;
    --accent: #ee9b00;
    --background: #f7f8f5;
    --surface: #ffffff;
    --text: #001219;
    --border: #d4ded9;
    --danger: #9b2226;
}</code></pre>

</details>
<br>

### Style the page

- Remove the body's default margin.
- Use your background and text colors.
- Give the main content some space around it.
- Set `box-sizing: border-box` so padding and borders fit inside the width you set.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background: var(--background);
    color: var(--text);
    font-family: "DM Sans", sans-serif;
}

main {
    width: 90%;
    max-width: 1100px;
    margin: 2rem auto;
}</code></pre>

</details>
<br>

### Choose a Google Font

Pick a font from [Google Fonts](https://fonts.google.com/). Add its import at the top of `public/style.css`. We will use it in the body rule below.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – first line</strong></p>
<pre><code class="language-css">@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;700&amp;display=swap');</code></pre>

</details>
<br>

Want two fonts? For example, use Manrope for headings and DM Sans for regular text. This is optional.

<details>
<summary><strong>💡 Optional header only font</strong></summary>

<p><strong>Add the second import at the top of public/style.css</strong></p>
<pre><code class="language-css">@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;700&amp;family=Manrope:wght@700&amp;display=swap');</code></pre>

<p><strong>Add after your CSS imports</strong></p>
<pre><code class="language-css">h1, h2, h3 {
    font-family: "Manrope", sans-serif;
}</code></pre>

</details>
<br>


**Check:** Refresh the Home page. The font and background should change. We will add the main element next.

![font-palette](./assets/font-palete.png)

## 3. Create the navbar

<!-- Screenshot: 02-navbar-guest.png — Home page signed out, showing the Open House brand, Sign Up, Sign In, and centered main content. -->
<!-- Screenshot: 03-navbar-user.png — Home page signed in, showing the brand, Dashboard, and Sign Out. -->

### Create the View

Create `views/partials/nav.ejs`.

- Use a `nav` element.
- Make a link to Home with the class `brand`.
- Put the navigation links in a div with class `nav-links`.
- Show Dashboard and Sign Out when `user` exists. Otherwise, show Sign Up and Sign In.
- Use your existing Sign Out form (it sends a DELETE request using method override).

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/partials/nav.ejs</strong></p>
<pre><code class="language-html">&lt;nav&gt;
    &lt;a class="brand" href="/"&gt;Open House&lt;/a&gt;
    &lt;div class="nav-links"&gt;
        &lt;% if (user) { %&gt;
            &lt;a href="/dashboard"&gt;Dashboard&lt;/a&gt;
            &lt;form action="/auth/signout?_method=DELETE" method="POST"&gt;
                &lt;button type="submit"&gt;Sign Out&lt;/button&gt;
            &lt;/form&gt;
        &lt;% } else { %&gt;
            &lt;a href="/auth/signup"&gt;Sign Up&lt;/a&gt;
            &lt;a href="/auth/signin"&gt;Sign In&lt;/a&gt;
        &lt;% } %&gt;
    &lt;/div&gt;
&lt;/nav&gt;</code></pre>

</details>
<br>

### Add it to existing pages

Include the nav partial just inside `body`. Wrap each page's content in a `main` tag. Move the old authentication links and Sign Out form out of Home (we have them in the navbar now).

Start with Home.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/home.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('./partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('./partials/nav') %&gt;
    &lt;main&gt;
        &lt;% if (user) { %&gt;
            &lt;h1&gt;Welcome, &lt;%= user.username %&gt;!&lt;/h1&gt;
        &lt;% } else { %&gt;
            &lt;h1&gt;Welcome to Open House!&lt;/h1&gt;
        &lt;% } %&gt;
        &lt;p&gt;Find your next home.&lt;/p&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

Do the same on Dashboard, Sign In, and Sign Up. Use the appropriate relative path: `./partials/nav` from Dashboard and `../partials/nav` from the auth folder.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/dashboard.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('./partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('./partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;&lt;%= user.username %&gt;'s Dashboard&lt;/h1&gt;
        &lt;p&gt;Only signed-in users can see this page.&lt;/p&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

For both auth pages, keep the existing form code. Just add the partial and main wrapper.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/auth/sign-in.ejs and views/auth/sign-up.ejs – page structure</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;!-- Keep the existing heading and form here. --&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

### Style the navbar

Give the navbar a background and use flexbox to arrange the brand and the links. Use flexbox inside `.nav-links` too, so the links stay next to each other. Allow them to wrap when the window gets narrow.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 1rem;
    padding: 1rem;
    background: var(--primary);
}

nav a {
    color: var(--surface);
    text-decoration: none;
}

nav a:hover {
    text-decoration: underline;
}

.brand {
    font-weight: bold;
    font-size: 1.25rem;
}

.nav-links {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 1rem;
}</code></pre>

</details>
<br>

**Check:** Sign in and sign out. Make sure the correct links appear. Try a narrow browser window.

## 4. Style the forms

<!-- Screenshot: 04-sign-in.png — Sign In page showing the styled form and submit button. -->
<!-- Screenshot: 05-sign-up.png — Sign Up page showing all three fields and matching form/button styling. -->

### Update the Views

In Sign In and Sign Up, give the inputs proper labels. Replace text before each input with a label; make its `for` match the input's `id`. Keep the form actions, methods, and names the same.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/auth/sign-in.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Sign In&lt;/h1&gt;
        &lt;form action="/auth/signin" method="POST"&gt;
            &lt;label for="username"&gt;Username&lt;/label&gt;
            &lt;input type="text" id="username" name="username" required&gt;

            &lt;label for="password"&gt;Password&lt;/label&gt;
            &lt;input type="password" id="password" name="password" required&gt;

            &lt;button type="submit"&gt;Sign In&lt;/button&gt;
        &lt;/form&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/auth/sign-up.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Create an account&lt;/h1&gt;
        &lt;form action="/auth/signup" method="POST"&gt;
            &lt;label for="username"&gt;Username&lt;/label&gt;
            &lt;input type="text" id="username" name="username" required&gt;

            &lt;label for="password"&gt;Password&lt;/label&gt;
            &lt;input type="password" id="password" name="password" required&gt;

            &lt;label for="confirmPassword"&gt;Confirm Password&lt;/label&gt;
            &lt;input type="password" id="confirmPassword" name="confirmPassword" required&gt;

            &lt;button type="submit"&gt;Sign Up&lt;/button&gt;
        &lt;/form&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

### Style the form controls

- Limit the width of forms inside main.
- Put each input on a new line.
- Give inputs and textareas comfortable padding, a border, and space underneath.
- Keep field text readable.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">main form {
    max-width: 450px;
}

input, textarea {
    display: block;
    width: 100%;
    padding: 0.75rem;
    margin: 0.25rem 0 1rem;
    border: 1px solid var(--border);
    border-radius: 0.5rem;
    font: inherit;
}</code></pre>

</details>
<br>

### Style buttons

Give buttons a consistent color, padding, and border radius. Include `.button` in the selector so later we can style links like buttons. Change their appearance on hover. Make the Sign Out button easy to see on the navbar.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">button, .button {
    display: inline-block;
    padding: 0.75rem 1rem;
    background: var(--primary);
    color: var(--surface);
    border: 0;
    border-radius: 0.5rem;
    font: inherit;
    text-decoration: none;
    cursor: pointer;
}

button:hover, .button:hover {
    background: var(--secondary);
    color: var(--surface);
}

nav button {
    background: var(--surface);
    color: var(--primary);
}</code></pre>

</details>
<br>

**Check:** Test both auth forms. Confirm the navbar and form buttons work. Do not remove the browser's keyboard focus outline.

Commit your changes. You can change your design at any time. Optional favicon, logo, and gradient instructions are in the [branding level-up](../branding/README.md).
