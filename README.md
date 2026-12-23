# Blocking Ad Script Main Frame Navigations Without User Activation

This proposal is an early design sketch by Google to describe the problem below and solicit feedback on the proposed solution. It has not been approved to ship in Chrome.

## Participate

- https://github.com/explainers-by-googlers/gestureless-ad-navigation-intervention/issues

## Problem

Ad scripts sometimes redirect the top level page without user intent or activation. This is an unexpected and disruptive experience for the user. Existing [framebusting protections](https://chromestatus.com/feature/5851021045661696) only apply to cross origin iframes that have never had [sticky user activation](https://html.spec.whatwg.org/multipage/interaction.html#sticky-activation). They do not stop spontaneous redirects from ad scripts in the main frame, same origin iframes, or cross origin iframes with stale activation.

Where we typically see such behavior on the web today is with tabunder ads. On receiving a user gesture, the page opens a new tab to the desired content that the user intended (which consumes the user activation), and then navigates the old tab to an advertising landing page. Then, when the user later hits the back button (on mobile), or switches back to the previous tab (on desktop) they will be returned not to the page they expected, but to an ad landing page.

## Proposal

Browsers may block a navigation if all of the following are true when the response is ready to commit:

- The navigation is renderer initiated and targets the primary main frame.
- The navigation was initiated by a script identified as an ad by the user agent.
  - The classification of ads is left to the discretion of the user agent, but the intent is to cover all browsing contexts (e.g., including ad script in the top frame). For example, Chrome detects ads using its [AdTagging](https://developer.chrome.com/docs/ads/detection) feature.
- The navigation did not have [transient user activation](https://html.spec.whatwg.org/multipage/interaction.html#transient-activation) when it started.
- The final origin to commit (after any server redirects) is cross site from the current primary main frame.

This follows the same pattern as existing browser interventions that restrict ad scripts and frames, including [blocking downloads in ad frames without user activation](https://chromestatus.com/feature/6311883621531648), the [Heavy Ad Intervention](https://developer.chrome.com/blog/heavy-ad-interventions), and the [Selective Permissions Intervention](https://github.com/explainers-by-googlers/selective-permissions-intervention).

## Exemptions

The intervention should not apply to:

- Browser initiated navigations.
- Navigations with transient user activation (normal ad clicks).
- Same site navigations, including redirects that bounce through another site and return to the same site.
- Navigations from an initial empty document.
- Navigations from or to browser extension URLs.

## Developer Visibility

When a navigation is blocked, the browser should notify developers through two channels:

- **[Reporting API](https://www.w3.org/TR/reporting-1/) and Console**: Queue an [Intervention Report](https://wicg.github.io/intervention-reporting/) with `id: "GesturelessAdNavigationIntervention"` and log an error to the console. Deliver the report to the initiating frame and, if different, to the primary main frame (including the direct child iframe's `id` and `src` attributes when applicable).
- **Developer Tools**: Surface an issue pointing to the initiating frame and the script location (URL, line, and column) that triggered the navigation.

## Security and Privacy Considerations

The intervention report delivered to the primary main frame uses a static message and, when triggered by a descendant iframe, only appends the `id` and `src` attributes from the primary main frame's own `<iframe>` element (stripped of credentials and fragments). No post redirect URLs, target URLs, or nested cross origin frame URLs are exposed.

## Chrome-Specific FAQ

**1. How does Chrome define an "ad script"?**
An ad script is any script whose URL matches a rule in Chrome's public [filter list](https://github.com/chromium/chromium-ads-detection) or that was loaded while an ad script was on the JavaScript stack. See [Ad detection in Chrome](https://developer.chrome.com/docs/ads/detection) for details, or inspect detected ad scripts and their provenance in Chrome DevTools under [Application > Ads](https://developer.chrome.com/docs/devtools/application/ads).

**2. What if an ad legitimately needs to navigate the top level page?**
Initiate the navigation synchronously in response to a user gesture (such as a click), before user activation is consumed by another action like opening a new tab.

**3. Will this intervention be enabled by default?**
Yes, after a gradual rollout to monitor for breakage and gather feedback.
