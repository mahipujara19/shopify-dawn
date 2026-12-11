# goodthings: Shopify Messaging email templates

Three product-marketing campaigns in the store's style: black and white, square buttons, the olive footer colours (#424940 / #f2f1ea), the Assistant font and the goodthings logo. They use real products and current prices (checked 11 Dec 2026).

| Campaign | Copy sheet | HTML version |
| --- | --- | --- |
| New arrivals | [01-new-arrivals.md](01-new-arrivals.md) | [01-new-arrivals.html](01-new-arrivals.html) |
| Sale | [02-sale.md](02-sale.md) | [02-sale.html](02-sale.html) |
| Everyday essentials | [03-everyday-essentials.md](03-everyday-essentials.md) | [03-everyday-essentials.html](03-everyday-essentials.html) |

## How to use them

In Shopify admin, open **Marketing → Shopify Messaging → Create campaign → Email**, then use either way:

**A. Standard editor (always works).** Pick a simple template, then paste from the copy sheet (`.md`):

- **Subject** and **Preview text** go in the email settings at the top.
- **Heading**, **Body** and **Button** go in the text and button sections.
- Add a **Products** section and pick the products listed in the sheet. Shopify fills in their images and prices for you.

**B. HTML version.** Where the editor offers a *Custom HTML* or *Code* section, paste the whole `.html` file. Then:

- Set the subject and preview text from the copy sheet.
- Delete the template's other sections so content isn't repeated.

The HTML is self-contained: inline styles, no scripts, no Liquid. Every image is already on Shopify's CDN.

## Before you send

- **Links** point to `https://e-commerce-kjzekdun.myshopify.com`. If you connect a custom domain, find and replace it. The storefront is password-protected right now, so links will stop at the password page until the store opens.
- **Footer**: Shopify adds the required footer with your address and unsubscribe link to every marketing email. Don't remove it, and don't add a second one.
- **Sale collection**: the sale email links to **All products** because the store has no Sale collection yet. To fix that, create an automated collection *Sale* with the condition *Compare-at price is greater than 0*. Then change the button link to `/collections/sale`.
- **Prices** in the HTML are typed in. If prices change, update them, or use option A, where the Products section stays up to date.
- Send yourself a test email from the editor and check it on a phone before scheduling.
