1. What information does this feature expose, and for what purposes?
    * It does not intentionally expose new cross-origin information; it blocks cross-site top-level navigations initiated by ad scripts without transient user activation.
    * As with other ad interventions (such as Heavy Ads, Selective Permissions, and blocking downloads in ad frames), a script can infer that it was classified as an ad by observing that its navigation was blocked or by receiving an Intervention Report.
    * When a blocked navigation is triggered from a descendant iframe, the Intervention Report delivered to the primary main frame uses a static message and only includes the `id` and `src` attributes of the primary main frame's own direct child `<iframe>` element (stripped of credentials and fragments). No target URLs, post-redirect URLs, or nested cross-origin frame URLs are exposed.
1. Do features in your specification expose the minimum amount of information necessary to implement the intended functionality?
    * Yes.
1. Do the features in your specification expose personal information, personally-identifiable information (PII), or information derived from either?
    * No.
1. How do the features in your specification deal with sensitive information?
    * N/A.
1. Does data exposed by your specification carry related but distinct information that may not be obvious to users?
    * No.
1. Do the features in your specification introduce state that persists across browsing sessions?
    * No.
1. Do the features in your specification expose information about the underlying platform to origins?
    * No.
1. Does this specification allow an origin to send data to the underlying platform?
    * No.
1. Do features in this specification enable access to device sensors?
    * No.
1. Do features in this specification enable new script execution/loading mechanisms?
    * No.
1. Do features in this specification allow an origin to access other devices?
    * No.
1. Do features in this specification allow an origin some measure of control over a user agent's native UI?
    * No.
1. What temporary identifiers do the features in this specification create or expose to the web?
    * None.
1. How does this specification distinguish between behavior in first-party and third-party contexts?
    * It applies in both first-party and third-party contexts (main frame, same-origin iframes, and cross-origin iframes) whenever the initiating script is classified as an ad and the final destination is cross-site from the primary main frame. Same-site navigations are exempt.
1. How do the features in your specification work in the context of a browser's Private Browsing or Incognito mode?
    * It works the same in normal and Private Browsing / Incognito mode.
1. Does this specification have both "Security Considerations" and "Privacy Considerations" sections?
    * No specification change is required, as the HTML Standard already allows user agents to abort navigations for user-agent-specific reasons. The explainer includes a Security and Privacy Considerations section.
1. Do features in your specification enable origins to downgrade default security protections?
    * No.
1. What happens when a document that uses your feature is kept alive in BFCache (instead of getting destroyed) after navigation, and potentially gets reused on future navigations back to the document?
    * It continues to work as intended.
1. What happens when a document that uses your feature gets disconnected?
    * No change in behavior.
1. Does your spec define when and how new kinds of errors should be raised?
    * Blocked navigations are canceled and emit a Reporting API Intervention Report (`id: "GesturelessAdNavigationIntervention"`) along with a console error and DevTools issue. No new JavaScript exception types are introduced.
1. Does your feature allow sites to learn about the user's use of assistive technology?
    * No.
1. What should this questionnaire have asked?
    * Unknown.
