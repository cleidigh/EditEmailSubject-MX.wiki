Naming Convention (discussion, but we need to define it)
* The technology is called WebExtension as used by Chrome and FF
* The default APIs are called WebExtension API (coming from FF)
* Our own additional "Thunderbird only" APIs are called MailExtension APIs.
* The top-level "group" is called "add-ons" and we have
  * "legacy add-ons" (pre TB68),
  * "legacy WebExtension add-ons" (TB68 using the legacy flag),
  * "WebExtension add-ons" (TB68+ and not using the legacy flag)
* legacy comes in two flavours: XUL and Bootstrapped
* each add-on type can be either a "theme" or an "extension"
* A "MailExtension" is an addon (or just an extension, excluding themes?) which using MailExtensions API (?)


Developing Add-Ons
* About Thunderbird Add-Ons
  * Legacy Add-Ons
    * Pointers to MDN docs and everything related to legacy (and WX Experiemnts)
  * MailExtensions (diagram of components, WX vs MX, non-working WX in TB, TB UI is not yet content scripts)
* MailExtensions Examples
  * Extension
  * Theme
  * https://github.com/thundernest/sample-extensions
  * More repos? Consolidate?
* Converting Legacy Add-Ons to MailExtension
  * TB52 -> TB60
  * TB60 -> TB68
  * TB68 -> TB78
* [Debugging in Thunderbird](debugging)

Where to slip in WX experiments?