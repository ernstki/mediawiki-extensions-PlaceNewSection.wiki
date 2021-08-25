## Changes to the hooks used by this extension

Stuff I'll need to contend with if restoring backward-compatibility back to 1.31:

* https://phabricator.wikimedia.org/T200247 - `MagicWord::get()` hard-deprecated in 1.33; replaced with MagicWordFactory service

## Resources that were helpful getting this working with 1.35

* super-helpful: <https://github.com/staspika/mediawiki-numberedheadings/pull/3>
* looking at <https://github.com/wikimedia/mediawiki/commit/112b6f3>, right where the deprecated method was removed, to see how they had implemented it as a shim using the new `MagicWordFactory` API

### Resources that were _not_ super-helpful

* all of mediawiki.org and the class documentation
* https://github.com/wikimedia/mediawiki-extensions-examples