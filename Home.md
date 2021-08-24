## Changes to the hooks used by this extension

Stuff I'll need to contend with if restoring backward-compatibility back to 1.31:

* https://phabricator.wikimedia.org/T200247 - `MagicWord::get()` hard-deprecated in 1.33; replaced with MagicWordFactory service
