<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">Style the Auth Template</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to apply reusable CSS to a MEN stack application.

## 1. Prepare the static files

Create a folder for our static files and add a stylesheet:

```bash
mkdir public
touch public/style.css
mkdir public/images
```

Download [property-placeholder.svg](./assets/property-placeholder.svg) and save it in `public/images/`. We'll use this image later when a property listing doesn't have a photo.

Make sure we have the following middleware in `server.js`:

```javascript
app.use(express.static('public'))
```

Link the stylesheet inside the `<head>` of `views/partials/head.ejs`:

```html
<link rel="stylesheet" href="/style.css">
```

## 2. Add a stylesheet

Let's create some reusable styles for our application. Feel free to change any of the CSS to make the website your own!

Add the following to `public/style.css`:

```css
@import url('https://fonts.googleapis.com/css2?family=DM+Sans&family=Manrope:wght@700&display=swap');

/* Color palette */

html {
    --primary: #005f73;
    --secondary: #001219;
    --accent: #ee9b00;
    --background: #f7f8f5;
    --surface: #ffffff;
    --text: #001219;
    --border: #d4ded9;
    --danger: #9b2226;
}

/* General styles */

* {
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
}

h1, h2, h3 {
    font-family: "Manrope", sans-serif;
}

a {
    color: var(--primary);
}

img {
    max-width: 100%;
}

/* Navbar */

nav {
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
    font-size: 1.25rem;
    font-weight: bold;
}

.nav-links {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 1rem;
}

/* Forms */

main form {
    max-width: 450px;
}

main form br {
    display: none;
}

input, textarea {
    display: block;
    width: 100%;
    padding: 0.75rem;
    margin-bottom: 1rem;
    border: 1px solid var(--border);
    border-radius: 0.5rem;
    font: inherit;
}

/* Buttons */

button, .button {
    display: inline-block;
    padding: 0.75rem 1rem;
    background: var(--primary);
    color: var(--surface);
    border: none;
    border-radius: 0.5rem;
    font: inherit;
    cursor: pointer;
    text-decoration: none;
}

button:hover, .button:hover {
    background: var(--secondary);
    color: var(--surface);
}

nav button {
    background: var(--surface);
    color: var(--primary);
}
```

By styling elements such as `input`, `form` and `button`, our existing pages will automatically receive these styles.

## 3. Create a navbar

Create `views/partials/nav.ejs`.

Our navbar should contain:

- A brand name (Open House) that links to Home.
- Sign Up and Sign In links when a user is signed out.
- Dashboard and Sign Out when a user is signed in.

We'll use the EJS conditional and Sign Out form from our existing Home page.

```html
<nav>
    <a class="brand" href="/">Open House</a>

    <div class="nav-links">
        <% if (user) { %>
            <a href="/dashboard">Dashboard</a>

            <form action="/auth/signout?_method=DELETE" method="POST">
                <button type="submit">Sign Out</button>
            </form>
        <% } else { %>
            <a href="/auth/signup">Sign Up</a>
            <a href="/auth/signin">Sign In</a>
        <% } %>
    </div>
</nav>
```

<!-- <details>
<summary><strong>💡 View solution</strong></summary>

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

</details> -->

## 4. Update our existing pages

Add the navbar partial immediately after the opening `<body>` tag on each page. Wrap the remaining page content in a `<main>` element.

Since our authentication links and Sign Out form are now in the navbar, we can simplify the content of our Home page.

### `views/home.ejs`

```html
<%- include('./partials/head') %>
<body>
    <%- include('./partials/nav') %>

    <main>
        <% if (user) { %>
            <h1>Welcome, <%= user.username %>!</h1>
        <% } else { %>
            <h1>Welcome to Open House!</h1>
        <% } %>

        <p>Find your next home.</p>
    </main>
</body>
</html>
```

Make the same structural changes to:

- `views/dashboard.ejs`
- `views/auth/sign-in.ejs`
- `views/auth/sign-up.ejs`

Remember to use the correct relative path to the navbar partial!

You do not need to change the existing forms, inputs, or controller functions.

<!-- Screenshot: Navbar when signed out -->
![nav-signed-out](./assets/nav-signed-out.png)

<!-- Screenshot: Navbar when signed in -->
![nav-signed-in](./assets/nav-signed-in.png)


## 🎓 You Do: Personalize your application


Make the application your own by choosing a color palette and fonts.

### Color palettes

Change the values of your CSS variables to create a different theme. Keep the variable names the same.

| Theme | Primary | Secondary | Accent | Background |
| --- | --- | --- | --- | --- |
| Teal & Gold | `#005f73` | `#001219` | `#ee9b00` | `#f7f8f5` |
| Desert Terracotta | `#9b2226` | `#542521` | `#e9d8a6` | `#faf4ed` |
| Coastal Navy | `#264653` | `#142c38` | `#f4a261` | `#f0f5f7` |
| Garden Olive | `#3c573b` | `#233524` | `#e9c46a` | `#f4f5ed` |
| Dusty Rose | `#805568` | `#523443` | `#f4acb7` | `#fff5f7` |

Find more inspiration at [Coolors](https://coolors.co/palettes/trending).

<!-- Screenshot: Styled Home page -->

<!-- Screenshot: Styled Sign In page -->

<!-- Screenshot: Styled Sign Up page -->

### Google Font combinations

Using one font for headings and another for regular text can give your website more personality.

| Heading font | Body font | Style |
| --- | --- | --- |
| Manrope | DM Sans | Modern |
| Playfair Display | Lato | Elegant |
| Space Grotesk | Inter | Contemporary |
| Cormorant Garamond | Montserrat | Luxury |
| Outfit | Nunito | Friendly |

Explore more fonts at [Google Fonts](https://fonts.google.com/).

## Test your work

- Visit Home, Sign In, Sign Up and Dashboard.
- Sign in and sign out to check the navbar.
- Resize your browser to check your layout.

When you are happy with your styling, commit your changes!

```bash
git add .
git commit -m "Style the auth template"
```