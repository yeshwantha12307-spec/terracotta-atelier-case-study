# Core Algorithms & Pseudocode

## 1. Seamless 3D Brass Showroom Rack Marquee

```text
INPUT: rackProducts (isCutout === true), rackFilter, viewportWidth

visibleItems <- deduplicateById(filterByRackTab(rackProducts, rackFilter))
repeatCopies <- (visibleItems.length <= 1) ? 1 : (visibleItems.length >= 4 ? 2 : 4)
loopEntries  <- flatten(repeatCopies copies of visibleItems)

ON RESIZE OR ITEM CHANGE:
  if visibleItems.length <= 1:
    cycleWidth <- 0
    offsetX <- max(0, (viewportWidth - trackScrollWidth) / 2)
  else:
    cycleWidth <- slot[visibleItems.length].offsetLeft - slot[0].offsetLeft
    offsetX <- wrapTrackOffset(offsetX, cycleWidth)

FUNCTION wrapTrackOffset(offset, period):
  if period <= 0: return 0
  w <- offset mod period
  if w > 0: w <- w - period
  return w

ON ANIMATION FRAME (when not paused & !prefersReducedMotion):
  dt <- min(now - lastTime, 120ms) / 1000
  offsetX <- wrapTrackOffset(offsetX - 92px * dt, cycleWidth)
  track.style.transform <- translate3d(offsetX, 0, 0)
  every 180ms: update active focused garment nearest viewportCenter
```

---

## 2. Rental Date Conflict Detection & Inclusive Duration

```text
FUNCTION diffDaysInclusive(startIso, endIso):
  days <- round((UTC(endIso) - UTC(startIso)) / 86_400_000) + 1
  return max(1, days)

FUNCTION isDateRangeAvailable(startIso, durationOrDays, bookedDatesSet):
  days <- isNumber(durationOrDays) ? max(1, durationOrDays) : mapDurationToDays(durationOrDays)
  requestedDates <- [addDays(startIso, 0), ..., addDays(startIso, days - 1)]
  conflict <- first date in requestedDates where date in bookedDatesSet
  return {
    available: conflict == null,
    endIso: last(requestedDates),
    conflictDate: conflict
  }
```

---

## 3. Authoritative Server-Side Order Pricing (7% GST) & Atomic Lock

```text
ENDPOINT POST /api/orders (rate-limited, CORS-checked, Zod-validated):
  merchSubtotal <- 0; rentalSubtotal <- 0; depositTotal <- 0
  resolvedItems <- []

  FOR each incoming item in body.items:
    product <- DB.Product.findFirst(where: id == item.productId OR slug == item.productId OR sku == item.sku)
    IF not product: return 400 "Product not found"

    IF item.mode == "RENTAL":
      ASSERT product.isBookable AND validDates(item.rentalStart <= item.rentalEnd)
      days <- diffDaysInclusive(item.rentalStart, item.rentalEnd)
      unitPrice <- (days <= 3) ? product.rentalPrice3d
                 : (days <= 7) ? product.rentalPrice7d
                 : product.rentalPrice7d + (days - 7) * round(product.rentalPrice3d * 0.25)
      rentalSubtotal += unitPrice * item.quantity
      depositTotal   += (product.depositAmount ?? 0) * item.quantity
    ELSE:
      unitPrice <- product.price
      merchSubtotal += unitPrice * item.quantity

    resolvedItems.push(normalized item with product.id and server unitPrice)

  FOR each rental item:
    CHECK no overlap with other rental items in same order (same productId + size)
    CHECK DB.Booking.findFirst(CONFIRMED, startDate <= end AND endDate >= start) == null
    IF overlap found: return 409 Conflict

  taxableBase   <- merchSubtotal + rentalSubtotal
  discountRate  <- SERVER_PROMO_CODES[uppercase(body.promoCode)] ?? 0
  discount      <- round(taxableBase * discountRate)
  discounted    <- max(0, taxableBase - discount)
  gstAmount     <- round(discounted * 0.07)
  shippingFee   <- (taxableBase == 0 OR taxableBase >= 15000) ? 0 : 350
  totalAmount   <- discounted + gstAmount + depositTotal + shippingFee

  IF body.paymentMethod != "COD" AND hasLiveRazorpayKeys():
    razorpayOrderId <- Razorpay.orders.create({ amount: round(totalAmount * 100), currency: "INR" }).id

  initialPaymentStatus <- (body.paymentMethod == "COD" OR razorpayOrderId != null) ? "PENDING" : "PAID"

  order <- DB.$transaction:
    create Order + OrderItems with initialPaymentStatus
    FOR each resolved item:
      if RENTAL: create CONFIRMED Booking
      else:      decrement ProductVariant.stockCount where stockCount > 0

  IF razorpayOrderId == null:
    async sendOrderReceiptEmail(order)  // non-blocking, catches errors

  return 201 { order, razorpayOrderId }
```

---

## 4. Razorpay Signature Verification & Email Receipt

```text
ENDPOINT POST /api/payments/verify (rate-limited, Zod-validated):
  order <- DB.Order.findUnique(id: body.orderId)
  IF not order: return 404
  IF order.razorpayOrderId AND order.razorpayOrderId != body.razorpay_order_id: return 400

  expectedHmac <- HMAC_SHA256(RAZORPAY_KEY_SECRET, "{razorpay_order_id}|{razorpay_payment_id}")
  IF len(expectedHmac) != len(body.razorpay_signature)
     OR NOT timingSafeEqual(expectedHmac, body.razorpay_signature):
    return 400 "Invalid payment signature"

  updatedOrder <- DB.Order.update(id: order.id, data: { paymentStatus: "PAID" }, include: items + product)
  async sendOrderReceiptEmail(updatedOrder)
  return 200 { verified: true }
```
