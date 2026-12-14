# Guest Journey Map

How a guest moves from first message to confirmed booking. Version 1.

## Main path

1. Guest sends an enquiry
2. Validate and clean phone, dates and guest count
3. Instant reply and owner alert
4. AI extracts dates, guests, budget and area
5. Check availability against existing bookings
6. Calculate the quote in code (nightly rate, cleaning fee, caution deposit)
7. Owner approves and dates are held temporarily
8. Send a Paystack test payment link and verify the payment
9. Send confirmation and check-in details

## Side paths

- **Duplicate enquiry:** block it and reply once
- **Missing details:** ask a follow-up question, then loop back
- **Dates unavailable:** suggest alternative dates or properties
- **Owner declines, hold expires or payment never arrives:** release the dates and follow up politely

## Flowchart

```mermaid
flowchart TD
A[Guest enquiry] --> B[Validate and clean details]
B --> C[Instant reply and owner alert]
C --> D[AI extracts details]
D --> E[Check availability]
E --> F[Calculate quote in code]
F --> G[Owner approves and dates held]
G --> H[Payment link and verification]
H --> I[Confirmation and check-in details]
B -.-> X1[Duplicate: block it]
D -.-> X2[Missing details: ask follow-up]
E -.-> X3[Unavailable: suggest alternatives]
G -.-> X4[Declined or expired: release dates]
```

## Design rules
- Code sets the price, never AI
- Dates are held before a payment link is sent
- A booking is confirmed only after the payment is verified
- The owner approves before anything is confirmed
