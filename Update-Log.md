# Update Process of the _EditEmailSubject_ add-on
This project started off with version 2.1.1 which is compatible with TB60. We keep the sources of the original add-on in a subfolder of the master branch:
[Original version 2.1.1](https://github.com/cleidigh/EditEmailSubject-MX/tree/master/editemailsubject-original/src/editemailsubject-2.1.1-tb)

## Step #1 : Preparations
The add-on has been using a compressed jar. This has been removed.

Changes:
* [Remove JAR](https://github.com/cleidigh/EditEmailSubject-MX/compare/e35657f..57e4492)

## Step #2 : Update for TB68
This step includes all the changes required due to internal changes in Thunderbird 68 and the conversion from a legacy XUL add-on to a WebExtension using the legacy XUL support.  

Changes:
* [Initial update for TB68](https://github.com/cleidigh/EditEmailSubject-MX/commit/4e668705bbf5d56d8d291eae7165627b394ba7ee)
* [Remove usage of ondialog* which is no longer supported in TB68](https://github.com/cleidigh/EditEmailSubject-MX/commit/0530c9a119f822ec81f56cb6e7ab619c7f8609b8)
* [Fixing the IMAP mode](https://github.com/cleidigh/EditEmailSubject-MX/commit/6921961d55b9fc97c7367639358d5bb19646d4fb)
* [Release as v3.0.0b2](https://github.com/cleidigh/EditEmailSubject-MX/commit/2381ed0fd6ae405ead3a48e6b032bfb9359549c6)

The version after this step has been released as [v3.0.0b2](https://github.com/cleidigh/EditEmailSubject-MX/releases/tag/3.0.0b2).
