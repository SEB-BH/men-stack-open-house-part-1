<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">🎓 You Do: 5 – Update and Delete</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to update and delete a listing using its ID.


## 1. Create the Edit page

<!-- Screenshot: 18-edit-form.png — Edit Listing form with the existing values pre-filled. -->

Users need to be able to edit and delete their listings.  As you build edit and delete, ask yourself - can ANY user edit or delete ANY listing?  How can we prevent that?

For the best user experience, the edit form should pre-populate with the details for that listing.

### Create the View

Create `views/listings/edit.ejs`. Copy the New page as a starting point.

- Change the `h1` to Edit Listing
- Change the button text to Save Changes.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/new.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Edit Listing&lt;/h1&gt;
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

            &lt;button type="submit"&gt;Save Changes&lt;/button&gt;
        &lt;/form&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

### Render it with a Controller

- Create `edit` in the listings controller. 
- Render our new edit form.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add</strong></p>
<pre><code class="language-javascript">const edit =  (req, res) =&gt; {
    res.render('listings/edit.ejs')
}</code></pre>

<p><strong>Update module.exports</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create, show, edit }</code></pre>

<p><strong>server.js – above the splat</strong></p>
<pre><code class="language-javascript">app.get('/listings/:listingId/edit', listingsCtrl.edit)</code></pre>

</details>
<br>

### Export and add the route

- Remember, we need to eventually pre-populate our form with the listing details, so this route needs the listing id.
- Use our [Route Chart](../listing-model/README.md#3-keep-this-route-chart-nearby) for help.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>Update module.exports</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create, show, edit }</code></pre>

<p><strong>server.js</strong></p>
<pre><code class="language-javascript">app.get('/listings/:listingId/edit', listingsCtrl.edit)</code></pre>

</details>
<br>

### Add Navigation

- On Show, add a div with class `actions` under the price (still inside the `main` tags). 
- Inside it, add an Edit Listing link with class `button`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/show.ejs</strong></p>
<pre><code class="language-html">&lt;div class="actions"&gt;
    &lt;a class="button" href="/listings/&lt;%= listing._id %&gt;/edit"&gt;Edit Listing&lt;/a&gt;
&lt;/div&gt;</code></pre>

</details>
<br>

![edit-button](./assets/edit-button.png)
![save-changes](./assets/save-changes.png)

### Connect the Data 
- Find the listing just like we did in `show` and console.log it. Remember database calls are asynchronous!
- Save the returned object as `foundListing`
- Render Edit and send `foundListing` as `listing` in the locals object. 
- Return the error page if it was not found.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add</strong></p>
<pre><code class="language-javascript">const edit = async (req, res) =&gt; {
    const foundListing = await Listing.findById(req.params.listingId)
    console.log(foundListing)
    if (!foundListing) {
        return res.render('error.ejs', { message: 'Listing not found.' })
    }
    res.render('listings/edit.ejs', { listing: foundListing })
}</code></pre>

</details>
<br>

![found-listing](./assets/found-listing.png)

### Update the View

- Give each input a `value` from the `listing` you sent to the view.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/edit.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Edit Listing&lt;/h1&gt;
        &lt;form action="/listings" method="POST"&gt;
            &lt;label for="streetAddress"&gt;Street Address&lt;/label&gt;
            &lt;input id="streetAddress" name="streetAddress" type="text" value="&lt;%= listing.streetAddress %&gt;" required&gt;

            &lt;label for="city"&gt;City / Area&lt;/label&gt;
            &lt;input id="city" name="city" type="text" value="&lt;%= listing.city %&gt;" required&gt;

            &lt;label for="price"&gt;Price (BHD)&lt;/label&gt;
            &lt;input id="price" name="price" type="number" value="&lt;%= listing.price %&gt;" min="0" step="0.001" required&gt;

            &lt;label for="size"&gt;Size (m²)&lt;/label&gt;
            &lt;input id="size" name="size" type="number" value="&lt;%= listing.size %&gt;" min="1" step="1" required&gt;

            &lt;label for="image"&gt;Image URL (optional)&lt;/label&gt;
            &lt;input id="image" name="image" type="text" value="&lt;%= listing.image %&gt;" placeholder="https://images.pexels.com/..."&gt;

            &lt;button type="submit"&gt;Save Changes&lt;/button&gt;
        &lt;/form&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

**Check:** Click Edit Listing. The existing values should appear in the form. Do not submit yet.

![prepopulated](./assets/prepopulated.png)

## 2. Save changes

<!-- Screenshot: 19-updated-listing.png — Show page with updated price or size after saving changes. -->

### Connect it with a Controller

The Edit form is nearly ready.  Now we need to work on what happens when you press the 'Save Changes' button.

- Create an `update` function.
- Res.send a message stating "The form submitted successfully"

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add</strong></p>
<pre><code class="language-javascript">const update = (req, res) =&gt; {
    res.send('The form submitted successfully')
}</code></pre>

</details>
<br>

### Export and add the route

- Export the `update` function.
- Add a route to `server.js` that will run this function.
- This function will eventually need to update a specific listing in the database, so it will need that listing's ID.
- Use our [Route Chart](../listing-model/README.md#3-keep-this-route-chart-nearby) for help.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>Update module.exports</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create, show, edit, update }</code></pre>

<p><strong>server.js – above the splat</strong></p>
<pre><code class="language-javascript">app.put('/listings/:listingId', listingsCtrl.update)</code></pre>

</details>
<br>

### Update the View

- Change the action so that it matches our new route and uses `methodOverride` middleware.
- Keep the form method POST.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/edit.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Edit Listing&lt;/h1&gt;
        &lt;form action="/listings/&lt;%= foundListing._id %&gt;?_method=PUT" method="POST"&gt;
            &lt;label for="streetAddress"&gt;Street Address&lt;/label&gt;
            &lt;input id="streetAddress" name="streetAddress" type="text" value="&lt;%= foundListing.streetAddress %&gt;" required&gt;

            &lt;label for="city"&gt;City / Area&lt;/label&gt;
            &lt;input id="city" name="city" type="text" value="&lt;%= foundListing.city %&gt;" required&gt;

            &lt;label for="price"&gt;Price (BHD)&lt;/label&gt;
            &lt;input id="price" name="price" type="number" value="&lt;%= foundListing.price %&gt;" min="0" step="0.001" required&gt;

            &lt;label for="size"&gt;Size (m²)&lt;/label&gt;
            &lt;input id="size" name="size" type="number" value="&lt;%= foundListing.size %&gt;" min="1" step="1" required&gt;

            &lt;label for="image"&gt;Image URL (optional)&lt;/label&gt;
            &lt;input id="image" name="image" type="text" value="&lt;%= foundListing.image %&gt;" placeholder="https://images.pexels.com/..."&gt;

            &lt;button type="submit"&gt;Save Changes&lt;/button&gt;
        &lt;/form&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

</details>
<br>

### Connect the Data

- Find the listing; return the error page if it is missing just like we did in our edit function.
- Build a `listingData` object as you did in Create.
- Use `Listing.findByIdAndUpdate()` to update the listing.
- Pass `{ runValidators: true }` so Mongoose checks the schema on updates.
- Redirect to the Show page.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add</strong></p>
<pre><code class="language-javascript">const update = async (req, res) =&gt; {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.render('error.ejs', { message: 'Listing not found.' })
    }

    const listingData = {}
    listingData.streetAddress = req.body.streetAddress
    listingData.city = req.body.city
    listingData.price = req.body.price
    listingData.size = req.body.size
    listingData.image = req.body.image || '/images/property-placeholder.svg'
    await Listing.findByIdAndUpdate(req.params.listingId, listingData, { runValidators: true })
    res.redirect(`/listings/${req.params.listingId}`)
}</code></pre>

</details>
<br>



**Check:** Edit the price or size and save. Try removing the image URL. Compare the Show page and Compass.

## 3. Delete a Listing

<!-- Screenshot: 20-edit-delete-actions.png — Show page with Edit Listing and Delete Listing actions side by side. -->
<!-- Screenshot: 21-after-delete.png — Index page after deleting one of the sample listings. -->

### Create the form

In Show, add a form inside `.actions`, below the Edit link. Use POST, the listing ID and `?_method=DELETE`. Add a submit button with class `delete-button`. No other inputs are needed.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/show.ejs – inside .actions</strong></p>
<pre><code class="language-html">&lt;form action="/listings/&lt;%= foundListing._id %&gt;?_method=DELETE" method="POST"&gt;
    &lt;button class="delete-button" type="submit"&gt;Delete Listing&lt;/button&gt;
&lt;/form&gt;</code></pre>

</details>
<br>

### Connect it with a Controller

Create `deleteListing`. Find the listing; return the error page if it does not exist. Delete it using its ID, then redirect to Index.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add</strong></p>
<pre><code class="language-javascript">const deleteListing = async (req, res) =&gt; {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    await Listing.findByIdAndDelete(req.params.listingId)
    res.redirect('/listings')
}</code></pre>

</details>
<br>

### Export and add the route

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>Update module.exports</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create, show, edit, update, deleteListing }</code></pre>

<p><strong>server.js – above the splat</strong></p>
<pre><code class="language-javascript">app.delete('/listings/:listingId', listingsCtrl.deleteListing)</code></pre>

</details>
<br>

### Style the actions

Arrange the Edit and Delete controls side by side with flexbox. Use your danger color for Delete.

<details>
<summary><strong>💡 Suggested CSS</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">.actions {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 1rem;
}

.delete-button {
    background: var(--danger);
}</code></pre>

</details>
<br>

**Check:** Delete a practice listing. It should disappear from Index and Compass. Keep at least one listing to test route protection.
