# Sauce Demo (Shopify) - Bug Reports

## Bug #01: My Cart link gets stuck loading forever after adding an item
- Severity: High
- Browser / OS: Brave Browser on Windows 11
- Page: https://myshopify.com

### Steps to reproduce
1. Go to https://myshopify.com without logging in
2. Click on the Grey jacket product
3. Click Add to Cart (the top bar updates to `My Cart (1)`)
4. Click on My Cart (1) in the top right

### Expected result
It should take me to the cart page or open the cart drawer showing the Grey jacket so I can check out.

### Actual result
Nothing opens. It just adds `#` to the end of the URL (.../products/grey-jacket#) and a loading wheel spins at the top of the page forever.

### Video
[Video Project 3.mp4](../Video%20Project%203.mp4)
