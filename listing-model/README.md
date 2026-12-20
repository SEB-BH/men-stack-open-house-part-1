<h1>
  <span class="headline">Open House I — Styling and CRUD</span>
  <span class="subhead">🎓 You Do: 1 – Listing Model</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create the Listing model and prepare our MVC files.


This is the start of our CRUD practice. Try each task before checking the solution.

## 1. Make the Listing Model

<!-- Screenshot: 08-listing-model.png — VS Code showing the finished Listing schema and model export. -->

Create `models/listing.js`. Use the User model as a guide.

- Require Mongoose.
- Build the schema using the table below.
- Add timestamps.
- Create and export `Listing`.

| Field | Type | Rules |
| --- | --- | --- |
| `price` | Number | required, min 0 |
| `streetAddress` | String | required |
| `city` | String | required |
| `size` | Number | required, min 1 |
| `image` | String | optional, default `'/images/property-placeholder.svg'` |

A **Number** type stores numbers so we can calculate with them later. HTML forms send values as strings, but Mongoose casts valid number strings to Numbers. The `min` rule rejects numbers that are too small.

The image is just a string URL or local path. We are not uploading files yet.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>models/listing.js</strong></p>
<pre><code class="language-javascript">const mongoose = require('mongoose')

const listingSchema = new mongoose.Schema({
    price: {
        type: Number,
        required: true,
        min: 0
    },
    streetAddress: {
        type: String,
        required: true
    },
    city: {
        type: String,
        required: true
    },
    size: {
        type: Number,
        required: true,
        min: 1
    },
    image: {
        type: String,
        default: '/images/property-placeholder.svg'
    }
}, { timestamps: true })

const Listing = mongoose.model('Listing', listingSchema)

module.exports = Listing</code></pre>

</details>
<br>

## 2. Prepare the controller

<!-- Screenshot: 09-mvc-files.png — VS Code Explorer showing models/listing.js, controllers/listings.js, and the new views/listings folder. -->

Create `controllers/listings.js`.

- Import the Listing model (look at the auth controller).
- Export an empty object for now.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js</strong></p>
<pre><code class="language-javascript">const Listing = require('../models/listing')

// controller functions will go here

module.exports = {}</code></pre>

</details>
<br>

Import the controller near `authCtrl` in `server.js`. Call it `listingsCtrl`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>server.js – controller imports</strong></p>
<pre><code class="language-javascript">const listingsCtrl = require('./controllers/listings')</code></pre>

</details>
<br>

## 3. Keep this route chart nearby

**Create the `views/listings/` folder.** We will add the first view in the next section.

| Page / action | Method | URL | Controller function |
| --- | --- | --- | --- |
| View all | GET | `/listings` | `index` |
| New form | GET | `/listings/new` | `showNewForm` |
| Create | POST | `/listings` | `create` |
| Show one | GET | `/listings/:listingId` | `show` |
| Edit form | GET | `/listings/:listingId/edit` | `edit` |
| Update | PUT | `/listings/:listingId` | `update` |
| Delete | DELETE | `/listings/:listingId` | `deleteListing` |

**Check:** Your server should restart without errors. The listings collection may not appear in Compass until a document (new listing) is created.
