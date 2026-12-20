<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">Error Messages and the 404 Page</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to give users clear feedback when a request fails or a page does not exist.


## 1. Create an error message page

When a user enters the wrong password, our auth controller currently sends plain text. Let's give the message a page of its own.

<!-- Screenshot: 06-login-error.png — Styled or unstyled error page after entering an incorrect password, with navigation and Return home. -->

### Create the View

Create `views/error.ejs`. Include the shared partials and a main element. Add a heading, display `message` with EJS, and add a link back to Home.

```html
<%- include('./partials/head') %>
<body>
    <%- include('./partials/nav') %>
    <main>
        <h1>Something went wrong</h1>
        <p class="alert"><%= message %></p>
        <a href="/">Return home</a>
    </main>
</body>
</html>
```

### Render it with a Controller

Open `controllers/auth.js`. 

Here we have 2 error messages each in our `signUp` function and `signIn` function.

| Where | Message |
| --- | --- |
| Sign Up: username already taken | Username already taken. |
| Sign Up: password mismatch | Passwords must match. |
| Sign In: user not found | Login failed. Please try again. |
| Sign In: wrong password | Login failed. Please try again. |

For example:

```js
const signUp = async (req, res) => {
    
    const userInDatabase = await User.findOne({ username: req.body.username })
    
    if (userInDatabase) {
        return res.send('Username already taken')
    }
    
    if (req.body.password !== req.body.confirmPassword) {
        return res.send('Password and Confirm Password must match')
    }
    ...
```

Instead of simply sending a message, let's use our new error page to render a more user-friendly message.  Use `res.render()` and the `locals object` to render our error page AND send the appropriate message text.

![replace](./assets/replace-send-with-render.png)

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/auth.js – replace the return inside the username check</strong></p>
<pre><code class="language-javascript">return res.render('error.ejs', { message: 'Username already taken.' })</code></pre>

<p><strong>Inside the password mismatch check</strong></p>
<pre><code class="language-javascript">return res.render('error.ejs', { message: 'Passwords must match.' })</code></pre>

<p><strong>Inside both failed sign-in checks</strong></p>
<pre><code class="language-javascript">return res.render('error.ejs', { message: 'Login failed. Please try again.' })</code></pre>

</details>
<br>

`message` is just data we pass to EJS. The page is what the user sees. `return` stops the function.

![username-taken](./assets/username-taken.png)

### Optional: style the alert

Try making the message stand out with your danger color, a border and padding. We already gave the paragraph the class `alert`.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append if you like</strong></p>
<pre><code class="language-css">.alert {
    color: var(--danger);
    border: 1px solid var(--danger);
    padding: 1rem;
    border-radius: 0.5rem;
}</code></pre>

</details>
<br>

**Check:** Sign in using an incorrect password. Then try signing up with mismatched passwords.

![taken-styled](./assets/taken-styled.png)

## 2. Create a 404 page

A user might type a URL that does not exist.

<!-- Screenshot: 07-page-not-found.png — The 404 page with localhost:3000/not-a-page visible in the address bar. -->

### Create the View

Create `views/404.ejs`.

- Include the same shared partials and main.
- Show a message that the requested page could not be found.
- Add a link to Home.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/404.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('./partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('./partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;404 - Page Not Found&lt;/h1&gt;
        &lt;p&gt;We couldn't find the page you requested.&lt;/p&gt;
        &lt;a href="/"&gt;Return home&lt;/a&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

### Render it with a route

At the **bottom of your routes** in `server.js`, before `app.listen()`, add:

```javascript
app.get('/*splat', (req, res) => {
    res.status(404).render('404.ejs')
})
```

The `*splat` is a named wildcard in Express 5. If no earlier GET route matches, this one renders the 404 view. It is just a short route; it does not need to access the database.

> Every new route you add from this point must go **above the splat route**. Otherwise the splat may match first.

**Check:** Visit [http://localhost:3000/not-a-page](http://localhost:3000/not-a-page). Then go to Home and confirm it still works.

## What is the difference?

| Error page | 404 page |
| --- | --- |
| A controller finds a problem and passes a message to EJS. | No GET route matches a URL, so our splat route runs. |
| Example: wrong password. | Example: mistyped page URL. |

The splat does not catch database errors or exceptions inside existing routes. We are handling known problems here; Express still handles unexpected errors by default. We will reuse the message page when a listing is not found or a user is not allowed to edit it.
