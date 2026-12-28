# Cloud Anchors: safety and status

**Cloud Anchor integration is currently blocked pending secure authorization and device verification.** Local AR does not require this feature, Firebase, a cloud account or credentials.

Never create or bundle a service-account private key in an Android/iOS application; a key shipped in the app can be extracted. Do not add `cloudAnchorKey.json` to the iOS Runner or Flutter assets. If a service-account private key was ever distributed, revoke and rotate it with the project owner, and review accesses. No actual exposed key has been confirmed by this repository review.

For implementation research, refer to [official ARCore authorization](https://developers.google.com/ar/develop/authorization), [iOS Cloud Anchors](https://developers.google.com/ar/develop/ios/cloud-anchors/developer-guide), [Android Cloud Anchors](https://developers.google.com/ar/develop/java/cloud-anchors/developer-guide), and [Google IAM service-account key safety](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys).

The intended design is a secure owner-controlled token-issuing backend (or supported scoped authorization option); short-lived tokens on the client, no embedded key, explicit opt-in before sending scene/location data, and clear errors/expiry/cancellation. Shared anchor hosting and resolving must remain disabled or return an unsupported error until tested. Do not provision or authorize a cloud project as part of ordinary contributions.
