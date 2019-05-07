Status May 2019: The [Web Payments Working Group](https://www.w3.org/Payments/WG/) plans to revisit use cases supported by Payment Request API version 1, and nearby use cases that might be achievable with some modest changes or additions. This is a document in development and does not reflect any consensus. 

Web Payments Working Group participants interested in this work: Zouhir Chahoud (Microsoft), Adrian Hope-Bailie (Coil), Ian Jacobs (W3C), Chris Marconi (Capital One), Danny Russell (Worldpay), Rouslan Solomakhin (Google), Justin Toupin (Google), Laura Townsend (MAG), TBD (Shopify).

Others interested in this work: Puneet Shah (Adyen).

# Introduction

Payment Request API enables a user to complete a transaction more easily by reusing information stored in the browser or third party payment handlers. The Web Payments Working Group (WPWG) anticipates that version 1 of the specification will be completed in 2019. 

To help identify and prioritize enhancements to the next version of the API, the WPWG intends to use this wiki to identify:

* The primary use cases enabled through Payment Request API 1.0.
* The primary "nearby" use cases and enhancements to the API that would enable them.
* Use cases that, at this time, the WPWG considers are better handled through other approaches (e.g., Web form in conjunction with autofill).

# Terminology

The WPWG uses several terms in specific ways:

* '''Payment Method'''. An ecosystem for making a payment, such as a credit card payment, credit transfer, direct debit, cryptocurrency, or any of the "*Pay" methods. A payment method is characterized by an identifier (a "payment method identifier") and the request/response data model used by stakeholders in corresponding payment flows. In practice, the payment method identifier is either a URL or a short string (more on this later).
* '''Payment Instrument'''. Whereas a payment method is a data model (a sort of template), a payment instrument is an instance of that model. Thus, the "basic card" payment method (template) includes "cardholderName" and "cardNumber" and a specific payment instrument might set cardholderName="Jane Smith" and cardNumber="5500 0000 0000 0004."
* '''Payment Handler'''. A piece of software (Web page, native app, or built into the browser) capable of handling a request for payment on behalf of the user. A payment handler supports one or more payment methods. In the Web payments ecosystem, the user selects a payment instrument managed by a payment handler, and returns that data to the merchant Web site.
* '''Mediator'''. The mediator manages the communication between the merchant (or whoever is requesting payment) and the payment handlers available to the user. In most cases, the browser fulfills the role of mediator, but other software may also fulfill this role.

# Flows
# Use Cases
# Implementation status
* [Payment Request in caniuse](https://caniuse.com/#feat=payment-request)
# Supporting materials
* [Introductions / Demos](https://github.com/w3c/payment-request-info/wiki/Introductions)
* [FAQ](https://github.com/w3c/payment-request-info/wiki/FAQ)
* [Developer guides](https://github.com/w3c/payment-request-info/wiki/DeveloperGuides)
* [Previous Use Cases documentation of Web Payments IG](https://www.w3.org/TR/2018/NOTE-web-payments-use-cases-20180719/)
* [More resources](https://github.com/w3c/payment-request-info/wiki/)