# Test Cases: Kiln & Loom Store

Fill in **Actual result** and **Status** (Pass / Fail / Blocked) after running each test.

## TC01: All products load

- **Module:** Page load
- **Priority:** High
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** None
- **Steps:**
  1. Look at the header
  2. Count the product cards
- **Expected result:** "Kiln & Loom" shows; 6 cards show; button reads "Cart (0)"
- **Actual result:**
- **Status:** Not run

## TC02: Search by full word

- **Module:** Search
- **Priority:** High
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** mug
- **Steps:**
  1. Click the search box
  2. Type the data
- **Expected result:** Only Clay mug ($18) shows
- **Actual result:**
- **Status:** Not run

## TC03: Search ignores letter case

- **Module:** Search
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** MUG
- **Steps:**
  1. Type the data in search
- **Expected result:** Only Clay mug shows
- **Actual result:**
- **Status:** Not run

## TC04: Search with no match

- **Module:** Search
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** laptop
- **Steps:**
  1. Type the data in search
- **Expected result:** "No products found. Try another search." shows
- **Actual result:**
- **Status:** Not run

## TC05: Clearing search restores list

- **Module:** Search
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** mug
- **Steps:**
  1. Type the data
  2. Delete all text
- **Expected result:** All 6 products show again
- **Actual result:**
- **Status:** Not run

## TC06: Pottery filter

- **Module:** Filter
- **Priority:** High
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Pottery
- **Steps:**
  1. Open category list
  2. Select the data
- **Expected result:** Clay mug, Ramen bowl, Flower vase only
- **Actual result:**
- **Status:** Not run

## TC07: Textiles filter

- **Module:** Filter
- **Priority:** High
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Textiles
- **Steps:**
  1. Open category list
  2. Select the data
- **Expected result:** Wool throw and Tote bag only
- **Actual result:**
- **Status:** Not run

## TC08: Candles filter

- **Module:** Filter
- **Priority:** High
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Candles
- **Steps:**
  1. Open category list
  2. Select the data
- **Expected result:** Soy candle only
- **Actual result:**
- **Status:** Not run

## TC09: Reset filter to All

- **Module:** Filter
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Candles, All
- **Steps:**
  1. Select Candles
  2. Then select All
- **Expected result:** All 6 products show
- **Actual result:**
- **Status:** Not run

## TC10: Search and filter together

- **Module:** Filter
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Candles, mug
- **Steps:**
  1. Select Candles
  2. Type "mug"
- **Expected result:** "No products found" message shows
- **Actual result:**
- **Status:** Not run

## TC11: Open empty cart

- **Module:** Cart
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** None
- **Steps:**
  1. Click "Cart (0)"
- **Expected result:** Empty cart message; "Total: $0"
- **Actual result:**
- **Status:** Not run

## TC12: Add one product

- **Module:** Cart
- **Priority:** High
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Clay mug
- **Steps:**
  1. Click "Add to cart" on Clay mug
  2. Open cart
- **Expected result:** Button reads "Cart (1)"; "Clay mug x 1"; total $18
- **Actual result:**
- **Status:** Not run

## TC13: Add same product twice

- **Module:** Cart
- **Priority:** High
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Clay mug
- **Steps:**
  1. Click "Add to cart" twice
  2. Open cart
- **Expected result:** "Clay mug x 2"; total $36
- **Actual result:**
- **Status:** Not run

## TC14: Add two different products

- **Module:** Cart
- **Priority:** High
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Clay mug, Wool throw
- **Steps:**
  1. Add each once
  2. Open cart
- **Expected result:** 2 lines; count 2; total $83
- **Actual result:**
- **Status:** Not run

## TC15: Increase quantity

- **Module:** Cart
- **Priority:** High
- **Preconditions:** Fresh page; Clay mug added once
- **Test data:** Clay mug
- **Steps:**
  1. Open cart
  2. Click +
- **Expected result:** "Clay mug x 2"; total $36
- **Actual result:**
- **Status:** Not run

## TC16: Decrease quantity

- **Module:** Cart
- **Priority:** High
- **Preconditions:** Fresh page; Clay mug added once
- **Test data:** Clay mug
- **Steps:**
  1. Add it once more
  2. Open cart
  3. Click −
- **Expected result:** "Clay mug x 1"; total $18
- **Actual result:**
- **Status:** Not run

## TC17: Remove last unit

- **Module:** Cart
- **Priority:** High
- **Preconditions:** Fresh page; Clay mug added once
- **Test data:** Clay mug
- **Steps:**
  1. Open cart
  2. Click −
- **Expected result:** Empty cart message; total $0; count 0
- **Actual result:**
- **Status:** Not run

## TC18: Close button

- **Module:** Cart
- **Priority:** Medium
- **Preconditions:** Fresh page; cart window is open
- **Test data:** None
- **Steps:**
  1. Click "Close"
- **Expected result:** Cart window closes; page is usable
- **Actual result:**
- **Status:** Not run

## TC19: Place demo order

- **Module:** Checkout
- **Priority:** High
- **Preconditions:** Fresh page; Clay mug added once
- **Test data:** Clay mug
- **Steps:**
  1. Open cart
  2. Click "Place demo order"
- **Expected result:** Thank-you message; total $0; count 0
- **Actual result:**
- **Status:** Not run

## TC20: Order with empty cart

- **Module:** Checkout
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** None
- **Steps:**
  1. Open cart
  2. Click "Place demo order"
- **Expected result:** No thank-you message; cart stays empty
- **Actual result:**
- **Status:** Not run

## TC21: Refresh resets cart

- **Module:** Cart
- **Priority:** Low
- **Preconditions:** Fresh page; Clay mug added once
- **Test data:** Clay mug
- **Steps:**
  1. Reload the page
- **Expected result:** Button reads "Cart (0)" (by design, cart is not saved)
- **Actual result:**
- **Status:** Not run

## TC22: Mobile layout

- **Module:** UI
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Phone
- **Steps:**
  1. Scroll the page
  2. Open the cart
- **Expected result:** No sideways scroll; all buttons visible and tappable
- **Actual result:**
- **Status:** Not run

## TC23: Partial word search

- **Module:** Search
- **Priority:** Low
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** ca
- **Steps:**
  1. Type the data in search
- **Expected result:** Only Soy candle shows
- **Actual result:**
- **Status:** Not run

## TC24: Special characters

- **Module:** Search
- **Priority:** Low
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** @#$
- **Steps:**
  1. Type the data in search
- **Expected result:** "No products found"; page does not break
- **Actual result:**
- **Status:** Not run

## TC25: Trailing space

- **Module:** Search
- **Priority:** Low
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** "mug " (space at end)
- **Steps:**
  1. Type the data in search
- **Expected result:** Clay mug shows
- **Actual result:**
- **Status:** Not run

## TC26: Category word in search

- **Module:** Search
- **Priority:** Low
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** pottery
- **Steps:**
  1. Type the data in search
- **Expected result:** "No products found" (names only are searched)
- **Actual result:**
- **Status:** Not run

## TC27: Cart kept while filtering

- **Module:** Cart
- **Priority:** Medium
- **Preconditions:** Fresh page; Clay mug added once
- **Test data:** Candles
- **Steps:**
  1. Select Candles
  2. Open cart
- **Expected result:** Clay mug is still listed
- **Actual result:**
- **Status:** Not run

## TC28: Total with mixed quantities

- **Module:** Cart
- **Priority:** High
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** 2 mugs, 1 vase
- **Steps:**
  1. Add the products
  2. Open cart
- **Expected result:** Count 3; total $68
- **Actual result:**
- **Status:** Not run

## TC29: Add every product

- **Module:** Cart
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** All 6
- **Steps:**
  1. Add each once
  2. Open cart
- **Expected result:** Count 6; total $176
- **Actual result:**
- **Status:** Not run

## TC30: Large quantity

- **Module:** Cart
- **Priority:** Low
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Clay mug x 10
- **Steps:**
  1. Click "Add to cart" 10 times
  2. Open cart
- **Expected result:** Quantity 10; total $180
- **Actual result:**
- **Status:** Not run

## TC31: Remove one of two products

- **Module:** Cart
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Mug, vase
- **Steps:**
  1. Add both
  2. Open cart
  3. Click − on mug
- **Expected result:** Only vase remains; total $32
- **Actual result:**
- **Status:** Not run

## TC32: Shop again after order

- **Module:** Checkout
- **Priority:** Medium
- **Preconditions:** Fresh page; Clay mug added once
- **Test data:** Tote bag
- **Steps:**
  1. Place order
  2. Close cart
  3. Add Tote bag
  4. Open cart
- **Expected result:** Only Tote bag; total $22
- **Actual result:**
- **Status:** Not run

## TC33: Escape closes cart

- **Module:** Accessibility
- **Priority:** Low
- **Preconditions:** Fresh page; cart window is open
- **Test data:** Esc key
- **Steps:**
  1. Press Esc (computer)
- **Expected result:** Cart window closes
- **Actual result:**
- **Status:** Not run

## TC34: Add product by keyboard

- **Module:** Accessibility
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Tab, Enter
- **Steps:**
  1. Tab to an "Add to cart" button
  2. Press Enter
- **Expected result:** Focus outline visible; count becomes 1
- **Actual result:**
- **Status:** Not run

## TC35: Second browser

- **Module:** Compatibility
- **Priority:** Medium
- **Preconditions:** Store is open on a freshly loaded page
- **Test data:** Chrome and one other
- **Steps:**
  1. Run TC01, TC12, TC19 in both
- **Expected result:** Same results in both browsers
- **Actual result:**
- **Status:** Not run
