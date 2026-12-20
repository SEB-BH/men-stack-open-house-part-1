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

- Create a new object called `listingData`.
- Copy the five listing fields from `req.body`.
- Use the placeholder path if the image field is empty.
- Save with `Listing.create()`.
- Redirect to `/listings`.

We choose which fields to copy instead of passing all of req.body to the model.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add create</strong></p>
<pre><code class="language-javascript">const create = async (req, res) =&gt; {
    const listingData = {}
    listingData.streetAddress = req.body.streetAddress
    listingData.city = req.body.city
    listingData.price = req.body.price
    listingData.size = req.body.size
    listingData.image = req.body.image || '/images/property-placeholder.svg'
    await Listing.create(listingData)
    res.redirect('/listings')
}</code></pre>

</details>
<br>

### Export and add the route

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>Update module.exports</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create }</code></pre>

<p><strong>server.js – above the splat</strong></p>
<pre><code class="language-javascript">app.post('/listings', listingsCtrl.create)</code></pre>

</details>
<br>

### Test your work

Create at least three listings. Use your own data or [optional sample listings and stock image URLs](../references/sample-listings.md). Leave one image field empty.

Check them in Compass. The Index is still a temporary page, but the documents should exist.

## 2. Display the Listings

<!-- Screenshot: 14-listings-before-css.png — Index page showing listing addresses, photos, prices and links before card layout styles. -->

### Update the View

In `views/listings/index.ejs`, replace the temporary paragraph.

- Display a message if there are no listings.
- Create a div with class `listings`.
- Use EJS to loop through `allListings`.
- Make one article with class `listing-card` per listing.
- Show image, street address, city, size, and price (class `price`).
- Add a View Listing link (class `button`) to `/listings/ID`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/index.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Property Listings&lt;/h1&gt;
        &lt;% if (allListings.length === 0) { %&gt;
            &lt;p&gt;No listings yet.&lt;/p&gt;
        &lt;% } %&gt;

        &lt;div class="listings"&gt;
            &lt;% allListings.forEach((listing) =&gt; { %&gt;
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

### Connect the Data

Replace the `index` controller. Use `Listing.find()` and pass `allListings` to the view. Do not refresh until the controller passes that data.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – replace index</strong></p>
<pre><code class="language-javascript">const index = async (req, res) =&gt; {
    const allListings = await Listing.find()
    res.render('listings/index.ejs', { allListings })
}</code></pre>

</details>
<br>

**Check:** Refresh Listings. All your data should appear. We will make the View Listing links work in the next section.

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

**Check:** Make the browser narrower. Your cards should wrap without overflowing.
