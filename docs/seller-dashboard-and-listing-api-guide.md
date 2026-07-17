# Seller Dashboard and Add Listing API Guide

## 1. Purpose

This document explains how the HomeFinder seller dashboard and Add Listing page work from the React frontend through the Express API and into MongoDB Atlas. It also explains authentication, image uploading, dashboard fetching, property publishing, and the files involved in each step.

## 2. Main Files

### Frontend

| File | Responsibility |
| --- | --- |
| `Frontend/src/App.tsx` | Connects URL paths to React pages. |
| `Frontend/src/seller-dashboard/SellerDashboard.tsx` | Contains the seller dashboard, buyer dashboard, shared dashboard layout, and Add Listing page. |
| `Frontend/src/seller-dashboard/SellerDashboard.module.scss` | Styles the dashboards and Add Listing form. |
| `Frontend/src/actions/apiClient.ts` | Sends authenticated HTTP requests and handles API responses. |
| `Frontend/src/actions/dashboardActions.ts` | Fetches seller and buyer dashboard data. |
| `Frontend/src/actions/propertyActions.ts` | Uploads images and creates, updates, deletes, and fetches properties. |
| `Frontend/src/actions/appointmentActions.ts` | Updates appointment statuses. |
| `Frontend/src/config/api.ts` | Defines the backend API base URL. |

### Backend

| File | Responsibility |
| --- | --- |
| `Backend/src/app.ts` | Configures Express, CORS, JSON parsing, static uploads, and API routes. |
| `Backend/src/routes/dashboard.routes.ts` | Defines protected seller and buyer dashboard endpoints. |
| `Backend/src/controllers/dashboard.controller.ts` | Receives dashboard requests and returns formatted responses. |
| `Backend/src/services/dashboard.service.ts` | Queries properties and appointments for dashboard data. |
| `Backend/src/routes/property.routes.ts` | Defines property CRUD and image upload endpoints. |
| `Backend/src/controllers/property.controller.ts` | Handles property HTTP requests. |
| `Backend/src/services/property.service.ts` | Contains property database operations and ownership checks. |
| `Backend/src/models/property.model.ts` | Defines the MongoDB property document structure. |
| `Backend/src/controllers/propertyImage.controller.ts` | Converts uploaded files into image URL records. |
| `Backend/src/middleware/propertyImageUpload.middleware.ts` | Uses Multer to validate and save image files. |
| `Backend/src/config/uploads.ts` | Defines local upload directories. |
| `Backend/src/middleware/auth.middleware.ts` | Verifies JWTs and loads the authenticated user. |
| `Backend/src/middleware/authorize.middleware.ts` | Restricts endpoints by user role. |

## 3. Application Routes

`Frontend/src/App.tsx` maps the following paths:

- `/seller-dashboard` renders the seller dashboard.
- `/add-listing` renders the Add Listing page.
- `/browse-properties` renders publicly available properties.
- `/property/:id` renders one property's details.

The seller sidebar is created by the `Sidebar` component in `SellerDashboard.tsx`. The Add New Listing link opens `/add-listing`. The My Listings link currently points to `/seller-dashboard`; the dedicated `/my-listings` page is designed but has not yet been implemented.

## 4. Shared Dashboard Layout

`DashboardShell` receives:

- `role`: decides whether seller or buyer navigation is displayed.
- `active`: highlights the selected sidebar item.
- `title`: displays the page heading.
- `subtitle`: displays supporting text.
- `action`: displays actions such as Add New Listing.
- `children`: displays the page-specific content.

The seller dashboard and Add Listing page use the same shell, which keeps their sidebar, header, spacing, and visual style consistent.

## 5. Loading the Seller Dashboard

When `SellerDashboard` mounts, its `useEffect` calls:

```ts
getSellerDashboardAction()
```

That action calls:

```http
GET /api/dashboard/seller
Authorization: Bearer <JWT>
```

### Request sequence

1. `dashboardActions.ts` calls `apiRequest("/dashboard/seller")`.
2. `apiClient.ts` reads `token` from `localStorage`.
3. It adds `Authorization: Bearer <token>` to the request.
4. Express receives the request through `dashboard.routes.ts`.
5. The `protect` middleware verifies the JWT.
6. The authenticated MongoDB user is assigned to `req.user`.
7. `authorize(UserRole.SELLER)` confirms that the user is a seller.
8. The dashboard controller passes `req.user._id` to the dashboard service.
9. The service queries MongoDB using that seller ID.
10. The controller returns the data in a JSON response.
11. `apiClient.ts` extracts the response's `data` property.
12. React stores it in dashboard state and renders it.

## 6. Seller Dashboard Database Queries

`getSellerDashboard(sellerId)` uses `Promise.all` so independent MongoDB queries run together:

- Counts properties where `sellerId` matches and `status` is `active`.
- Adds the `views` values of all properties belonging to the seller.
- Counts pending appointment requests.
- Counts accepted future appointments.
- Fetches the ten newest appointment requests.
- Fetches all properties belonging to the seller, newest first.

Appointment queries populate selected property and buyer fields. This replaces stored IDs with the information needed by the dashboard, such as the property title and buyer name.

The response has this general structure:

```json
{
  "success": true,
  "message": "Seller dashboard retrieved",
  "data": {
    "stats": {
      "activeListings": 2,
      "totalViews": 150,
      "pendingRequests": 1,
      "confirmedViewings": 3
    },
    "recentRequests": [],
    "properties": []
  }
}
```

## 7. Rendering Dashboard Data

The seller dashboard converts the API response into display-friendly values:

- Numbers become statistic card strings.
- Appointment dates become local date and time strings.
- Buyer initials are generated from the buyer's first and last names.
- Property addresses combine street and city.
- Prices use thousands separators.
- Database statuses such as `active` become labels such as `Active`.

The `StatusPill` component selects a CSS class for pending, rejected, draft, sold, or active states.

The file contains fallback demonstration arrays such as `SELLER_STATS`, `sellerRequests`, and `sellerProperties`. They are displayed while the dashboard object is unavailable. These are not MongoDB records.

## 8. Appointment Actions

When the seller selects Accept or Decline:

1. The button calls `respond(appointmentId, status)`.
2. `updateAppointmentStatusAction` sends a PATCH request.
3. The JWT identifies and authorizes the seller.
4. The backend updates the appointment.
5. A success message is displayed.
6. `loadDashboard()` runs again to fetch fresh data.

## 9. Deleting a Property

When the seller selects Delete:

```http
DELETE /api/properties/:id
Authorization: Bearer <JWT>
```

The backend:

1. Authenticates the user.
2. Confirms the user has the seller role.
3. Validates the property ID.
4. Loads the property.
5. Compares its `sellerId` with the authenticated user's ID.
6. Returns HTTP 403 if the seller does not own it.
7. Deletes the property when ownership matches.

After success, the frontend reloads the dashboard.

## 10. Add Listing State

`initialListing` defines the empty property form. `AddListingPage` keeps the following React state:

- `form`: title, description, listing type, property type, price, address, rooms, area, amenities, and status.
- `slotDate`: seller-selected viewing date.
- `slotTimes`: comma-separated viewing times.
- `submitting`: prevents duplicate submissions while requests are running.
- `selectedImages`: browser `File` objects and temporary preview URLs.

Inputs are controlled. Every input displays a state value and updates that state through `setValue`, `setAddress`, or `toggleAmenity`.

## 11. Add Listing Validation

Before saving or publishing, the frontend checks:

- Title is not empty.
- Description contains at least 20 characters.
- Street, city, state, and ZIP code are present.
- An active listing contains at least one image.

Drafts may be saved without images. The backend property validators perform an additional validation layer before MongoDB receives the data.

## 12. Selecting Images

The photo input accepts multiple JPEG, PNG, and WebP files.

For every selection, the frontend:

1. Converts the browser file list into an array.
2. Checks each MIME type.
3. Rejects files larger than 5 MB.
4. Limits the total selection to 20 files.
5. Creates temporary object URLs for previews.
6. Displays the first image as the cover image.

Temporary object URLs exist only inside the browser. `URL.revokeObjectURL` releases them when an image is removed or submission succeeds.

## 13. Image Upload Request

Before creating a property, `uploadPropertyImagesAction` creates `FormData`:

```ts
const formData = new FormData();
files.forEach((file) => formData.append("images", file));
```

It sends:

```http
POST /api/properties/images
Authorization: Bearer <JWT>
Content-Type: multipart/form-data; boundary=<browser-generated>
```

`apiClient.ts` deliberately does not set `Content-Type: application/json` when the body is `FormData`. The browser must generate the multipart boundary itself.

## 14. Multer Image Handling

The backend uses Multer because JSON cannot directly carry normal uploaded files.

`propertyImageUpload.middleware.ts`:

- Creates `Backend/uploads/properties` when it does not exist.
- Accepts the multipart field named `images`.
- Accepts JPEG, PNG, and WebP MIME types.
- Limits each file to 5 MB.
- Limits each request to 20 files.
- Generates collision-resistant filenames using the time and `randomUUID()`.
- Returns HTTP 400 for invalid files.

The files are stored locally. They are not stored inside MongoDB.

## 15. Generating Image URLs

After Multer saves the files, `propertyImage.controller.ts` creates records like:

```json
{
  "url": "http://localhost:5000/uploads/properties/filename.jpg",
  "order": 0,
  "isCover": true
}
```

The first image has `isCover: true`. Later images have `isCover: false`.

`app.ts` exposes the upload folder with:

```ts
app.use("/uploads", express.static(uploadRoot));
```

This lets a browser request the generated image URL.

## 16. Creating the Property

After image upload succeeds, the frontend creates the complete property payload:

```ts
{
  ...form,
  status,
  image: uploaded.images[0]?.url,
  images: uploaded.images,
  availability: slotDate && times.length
    ? [{ date: slotDate, times }]
    : []
}
```

It then sends:

```http
POST /api/properties
Authorization: Bearer <JWT>
Content-Type: application/json
```

The frontend does not send `sellerId`. The backend uses `req.user._id`, preventing a seller from creating a listing under another seller's account.

## 17. Backend Property Creation

The property route applies these handlers in order:

1. `protect` verifies authentication.
2. `authorize(UserRole.SELLER)` verifies the seller role.
3. `createPropertyValidator` validates request fields.
4. `validate` returns validation errors when necessary.
5. `createListing` passes the authenticated seller ID and request body to the service.
6. `createProperty` normalizes the property type and supplies a default status.
7. Mongoose validates the schema and inserts the property into MongoDB Atlas.

The API returns HTTP 201 with the created property.

## 18. Property MongoDB Document

The property schema stores:

- `sellerId`: reference to the seller user.
- `title` and `description`.
- `listingType`: `sale` or `rent`.
- `propertyType`: house, apartment, villa, land, or townhouse.
- `price`.
- Structured `address`.
- `bedrooms`, `bathrooms`, `area`, `yearBuilt`, and `garage`.
- `amenities`.
- `image`: primary image URL.
- `images`: URL, order, and cover metadata.
- `availability`: seller-defined date and time slots.
- `status`: draft, active, sold, rented, or archived.
- `views`.
- Automatic `createdAt` and `updatedAt` timestamps.

MongoDB stores image URL strings and metadata only. The actual image bytes remain in the backend upload directory.

## 19. What Happens After Publishing

When both API requests succeed:

1. The frontend displays `Listing published`.
2. Form state is reset.
3. Temporary preview URLs are released.
4. The selected image list is cleared.
5. React navigates to `/seller-dashboard`.
6. The dashboard fetches the seller's data.
7. The new active property appears in the seller's property table.
8. Public property fetching can show it on Browse Properties because its status is `active`.

Saving a draft uses the same process but stores `status: "draft"`. Public property queries exclude drafts.

## 20. Error Handling

Frontend API errors are converted into JavaScript `Error` objects by `apiClient.ts`. Add Listing catches them and displays an Ant Design error message. The `finally` block always resets `submitting`, allowing the seller to try again.

Typical failures include:

- Backend server is not running: browser reports a fetch/network error.
- MongoDB Atlas is unavailable: backend returns a server error.
- JWT is missing or expired: backend returns HTTP 401.
- Logged-in user is not a seller: backend returns HTTP 403.
- Form data is invalid: backend returns HTTP 400.
- Image type, size, or count is invalid: upload middleware returns HTTP 400.
- CORS origin differs from `http://localhost:5173`: the browser blocks the request.

## 21. Local Development Requirements

The normal local setup requires:

- Frontend running at `http://localhost:5173`.
- Backend running at `http://localhost:5000`.
- A valid MongoDB Atlas connection string in `Backend/.env`.
- A valid `JWT_SECRET` in `Backend/.env`.
- A logged-in seller with a JWT saved as `localStorage.token`.

Because image URLs use the backend request host, they normally look like `http://localhost:5000/uploads/...`. They work locally while that backend and its upload directory are available. They are not automatically shared between teammates' computers.

## 22. Current Limitations and Follow-Up Work

- The dedicated My Listings page has been designed but not implemented.
- The `/properties/mine` route must be moved above `/properties/:id`; otherwise Express can interpret `mine` as a property ID.
- Contact fields currently contain hardcoded demonstration values and are not included in the property payload.
- Cancel buttons currently have no click handlers.
- Amenity visual styles use static values instead of checking the current form amenities array.
- Local uploads are appropriate for local development, but persistent shared hosting would require Cloudinary, S3, or another storage service later.
- Deleting a property does not currently delete its image files from the upload directory.

## 23. Complete Request Diagram

```text
SELLER DASHBOARD
React component mounts
  -> getSellerDashboardAction()
  -> apiRequest(GET /api/dashboard/seller)
  -> Authorization: Bearer JWT
  -> protect middleware
  -> seller role authorization
  -> dashboard controller
  -> dashboard service
  -> MongoDB queries filtered by sellerId
  -> JSON response
  -> React state
  -> dashboard tables and statistics

PUBLISH LISTING
Seller completes form and selects files
  -> frontend validation
  -> FormData creation
  -> POST /api/properties/images
  -> authentication and seller authorization
  -> Multer validation
  -> files saved under Backend/uploads/properties
  -> image URLs returned
  -> property JSON assembled with image URLs
  -> POST /api/properties
  -> authentication and seller authorization
  -> property validation
  -> sellerId taken from req.user
  -> Mongoose creates MongoDB document
  -> HTTP 201 response
  -> success notification
  -> navigation to seller dashboard
```
