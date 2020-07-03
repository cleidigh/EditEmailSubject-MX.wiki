Naming Convention (discussion, but we need to define it)
* The technology is called WebExtension as used by Chrome and FF
* The default APIs are called WebExtension API (coming from FF)
* Our own additional "Thunderbird only" APIs are called MailExtension APIs.
* The top-level "group" is called "add-ons" and we have
  * "legacy add-ons" (pre TB68),
  * "legacy WebExtension" (TB68 using the legacy flag),
  * "MailExtension" (TB68+ and not using the legacy flag)
* legacy comes in two flavours: Overlays and Bootstrapped
