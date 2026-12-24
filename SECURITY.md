# NAVIGAM Travel Day security and data handling

This page covers the public Travel Day connector and its sample preview. It does not cover private trip management, the mobile app or checkout.

## What the connector can do

The remote service provides read-only planning tools. Use tools/list for the current list. Explicit requests may include hotel or activity searches using public trip criteria. The public connector cannot sign into an account, make bookings, initiate check-in or take payments.

Use a public destination, language, pace and optionally four to six public sights. For follow-up searches use only the public sample link. Do not send private addresses, precise personal locations, contact details, travel documents, credentials, order references or conversation transcripts. Input checks reject unexpected tool fields and some sensitive patterns. They cannot detect all personal information in free text.

## Processing and safeguards

- The public service uses HTTPS, JSON request validation, bounded request sizes and no-store API responses. It restricts browser origins when supplied and disallows camera, microphone and geolocation access in the preview.
- Hosting runs on Vercel with the application functions configured in the United States. Network routing, operational metadata and provider processing may involve other countries. The connector does not need a customer database or an account identifier.
- Automatic discovery can send public place names to Wikipedia and Wikivoyage using a service client. It does not forward the traveller's cookies, authorization headers or chat history. The service restricts outbound destinations, refuses redirects and limits concurrent lookups and response sizes.
- Weather requests send only fixed public city-centre coordinates to MET Norway. Date filtering takes place on the server. Optional searches may send trip criteria to suppliers. Following a supplier link opens a third-party site. Keep amounts and voting examples anonymous.
- In-memory destination results can be reused for up to 30 minutes. Runtime cleanup may occur later. This interval does not describe retention by hosting providers, Wikimedia or the AI service.
- The preview URL fragment carries the public sample and can include a channel label. Anyone with the link can read the sample. Optional map links open a separate service. The optional full-trip website link carries a plan, language, purchase flag, campaign, source label and minute-level time tag. It does not include the itinerary fragment. The separate website can attribute a later purchase to a referral channel.

## Reporting a concern

Email [NAVIGAM](mailto:mynavigam@gmail.com) privately with the affected feature, approximate time and a description using fictional examples. Do not file sensitive material in a public issue. Do not include passwords, identity documents, private links or live customer data. Privacy and deletion requests can use the same contact.

[Privacy policy](https://www.navigam.com/privacy.html) · [Connector documentation](./README.md) · [Vercel Trust Center](https://security.vercel.com/) · [Wikimedia privacy policy](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy)

Provider audit reports describe their respective scopes. This page makes no claim of independent certification for NAVIGAM or approval by any AI platform.
