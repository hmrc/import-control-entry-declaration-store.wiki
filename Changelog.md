## Changelog

## 22nd February 2021
* Change to `Production` and `Sandbox`: The `<MesRecMES6>` element is now optional for ENS declarations and amendments. XML schemas (downloadable from the [Developer Hub page for this API](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/import-control-entry-declaration-store/1.0)) have been updated to reflect this. 

## 5th August 2020
**ℹ️ Information only** `Testable in Sandbox`
* Submission made with the customs office of first entry `<RefNumCUSOFFFENT731>` in Northern Ireland a rejection will be issued regardless of the value of the header.

## 14th December 2020
* Change to `Sandbox`: Movement reference numbers for simulated risking of new declarations are now generated to start with the last two digits of the year, followed by GB (rather than 01AB).
* Change to `Sandbox`: Movement reference numbers for simulated risking of amended declarations now use the value in supplied in the amendment (rather than generating a new one). 