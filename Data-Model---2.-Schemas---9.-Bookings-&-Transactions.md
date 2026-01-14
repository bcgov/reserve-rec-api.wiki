# Bookings

A booking represents a user's claim on inventory. It describes the nature of the claim, links inventory with the user who claimed it, and additionally links the transaction that completed the booking with (if it exists).

## Bookings and Inventory states

Bookings ensure that both visitors and administrators have a clear, authoritative record of who holds a piece of inventory, when they hold it, and under which rules the transaction was completed. Because inventory represents finite, claimable capacity, each unit can be allocated to at most one user at any moment in time. Throughout its lifecycle—whether available, held in a cart, purchased, cancelled, returned, expired, or in any other state—an individual inventory unit can occupy only a single state at once, ensuring unambiguous ownership and preventing double‑allocation.

Inventory only cares about whether it is available or not, and behaves accordingly. Bookings add a descriptive layer for when inventory becomes unavailable through a claim made by a user. This layer controls the flow of inventory during these states of unavailability.

|Booking State of Inventory|Inventory Availability|Inventory Claimed|Description|
|---|---|---|---|
|*no state*|✅|❌|Inventory is available (no claim)|
|held|❌|✅|Inventory is temporarily claimed by user (in user's cart) but booking has not been completed|
|reserved|❌|✅|Inventory has been purchased by the user through a transaction|
|cancelled|✅|❌|Inventory was part of a completed booking, but the user made a change that released the inventory back into the availability pool|
|expired|❌|✅|The inventory is part of a completed booking for which the date has now passed|


# QR Codes
### QR Code Verification
QR codes are automatically generated for confirmed bookings to enable park staff verification at entry points.
#### Booking Response with QR Code
When retrieving a confirmed booking via `GET /bookings/{bookingId}`, the response includes:
```json
{
  "bookingId": "abc123-...",
  "bookingStatus": "confirmed",
  ...
  "qrCode": {
    "dataUrl": "data:image/png;base64,iVBORw0KG...",
    "verificationUrl": "https://reserve-rec.bcparks.ca/verify/{bookingId}/{hash}"
  }
}
```
**Fields:**
- `dataUrl`: Base64-encoded PNG image (300x300px) for display/printing
- `verificationUrl`: Admin-facing URL containing booking ID and HMAC signature
**Note:** QR codes are only generated for bookings with `bookingStatus: "confirmed"`. Cancelled, pending, or expired bookings return `qrCode: null`.
#### Verification URL Format
```
https://{domain}/verify/{bookingId}/{hash}
```
- **bookingId**: UUID of the booking
- **hash**: 16-character hexadecimal HMAC-SHA256 signature (prevents tampering)
#### Verification Response (Admin Only)
When an admin scans the QR code, the verification endpoint returns:
```json
{
  "valid": true,
  "bookingId": "abc123-...",
  "status": "confirmed",
  "statusDetails": {
    "isConfirmed": true,
    "isCancelled": false,
    "isExpired": false,
    "isPending": false
  },
  "booking": {
    "bookingId": "abc123-...",
    "displayName": "Golden Ears Park - Backcountry Trail",
    "startDate": "2025-06-15",
    "endDate": "2025-06-17",
    "guestName": "John Doe",
    "partySize": 4,
    "collectionId": "...",
    "activityType": "backcountry",
    "entryPoint": "...",
    "exitPoint": "...",
    "vehicleInformation": {...}
  },
  "verificationMetadata": {
    "verifiedAt": "2025-06-15T10:30:00Z",
    "verifiedBy": "admin-user-id"
  }
}
```
**Security:** Only minimal guest information (name, party size) is returned. Email, phone, address, and payment details are excluded to protect privacy.