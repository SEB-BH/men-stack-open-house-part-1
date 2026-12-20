<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">🎓 You Do: 2 – Index and New Pages</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to build the Index and New pages and connect their GET routes.


## 1. Create the Index page

<!-- Screenshot: 10-index-skeleton.png — Property Listings page with a temporary paragraph and a Listings link in the navbar. -->

### Create the View

Create `views/listings/index.ejs`.

- Include `../partials/head` and `../partials/nav`. Remember your opening and closing body tags and closing html tag.
- Add a main element with a Property Listings heading and a temporary paragraph.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/index.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Property Listings&lt;/h1&gt;
        &lt;p&gt;Listings will go here.&lt;/p&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

### Render it with a Controller

- Add an `index` controller that renders the file.
- Export it and add its GET route in `server.js`, above the splat. Use our [Route Chart](../listing-model/README.md#3-keep-this-route-chart-nearby).

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add</strong></p>
<pre><code class="language-javascript">const index = (req, res) =&gt; {
    res.render('listings/index.ejs')
}</code></pre>

<p><strong>Update module.exports</strong></p>
<pre><code class="language-javascript">module.exports = { index }</code></pre>

<p><strong>server.js – add route</strong></p>
<pre><code class="language-javascript">app.get('/listings', listingsCtrl.index)</code></pre>

</details>
<br>


### Add Navigation

Add a Listings link inside our nav partial, within the `.nav-links` div, before the user condition, so everyone can see it.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/partials/nav.ejs – inside .nav-links</strong></p>
<pre><code class="language-html">&lt;a href="/listings"&gt;Listings&lt;/a&gt;</code></pre>

</details>
<br>

**Check:** Click Listings. You should see the heading.

![listings-skeleton](./assets/listings-skeleton.png)

## 2. Create the New page

<!-- Screenshot: 11-new-listing-form.png — New Listing form with five fields, Create Listing button, and Add Listing navigation. -->

### Create the View

Create `views/listings/new.ejs`. Use the same page structure.

Build a form with action `/listings`, method POST, and the inputs below.

| Label | Name and id | Type | Extra attributes |
| --- | --- | --- | --- |
| Street Address | `streetAddress` | text | required |
| City / Area | `city` | text | required |
| Price (BHD) | `price` | number | `min="0" step="0.001" required` |
| Size (m²) | `size` | number | `min="1" step="1" required` |
| Image URL (optional) | `image` | text | optional |

Add labels and a Create Listing submit button.

We use `step="0.001"` for BHD and whole square meters for size. Use `type="text"` for image: it may contain either a remote URL or our local placeholder path.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/new.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;New Listing&lt;/h1&gt;
        &lt;form action="/listings" method="POST"&gt;
            &lt;label for="streetAddress"&gt;Street Address&lt;/label&gt;
            &lt;input id="streetAddress" name="streetAddress" type="text" required&gt;

            &lt;label for="city"&gt;City / Area&lt;/label&gt;
            &lt;input id="city" name="city" type="text" required&gt;

            &lt;label for="price"&gt;Price (BHD)&lt;/label&gt;
            &lt;input id="price" name="price" type="number" min="0" step="0.001" required&gt;

            &lt;label for="size"&gt;Size (m²)&lt;/label&gt;
            &lt;input id="size" name="size" type="number" min="1" step="1" required&gt;

            &lt;label for="image"&gt;Image URL (optional)&lt;/label&gt;
            &lt;input id="image" name="image" type="text" placeholder="https://images.pexels.com/..."&gt;

            &lt;button type="submit"&gt;Create Listing&lt;/button&gt;
        &lt;/form&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

### Render it with a Controller

Create and export the `showNewForm` function; add its [GET route](../listing-model/README.md#3-keep-this-route-chart-nearby) in `server.js`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js</strong></p>
<pre><code class="language-javascript">const showNewForm = (req, res) =&gt; {
    res.render('listings/new.ejs')
}</code></pre>

<p><strong>Update module.exports</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm }</code></pre>

<p><strong>server.js – above the splat</strong></p>
<pre><code class="language-javascript">app.get('/listings/new', listingsCtrl.showNewForm)</code></pre>

</details>
<br>

### Add Navigation

Put an Add Listing link after Listings (outside the user condition for now). We will move it when we protect the routes.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/partials/nav.ejs</strong></p>
<pre><code class="language-html">&lt;a href="/listings/new"&gt;Add Listing&lt;/a&gt;</code></pre>

</details>
<br>

**Check:** Click Add Listing. The form should display with your existing styles. Try entering a price with decimals. Do not submit yet.

![new-listing](./assets/new-listing.png)