# NOVA Firebase v14

New Collection is configured as requested:
- exactly 5 newest products from Firestore
- one product shown at a time
- automatically changes every 5 seconds
- loops from product 5 back to product 1
- category and other homepage data still use the full product collection
- sorting is client-side and safely handles Firestore Timestamp / missing createdAt fields

Firebase config remains in `js/firebase-config.js`.
