Documenting here steps (initiated in 2020 and completed in 2021) to advance [Payment Request API 1.0](https://w3c.github.io/payment-request/) to Recommendation. Questions? Ian Jacobs.

# Context

* Payment Request API has been implemented in two browser engines (Chromium, Webkit) for several years.
* See the [implementation report](https://w3c.github.io/test-results/payment-request/all.html) and [tests with fewer than 2 implementations](https://w3c.github.io/test-results/payment-request/less-than-2.html).
* To further align the specification with implementations, see [milestones](https://github.com/w3c/payment-request/milestone/9) for what issues we expect to resolve before progressing on the Recommendation Track.
* Because we anticipate removing a small number of features that are not implemented interoperably, per the W3C Process we expect to return to Candidate Recommendation prior to advancing to Proposed Recommendation.

# Timeline

* Prior to 15 October 2020:
   * Complete [milestones](https://github.com/w3c/payment-request/milestone/9)
   * Create interop report
   * <del>Give heads-up to i18n groups based on their [i18n issue tracking](https://www.w3.org/PM/horizontal/?repo=w3c/i18n-activity#payment-request)</del>
* 15 October - 26 October: <del>Call for Consensus to the Web Payments Working Group</del>; see [CfC email](https://lists.w3.org/Archives/Public/public-payments-wg/2020Oct/0006.html). At the same time:
   * <del>Notify horizontal groups</del> per [guide on horizontal review](https://www.w3.org/Guide/documentreview#how_to_get_horizontal_review). We want to allow six weeks for these groups to consider the small number of changes that we have made since the most recent substantive CR publication ([PR API 12 Dec 2019](https://www.w3.org/TR/2019/CR-payment-request-20191212/)). We are taking into account that TPAC is happening and groups are busy.
   * <del>Notify public</del>. See [blog post by Ian](https://www.w3.org/blog/wpwg/2020/10/16/preparing-to-advance-payment-request-api-1-0-to-recommendation/).
* 19-22 October: [WPWG meeting](https://github.com/w3c/webpayments/wiki/2020-TPAC-WPWG-agenda)
   * Our agenda includes time to address some issues.
* 26-30 October: Publishing moratorium
* 27 October: <del>[Decision](https://lists.w3.org/Archives/Public/public-payments-wg/2020Oct/0012.html) sent to WPWG.</del>
* 09 November: <del>[Transition request](https://www.w3.org/Guide/transitions?profile=CR&cr=snapshot).</del>
   * [PR API transition request](https://github.com/w3c/transitions/issues/287)
   * [MerchantValidationEvent interface transition request](https://github.com/w3c/transitions/issues/288)
* 20 November: <del>Director's Decision</del>, assuming time was required to schedule and hold a meeting with the Director.
   *  [PR API approval](https://github.com/w3c/transitions/issues/287#issuecomment-731395499)
   *  [MerchantValidationEvent approval](https://github.com/w3c/transitions/issues/288#issuecomment-727013306)
* 30 November: Publication Request
   * Due to dependencies between the specifications, indicate to the Webmaster that PR API needs to be published first.
* 3 December: <del>[Announce Candidate Recommendation](https://www.w3.org/blog/news/archives/8779) (and message to AC)</del> 
   * This triggers a 60-day exclusion period. During this time we can also start the Proposed Rec AC review.
* 8 December: <del>Publish [MerchantValidationEvent](https://www.w3.org/TR/2020/NOTE-merchant-validation-20201208/) Note</del>
* 23 December - 1 January: Publishing moratorium
* 14 January 2021: Deadline for comments

In Q2 2021 we adapted our timeline based on (1) a desire to address a previous privacy issue and (2) I18N review.

* 2 June: <del>[Call for Consensus](https://lists.w3.org/Archives/Public/public-payments-wg/2021Jun/0000.html)</del> in the WPWG to republish A CR snapshot AND ALSO (because we are only removing things) to advance to PR without another Call for Consensus (until 18 June)
* 22 June: <del>[Transition request](https://github.com/w3c/transitions/issues/346) to republish a CR snapshot.</del>
   * This triggers a 60-day exclusion period. During this time we can also start the Proposed Rec AC review.
* 28 June: <del>[Director Approval](https://github.com/w3c/transitions/issues/346#issuecomment-868786554)</del>. Request Webmaster re-publication as a CR.
* 29 June: <del>[Re-publication of the CR](https://www.w3.org/blog/news/archives/9122).</del>
   * Note: The CR triggers a 60-day exclusion opportunity (even though we only removed features). Thus, there is a 6-week gap until requesting to advance to PR.
   * Note: <del>During this time we will update the [implementation report](https://w3c.github.io/test-results/payment-request/all.html) and [less than 2](https://w3c.github.io/test-results/payment-request/less-than-2.html).</del>
   * Note: <del>Turn on auto-publishing</del>.
* 4 September: End of 60-day exclusion opportunity
* 7 September: <del>[Transition request to PR](https://github.com/w3c/transitions/issues/377)</del>
* 13-17 September: Publishing Moratorium
* 29 September: <del>Publication request for 30 September</del>
* 30 September: <del>[Publication of PR and Start of AC Review](https://www.w3.org/blog/news/archives/9269)</del>
* 18-29 October: Publishing Moratorium
* 28 October: End of Advisory Committee Review
* 1 November: Transition Request to Recommendation for PR API and PMI
* 9 November: Publication of Recommendations

Note: Dates in part determined with help from the [milestone calculator](https://w3c.github.io/spec-releases/milestones/).

# Implementation Notes

* [Implementation report](https://w3c.github.io/test-results/payment-request/all.html)

## Less than Two View

Notes on [less than 2 view](https://w3c.github.io/test-results/payment-request/less-than-2.html)

* Does not affect interop
   * Regarding 4 allowpayment request tests: Payment Request API 1.0 deprecated <code>allowpaymentrequest</code> on iframes in favor of <code>allow="payment"</code>. Payment Request in Webkit can only be used with ApplePay, but not within an iframe, so lack of support today does not affect interoperability in practice. We anticipate that should this change, feature policy would be the preferred direction.
* Bugs to be fixed
   * Regarding 1 idlharness test:  The "PaymentRequest interface object length" test is checking the number of non-optional constructor arguments. To support the [Digital Goods API](https://github.com/WICG/digital-goods/blob/master/explainer.md) (see [issue 912](https://github.com/w3c/payment-request/issues/912)), Chrome made the <code>details</code> parameter of the PaymentRequest constructor optional, reducing the number of non-optional arguments from 2 to 1. The fix is likely to depend on discussion of the Digital Goods API's future. This does not affect interoperability.
   * Regarding 1 payment request constructor test (duplicate PMI): This is a [bug in Webkit](https://bugs.webkit.org/show_bug.cgi?id=220824). (Update: Apparently this was fixed!)
   * Regarding 6 show / consume tests: Chrome is known not to comply, but there are some users who depend on this behavior. The expectation is that [user activation delegation](https://discourse.wicg.io/t/capability-delegation/4821) will provide the desired functionality. Once available, Chrome plans to change code to bring it into compliance with Payment Request.