Status: Notes by Matt Saxon.

## Quick summary:

1. Delay the appearance of the modal dialogue that is currently brought up on .Show()
2. Instead have the browser native chrome or an operating systems gesture that bring up the PaymentSheet. This gesture is available when .Show() is in effect.

## Problems:

1.	Recent A/B testing from Shopify has shown significant cart abandonment, specifically, on first use.
2.	Merchants also need a way to allow legacy payment page access for:
     
    a. Abandonment due to ‘new experience’

    b. Additional features not currently supported (e.g., vouchers)

    c. Preferred payment methods that are not available through Payment Request (either because the user does not have a payment handler, or because the browser does not support payment handlers).

Even Shopify, who have experimented the most, have not found a solution to dealing with 2c above, they restricted their pilot to only merchants who used cards.

Furthermore, their solution to 2b was not entirely satisfactory IMO.

## Hypothesis:

1.	We need an adoption mechanism that allows user to self-select for the use of the Payment Sheet experience linked to PaymentRequest API. This allows us to deal with the normal distribution of technical aptitude in any population. Commonly referred to early adopters/laggards etc.

## Proposal:

1.	Payment Sheet does not appear as a modal dialogue on call of PaymentRequest.Show()
2.	Instead on called to Show(), the following occurs;
a.	Browser informs the user that the payment sheet is available but some (typically visual) means (e.g. system tray notification)
b.	Payment Sheet is only made modal via a further gesture, e.g. swipe up, click on tool bar, select icon from system tray
c.	Browser page remains available for interaction and under merchant control until above gesture is made, allowing the traditional payment experience to occur in the main browser pane

## Benefits:

1.	Traditional model can remain unchanged as per user experience, removing card abandonment issue for laggards
2.	Early adopters can self-select for WebPayments experience with a well known gesture which is platform/browser dependent making is clearer that this is not a traditional web interaction
3.	Specific scheme branding outcomes can be met, all be it by browser native rendering rather than merchant web page render
4.	Merchant can use standard browser pane to alert users to optional experience if desired, e.g. ‘you will get a faster checkout by using the [insert vendor specific browser feature]’ (yes this would require some feature detection by the web-page, but would easily be created in a reusable JS library)
5.	In a full WebPayments experience, the merchants site in the browser pane can instruct the user to pay via the browser
6.	This effectively separate the web-page gesture, which a user expects to result in a page navigation from a non-browser gesture, which the user will reasonably expect to product a response from outside the browser pane.

## Additional musings

1.	Is a WebPayments brand required in the above experience? I’m not clear it is
2.	If not, is a vendor specific brand appropriate, understandable to the user? From my perspective, I think it’s reasonable to use vendor specific, this is often the case with standards, e.g. 3DS is known as different consumer names by each scheme Verified by Visa, Mastercard SecureCode etc.
3.	Is the WebPayments experience really a checkout experience, so taking Chrome as an example is this actually “Google Checkout” (brand was used up until 2013!) rather than “Google Pay”? This logically fits nicely as Google Checkout would support other payment methods apart from Google Pay.


