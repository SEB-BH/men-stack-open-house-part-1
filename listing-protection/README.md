<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">🎓 You Do: 6 – Protect CRUD</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to restrict Create, Update, and Delete to signed-in users.


Guests can currently change our data. Let's fix that.

## 1. Update the Views

<!-- Screenshot: 22-guest-show.png — A guest viewing a property with no Add Listing, Edit Listing or Delete Listing controls. -->
<!-- Screenshot: 23-signed-in-show.png — Same listing signed in, with Add Listing and Edit/Delete controls. -->

### Update the navbar

Move the Add Listing link inside `if (user)`. Leave Listings visible to everyone. Keep your brand and any optional styling.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/partials/nav.ejs – update only .nav-links</strong></p>
<pre><code class="language-html">&lt;div class="nav-links"&gt;
        &lt;a href="/listings"&gt;Listings&lt;/a&gt;
        &lt;% if (user) { %&gt;
            &lt;a href="/listings/new"&gt;Add Listing&lt;/a&gt;
            &lt;a href="/dashboard"&gt;Dashboard&lt;/a&gt;
            &lt;form action="/auth/signout?_method=DELETE" method="POST"&gt;
                &lt;button type="submit"&gt;Sign Out&lt;/button&gt;
            &lt;/form&gt;
        &lt;% } else { %&gt;
            &lt;a href="/auth/signup"&gt;Sign Up&lt;/a&gt;
            &lt;a href="/auth/signin"&gt;Sign In&lt;/a&gt;
        &lt;% } %&gt;
    &lt;/div&gt;</code></pre>

</details>
<br>

### Update the Show page

Wrap your existing `.actions` div in an EJS condition that checks `user`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/show.ejs – replace the .actions div</strong></p>
<pre><code class="language-html">&lt;% if (user) { %&gt;
    &lt;div class="actions"&gt;
        &lt;a class="button" href="/listings/&lt;%= foundListing._id %&gt;/edit"&gt;Edit Listing&lt;/a&gt;
        &lt;form action="/listings/&lt;%= foundListing._id %&gt;?_method=DELETE" method="POST"&gt;
            &lt;button class="delete-button" type="submit"&gt;Delete Listing&lt;/button&gt;
        &lt;/form&gt;
    &lt;/div&gt;
&lt;% } %&gt;</code></pre>

</details>
<br>

## 2. Protect the routes

Hiding a button is not enough. A user could still enter a URL or send a request directly.

Use your existing `isSignedIn` middleware in `server.js`. Protect New, Create, Edit, Update, and Delete. Keep Index and Show public.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>server.js – replace the listing routes, keeping them above the splat</strong></p>
<pre><code class="language-javascript">app.get('/listings', listingsCtrl.index)
app.get('/listings/new', isSignedIn, listingsCtrl.showNewForm)
app.post('/listings', isSignedIn, listingsCtrl.create)
app.get('/listings/:listingId', listingsCtrl.show)
app.get('/listings/:listingId/edit', isSignedIn, listingsCtrl.edit)
app.put('/listings/:listingId', isSignedIn, listingsCtrl.update)
app.delete('/listings/:listingId', isSignedIn, listingsCtrl.deleteListing)</code></pre>

</details>
<br>

## 3. Test the complete CRUD feature

<!-- Screenshot: 24-protected-route.png — Redirected Sign In page after a guest opens /listings/new directly. -->

| Guest | Signed-in user |
| --- | --- |
| Browse listings | Browse listings |
| View a listing | View a listing |
| Cannot access New/Edit | Can access New/Edit |
| Cannot Create/Update/Delete | Can Create/Update/Delete |

- Sign out and try to visit `/listings/new`. You should be redirected to Sign In.
- Try a listing's Edit URL directly.
- If using Postman, send a write request without a session cookie; it should redirect and not change the data.
- Sign in again and test the complete CRUD flow.

**Important:** Any signed-in user can currently edit any listing. In Part II we will use relationships to give only a listing's owner permission to edit or delete it.

Commit your work.

```bash
git add .
git commit -m "Complete Open House Part I"
```

Keep this project and its database for Part II.
