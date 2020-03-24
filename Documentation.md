Naming Convention (discussion, but we need to define it)
* The technology is called WebExtension as used by Chrome and FF
* The default APIs are called WebExtension API (coming from FF)
* Our own additional "Thunderbird only" APIs are called MailExtension APIs.
* The top-level "group" is called "add-ons" and we have
  * "legacy add-ons" (pre TB68),
  * "legacy WebExtension add-ons" (TB68 using the legacy flag),
  * "WebExtension add-ons" (TB68+ and not using the legacy flag)
* legacy comes in two flavours: Overlays/Classic(ASK!) and Bootstrapped
* each add-on type can be either a "theme" or an "extension"
  * due themes still show up in the "theme section"
  * difference between "themes" and light weight themes"
  * themes deprectaed
* A "MailExtension" is an extenion/theme/languagepack using WebExtension technology in Thunderbird (WebExtension API + MailExtension API)

John: add Language packs to top add-on page on DTN
