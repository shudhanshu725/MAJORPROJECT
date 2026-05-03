# Wanderlust

Wanderlust is a full-stack listing app for exploring and managing travel stays. It lets users create, view, edit, and delete property listings through a simple Express + EJS interface backed by MongoDB.

## Features

- Create new travel listings with title, description, image URL, price, location, and country
- Browse all listings in a card-based layout
- View full details for a single listing
- Edit existing listings
- Delete listings
- Seed the database with sample travel properties

## Tech Stack

- Node.js
- Express.js
- EJS
- EJS-Mate
- MongoDB
- Mongoose
- Method-Override
- Bootstrap 5
- Custom CSS

## Project Structure

```text
MAJORPROJECT/
|-- app.js
|-- package.json
|-- models/
|   `-- listing.js
|-- init/
|   |-- data.js
|   `-- index.js
|-- public/
|   `-- css/
|       `-- style.css
`-- view/
    |-- includes/
    |-- layouts/
    `-- listings/
```

## Getting Started

### Prerequisites

Make sure these are installed on your machine:

- Node.js
- npm
- MongoDB

### Installation

1. Clone the repository:

```bash
git clone <your-repository-url>
cd MAJORPROJECT
```

2. Install dependencies:

```bash
npm install
```

3. Start MongoDB locally.

The app connects to:

```text
mongodb://127.0.0.1:27017/wanderlust
```

4. Optional: seed the database with sample listings:

```bash
node init/index.js
```

5. Start the application:

```bash
node app.js
```

6. Open your browser:

```text
http://localhost:8080
```

## Available Routes

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/` | Basic root response |
| GET | `/listings` | Show all listings |
| GET | `/listings/new` | Render form to create a listing |
| POST | `/listings` | Create a new listing |
| GET | `/listings/:id` | Show one listing |
| GET | `/listings/:id/edit` | Render edit form |
| PUT | `/listings/:id` | Update a listing |
| DELETE | `/listings/:id` | Delete a listing |

## Data Model

Each listing stores:

- `title`
- `description`
- `image.filename`
- `image.url`
- `price`
- `location`
- `country`

## UI Highlights

- Reusable layout with `ejs-mate`
- Bootstrap-based responsive structure
- Custom navbar and footer
- Listing cards with image hover effect
- Dedicated detail and edit pages

## Seed Data

Sample listing data is available in [`init/data.js`](./init/data.js), and the seeding script lives in [`init/index.js`](./init/index.js).

Running the seed script will:

- clear the existing `listings` collection
- insert sample travel listings into the database

## Current Notes

- The application currently uses a hardcoded local MongoDB connection string in [`app.js`](./app.js).
- There is no authentication or authorization yet.
- The app is rendered server-side with EJS templates.
- The project currently starts with `node app.js` because no custom `start` script is defined in `package.json`.

## Future Improvements

- Add form validation and error handling
- Move configuration to environment variables
- Add user authentication and authorization
- Upload images instead of relying only on image URLs
- Add flash messages and success/error states
- Add search, filters, and pagination
- Add automated tests

## Author

Built as a Node.js, Express, and MongoDB practice project for learning full-stack CRUD development.
