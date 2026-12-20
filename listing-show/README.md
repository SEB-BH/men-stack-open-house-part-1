<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">🎓 You Do: 4 – Read One Listing</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to display a single property using its ID.


## 1. Build the Show page

<!-- Screenshot: 17-listing-show.png — Show page for one listing with address, photo, city, size and price; no Edit or Delete yet. -->

We'd like for the user to be able to click on a listing to view more details about that listing.

### Create the View

Create `views/listings/show.ejs`.

- Include the shared partials and main.
- Add a temporary `h1` that says 'Show Page' for now.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/show.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Show Page&lt;/h1&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

### Render it with a Controller

- Create a `show` function. 
- Use that function to render show.ejs

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add</strong></p>
<pre><code class="language-javascript">const show = (req, res) =&gt; {
    res.render('listings/show.ejs')
}</code></pre>

</details>
<br>

### Export and add the route

- Add the route **after** `/listings/new` but **before** the splat, so Express does not mistake "new" for an ID.
- Use our [Route Chart](../listing-model/README.md#3-keep-this-route-chart-nearby) for help.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>Update module.exports</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create, show }</code></pre>

<p><strong>server.js</strong></p>
<pre><code class="language-javascript">app.get('/listings/:listingId', listingsCtrl.show)</code></pre>

</details>
<br>

### Add Navigation

- Add a 'View Listing' link to the bottom of each listing card in `views/listings/index.ejs`.
- Be sure to include the Listing's ID in the route.
- Give it a class name of `button` so it will be styled like a button.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/index.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Property Listings&lt;/h1&gt;
        &lt;% if (listings.length === 0) { %&gt;
            &lt;p&gt;No listings yet.&lt;/p&gt;
        &lt;% } %&gt;

        &lt;div class="listings"&gt;
            &lt;% listings.forEach((listing) =&gt; { %&gt;
                &lt;article class="listing-card"&gt;
                    &lt;img src="&lt;%= listing.image %&gt;" alt="Property at &lt;%= listing.streetAddress %&gt;"&gt;
                    &lt;h2&gt;&lt;%= listing.streetAddress %&gt;&lt;/h2&gt;
                    &lt;p&gt;&lt;%= listing.city %&gt; · &lt;%= listing.size %&gt; m²&lt;/p&gt;
                    &lt;p class="price"&gt;BHD &lt;%= listing.price %&gt;&lt;/p&gt;
                    &lt;a class="button" href="/listings/&lt;%= listing._id %&gt;"&gt;View Listing&lt;/a&gt;
                &lt;/article&gt;
            &lt;% }) %&gt;
        &lt;/div&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

![view-listings](./assets/view-listing.png)

![show](./assets/show-page.png)

### Connect the Data

- Back in the show controller function, check that you're able to console.log the ID of the listing (we defined the name of this variable back on server.js).
- Find a listing with `Listing.findById()`(don't forget to pass it the ID of the listing); Remember database calls are asynchronous!
- Save the returned listing as `foundListing` and pass it to the view. 
- If the listing doesn't exist (nothing is returned from `Listing.findById()`), return our error page instead - the `!` operator will be helpful here. (Use this fake mongo id for testing: **6b27bcf6340507e3a20eb364**)

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add</strong></p>
<pre><code class="language-javascript">const show = async (req, res) =&gt; {
    console.log(req.params.listingId)
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.render('error.ejs', { message: 'Listing not found.' })
    }
    res.render('listings/show.ejs', { listing: foundListing })
}</code></pre>

</details>
<br>


### Update the View

Display the Listing details inside `views/listings/show.ejs`.

- Change the `h1` to be the listing's streetAddress.
- Display the, image, city, size, and price of `foundListing`.
- City, size, and price should be `p` elements.
- Give the image class `property-image` and the price class `price`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/show.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;&lt;%= listing.streetAddress %&gt;&lt;/h1&gt;
        &lt;img class="property-image" src="&lt;%= listing.image %&gt;" alt="Property at &lt;%= listing.streetAddress %&gt;"&gt;
        &lt;p&gt;&lt;%= listing.city %&gt; · &lt;%= listing.size %&gt; m²&lt;/p&gt;
        &lt;p class="price"&gt;BHD &lt;%= listing.price %&gt;&lt;/p&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

## 2. Style the Show image

Give the property image a larger width than the card images without stretching it.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">.property-image {
    width: 100%;
    max-width: 650px;
    border-radius: 0.5rem;
}</code></pre>

</details>
<br>

**Check:** Open two different listings from Index. Confirm the correct data appears. If a valid-shaped listing ID no longer exists, you should see the error page. An invalid ObjectId format or unexpected database exception is still handled by Express’s default error response.

![details](./assets/details.png)