<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">🎓 You Do: 3 – Create and Read All</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to save new listing documents and display them on the Index page.


## 1. Save a listing

Our New form is ready. Its action is POST `/listings`.

<!-- Screenshot: 12-create-listing.png — New Listing form filled with one example property before submission. -->
<!-- Screenshot: 13-compass-created-listings.png — Compass showing multiple created Listing documents, including Number fields and image path. -->

### Connect it with a Controller

Create a `create` function in `controllers/listings.js`.

- Console.log `req.body` and see if you're able to see the New Listing form data; send a message "listing created" back to the browser.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add create</strong></p>
<pre><code class="language-javascript">const create = (req, res) =&gt; {
    console.log(req.body)
    res.send('created a listing')
}</code></pre>

</details>
<br>

### Export and add the route

- Export it and add its [route](../listing-model/README.md#3-keep-this-route-chart-nearby) in `server.js`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>Update module.exports</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create }</code></pre>

<p><strong>server.js – above the splat</strong></p>
<pre><code class="language-javascript">app.post('/listings', listingsCtrl.create)</code></pre>

</details>
<br>

### Test your work

Create at least three listings. Use your own data or [optional sample listings and stock image URLs](../references/sample-listings.md). Try at least one test where you leave the image field empty to see what that looks like in the terminal.

### Connect it to the database

Finish the `create` controller function.

- Use the `Listing` model to save to the database with `Listing.create()` (don't forget to pass the form data to your create() method).
- Don't forget that database calls are asynchronous actions.
- Console.log your returned Listing object - check for an `_id` and the value of `image` (is our default working?).
- You can also check [MongoDB Compass](https://www.mongodb.com/) to see if a Listing was saved.
- Instead of sending a message with `res.send`, redirect to `/listings`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add create</strong></p>
<pre><code class="language-javascript">const create = async (req, res) =&gt; {
    console.log(req.body)
    const newListing = await Listing.create(req.body)
    console.log(newListing)
    res.redirect('/listings')
}</code></pre>

</details>
<br>

![empty-string](./assets/empty-string.png)

**UH OH** our saved Listing is showing an empty string for image instead of using our default!  That's because the form is sending an empty string, and MongoDB counts that as text.  So let's update our controller to completely delete the image field if it's empty.  Add the following check to your create controller:

```js
if (req.body.image === '') {
    delete req.body.image
}
```

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add create</strong></p>
<pre><code class="language-javascript">const create = async (req, res) =&gt; {
    if (req.body.image === '') {
        delete req.body.image
    }
    const newListing = await Listing.create(req.body)
    console.log(newListing)
    res.redirect('/listings')
}</code></pre>

</details>
<br>


## 2. Display the Listings

<!-- Screenshot: 14-listings-before-css.png — Index page showing listing addresses, photos, prices and links before card layout styles. -->

### Connect the Data

Let's go back to the `index` controller. 

- Use `Listing.find()` to get all the Listings from the database
- Save the array it returns as `allListings` and pass `allListings` to the view. Remember that database calls are asynchronous!
- Try console.logging `allListings` to see if you're able to view an array of Listings.
- Use the locals object to pass the `allListings` to our index view as `listings`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – replace index</strong></p>
<pre><code class="language-javascript">const index = async (req, res) =&gt; {
    const allListings = await Listing.find()
    console.log(allListings)
    res.render('listings/index.ejs', { listings: allListings })
}</code></pre>

</details>
<br>

![all-listings](./assets/all-listings.png)

### Update the View

In `views/listings/index.ejs`, replace the temporary paragraph.

- Display a message if there are no listings (if our listings array has a length of 0).
- Create a div with class `listings`.
- Loop through `listings`.
- Make one article element with class `listing-card` per listing.
- Inside the article, show **image**, **street address** as an `h2`, **city and size** as a `p`, and price as a `p` with a class of `price`.
- Add a View Listing link (class `button`) to `/listings/ID`.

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
                &lt;/article&gt;
            &lt;% }) %&gt;
        &lt;/div&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

**Check:** Refresh Listings. All your data should appear. 


## 3. Style the listing cards

<!-- Screenshot: 15-listing-cards.png — Desktop Index showing at least three styled cards in a flexbox row. -->
<!-- Screenshot: 16-listings-mobile.png — Narrow browser showing the cards wrapping onto separate rows. -->

### Arrange the cards

Use flexbox on `.listings` so the cards sit side by side. Let the cards wrap.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">.listings {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
}</code></pre>

</details>
<br>

### Style one card

- Give `.listing-card` a width, padding, border, and your surface color.
- Give its images the same height. `object-fit: cover` crops images rather than stretching them.
- Make the price stand out.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">.listing-card {
    width: 300px;
    max-width: 100%;
    padding: 1rem;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 0.5rem;
}

.listing-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 0.5rem;
}</code></pre>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">.price {
    color: var(--primary);
    font-size: 1.25rem;
    font-weight: bold;
}</code></pre>

</details>
<br>

**Check:** Make the browser narrower. Your cards should wrap without overflowing. **Some listings may be missing images** - you can delete them from your database if it bothers you.

![cards](./assets/cards.png)



<!--                     &lt;a class="button" href="/listings/&lt;%= listing._id %&gt;"&gt;View Listing&lt;/a&gt; -->


