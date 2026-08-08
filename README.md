# StyleSearch

StyleSearch turns visual inspiration into shoppable catalogue results.

Users can upload a screenshot, street-style image, or saved social-media post. The application identifies visible fashion attributes—such as product category, colour, and style—and matches them against a product catalogue to surface relevant items.

## Product overview

Fashion discovery often begins outside an e-commerce website: a screenshot, a street look, or an image saved from social media. StyleSearch helps bridge that gap by turning an image into structured search criteria and matching those criteria with products available in a catalogue.

The current matching approach is attribute-based:

```text
Uploaded image
        ↓
Vision analysis extracts structured attributes
        ↓
Category, colour, and style keywords
        ↓
PostgreSQL catalogue query
        ↓
Matching products with an explanation
```

For example, a user uploads an image of a blue tailored blazer. StyleSearch may identify:

```json
{
  "category": "Blazer",
  "colours": ["Blue", "Navy"],
  "styleKeywords": ["tailored", "minimal"],
  "confidence": "medium"
}
```

It then queries the catalogue for relevant products and explains why each item was selected.

## Core capabilities

- Upload a fashion image from a local device
- Analyse the image for category, colour, and style attributes
- Search a PostgreSQL product catalogue using extracted attributes
- Browse products through text search and manual filters
- View product details
- Display match explanations
- Show clear loading, empty, error, and uncertain-result states
- Keep image processing limited to the active request

## User flows

### Text search

```text
User enters “blue blazer”
        ↓
React updates search state
        ↓
GET /api/products?q=blue+blazer
        ↓
Next.js Route Handler validates parameters
        ↓
PostgreSQL returns matching products
        ↓
Product cards appear in the catalogue
```

### Visual search

```text
User uploads an image
        ↓
React previews the image and sends FormData
        ↓
POST /api/visual-search
        ↓
Server validates image type and size
        ↓
Vision model returns structured visual attributes
        ↓
PostgreSQL searches matching catalogue items
        ↓
User sees products and an explanation of the match
```

## Architecture

```text
┌───────────────────────────────────────────────────┐
│                  Next.js / React                   │
│  Upload UI · Search · Filters · Product Details    │
└─────────────────────┬─────────────────────────────┘
                      │
                      ▼
┌───────────────────────────────────────────────────┐
│         Next.js Route Handlers / Node.js           │
│  Input validation · Vision orchestration · API     │
└─────────────┬───────────────────────┬─────────────┘
              │                       │
              ▼                       ▼
┌─────────────────────────┐  ┌────────────────────────┐
│  Vision model API        │  │      PostgreSQL        │
│  Structured attributes   │  │  Products catalogue    │
└─────────────────────────┘  └────────────────────────┘
```

## Tech stack

| Layer | Technology |
|---|---|
| Web application | Next.js App Router, React, TypeScript |
| Backend API | Next.js Route Handlers running on Node.js |
| Database | PostgreSQL |
| Database access | `pg` with parameterised SQL queries |
| Vision analysis | Google Gemini Vision API |
| Styling | Tailwind CSS |
| Seed data | Python |
| Testing | Node test runner or Vitest |
| Deployment | Vercel and hosted PostgreSQL |

## Repository structure

```text
stylesearch/
├── app/
│   ├── api/
│   │   ├── products/
│   │   │   ├── route.ts                 # GET /api/products
│   │   │   └── [id]/
│   │   │       └── route.ts             # GET /api/products/:id
│   │   └── visual-search/
│   │       └── route.ts                 # POST /api/visual-search
│   ├── products/
│   │   ├── page.tsx                     # Catalogue search page
│   │   └── [id]/
│   │       └── page.tsx                 # Product-detail page
│   ├── visual-search/
│   │   └── page.tsx                     # Image upload and results
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── SearchBar.tsx
│   ├── ProductFilters.tsx
│   ├── ProductCard.tsx
│   ├── ProductGrid.tsx
│   ├── ImageUploader.tsx
│   ├── VisualAttributes.tsx
│   ├── MatchExplanation.tsx
│   └── EmptyState.tsx
├── lib/
│   ├── db.ts                            # PostgreSQL connection
│   ├── products.ts                      # Catalogue query functions
│   ├── visual-search.ts                 # Vision analysis orchestration
│   └── validation.ts                    # Input and image validation
├── scripts/
│   ├── products.json                    # Initial catalogue data
│   └── seed_products.py                 # PostgreSQL seed script
├── sql/
│   └── schema.sql                       # Database schema
├── tests/
│   ├── product-query.test.ts
│   └── visual-search-validation.test.ts
├── types/
│   ├── product.ts
│   └── visual-search.ts
├── .env.example
└── README.md
```

## Data model

The catalogue is stored in PostgreSQL.

```sql
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(200) NOT NULL,
  brand VARCHAR(100) NOT NULL,
  category VARCHAR(100) NOT NULL,
  colour VARCHAR(50),
  style_tags TEXT[],
  sizes TEXT[],
  price_cents INTEGER NOT NULL,
  currency VARCHAR(3) NOT NULL DEFAULT 'EUR',
  image_url TEXT,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Example product record:

```json
{
  "name": "Navy Tailored Blazer",
  "brand": "Atelier Nord",
  "category": "Blazer",
  "colour": "Navy",
  "styleTags": ["tailored", "minimal", "formal"],
  "sizes": ["XS", "S", "M", "L"],
  "priceCents": 18900,
  "currency": "EUR",
  "imageUrl": "https://example.com/navy-blazer.jpg",
  "description": "A structured navy blazer with a tailored silhouette."
}
```

## API

### `GET /api/products`

Returns products matching optional search and filter parameters.

| Parameter | Type | Description |
|---|---|---|
| `q` | string | Keyword search across product name, brand, category, and tags |
| `category` | string | Product category |
| `colour` | string | Product colour |
| `size` | string | Available size |
| `style` | string | Style tag |

Example request:

```text
GET /api/products?q=blue&category=Blazer&style=tailored
```

Example response:

```json
{
  "products": [
    {
      "id": 1,
      "name": "Navy Tailored Blazer",
      "brand": "Atelier Nord",
      "category": "Blazer",
      "colour": "Navy",
      "styleTags": ["tailored", "minimal", "formal"],
      "sizes": ["XS", "S", "M", "L"],
      "priceCents": 18900,
      "currency": "EUR",
      "imageUrl": "https://example.com/navy-blazer.jpg",
      "description": "A structured navy blazer with a tailored silhouette."
    }
  ],
  "count": 1
}
```

### `GET /api/products/:id`

Returns one product by its identifier.

Expected responses:

- `200 OK` — product found
- `404 Not Found` — no product exists for the requested ID
- `400 Bad Request` — invalid product ID
- `500 Internal Server Error` — database or server failure

### `POST /api/visual-search`

Receives an image and returns extracted visual attributes and catalogue matches.

Request:

```text
Content-Type: multipart/form-data
Field: image
```

Response:

```json
{
  "attributes": {
    "category": "Blazer",
    "colours": ["Blue", "Navy"],
    "styleKeywords": ["tailored", "minimal"],
    "confidence": "medium"
  },
  "products": [
    {
      "id": 1,
      "name": "Navy Tailored Blazer",
      "brand": "Atelier Nord"
    }
  ],
  "matchExplanation": "Matched because the uploaded image appears to show a blue tailored blazer."
}
```

If the image cannot be analysed reliably:

```json
{
  "attributes": null,
  "products": [],
  "message": "We could not confidently identify a fashion item from this image. Try a clearer image with the outfit or product more visible."
}
```

## Visual-search design

StyleSearch does not describe its current approach as a full visual-embedding or similarity-ranking system.

Instead, it uses a transparent sequence:

1. Validate the uploaded image.
2. Extract structured visual attributes.
3. Query the catalogue using those attributes.
4. Return matching items with a human-readable explanation.
5. Return an explicit uncertain state when the image cannot be interpreted reliably.

This approach makes the matching logic easier to inspect and improves the user experience when an image is ambiguous.

## Image handling and privacy

- Supported formats: JPEG, PNG, and WebP
- Maximum upload size: 5 MB
- Images are used only for the active visual-search request
- Images are not stored in PostgreSQL
- The vision API key remains server-side and is never exposed to the browser
- The interface communicates when visual analysis is uncertain or unavailable

## Build roadmap

### 1. Catalogue foundation

- Initialise the Next.js TypeScript application
- Create the PostgreSQL schema
- Add 20–30 catalogue products
- Write and run the Python seed script
- Build static product cards

### 2. Products API

- Configure the PostgreSQL connection
- Implement `GET /api/products`
- Add keyword, category, colour, size, and style filters
- Use parameterised SQL queries
- Add input validation and clear error responses

### 3. Catalogue interface

- Build search and filter controls
- Connect the React interface to the products API
- Add loading, empty, and error states
- Add product-detail pages

### 4. Visual search

- Build an image uploader with preview
- Validate format and file size in the browser and on the server
- Implement `POST /api/visual-search`
- Request structured visual attributes from the vision model
- Convert attributes into a catalogue query
- Display detected attributes, products, and match explanations

### 5. Quality and deployment

- Add tests for invalid filters and invalid image uploads
- Test empty and uncertain-result states
- Configure environment variables
- Deploy the web application
- Verify the main search flows in the deployed environment

## Testing

Key cases to cover:

```text
A valid keyword returns matching products.
A search with no matches returns an empty product list.
An invalid filter is rejected clearly.
A valid image returns structured visual attributes.
An unsupported image format is rejected.
An image above the size limit is rejected.
An unclear image returns an explicit uncertain state.
A missing product ID returns 404.
```

## Environment variables

Create a local `.env` file based on `.env.example`.

```text
DATABASE_URL=
GEMINI_API_KEY=
```

Never commit real credentials.

`GEMINI_API_KEY` is used only by server-side Route Handlers. It must not use a `NEXT_PUBLIC_` prefix.

## Development principles

- Prefer a small, complete, reliable user flow over many unfinished features.
- Validate input at the API boundary.
- Use parameterised SQL queries.
- Keep frontend types aligned with API response types.
- Do not present uncertain visual-analysis results as certain.
- Use AI coding tools to accelerate research and implementation, while reviewing and testing all generated code.
- Create focused Git branches and pull requests for meaningful features.

## Future directions

- Image embeddings and vector-based visual similarity ranking
- Catalogue-image indexing pipeline
- Style-aware ranking and user preferences
- Saved searches and wishlists
- Analytics for zero-result searches
- Admin catalogue management
- Evaluation dataset for visual-match quality
- A/B testing for ranking and product-card presentation

## Project summary

> StyleSearch is a full-stack fashion discovery application built with Next.js, React, TypeScript, Node.js, PostgreSQL, and Python. Users can search a catalogue through text and filters or upload an image to discover visually relevant products. The backend validates requests, extracts structured visual attributes through a server-side vision workflow, queries PostgreSQL, and returns matching products with transparent explanations.