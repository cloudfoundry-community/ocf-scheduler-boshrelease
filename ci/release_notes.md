This release packages ocf-scheduler 2.4.1 and ocf-scheduler-cf-plugin 2.1.1. It
has no database migration.

# Upgrading

Nothing to do when you come from 2.4.0: no properties change.

# Changes

* **The digest of this release is now SHA-256.** In your manifest it stays under
  the key `sha1`, and its value starts with `sha256:`.
* The README says how people install the cf CLI plugin. Deploying this release
  does not install it on their machines; the copy in it is for the smoke tests.

# Packaged software

* [ocf-scheduler 2.4.1](https://github.com/cloudfoundry-community/ocf-scheduler/releases/tag/v-2.4.1)
  changes one answer of the service broker, and is built with Go 1.27.5.
* [ocf-scheduler-cf-plugin 2.1.1](https://github.com/cloudfoundry-community/ocf-scheduler-cf-plugin/releases/tag/v-2.1.1)
  has the same commands as 2.1.0.
