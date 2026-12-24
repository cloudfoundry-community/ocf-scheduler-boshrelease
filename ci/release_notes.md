This release packages ocf-scheduler 2.4.0 and ocf-scheduler-cf-plugin 2.1.0. It
has no database migration.

# Upgrading

* **The scheduler and the smoke tests now verify certificates.** If a private CA
  signed the certificate of the CF API, UAA, or a server that scheduled calls go
  to, set `scheduler.ca_certs` before you deploy, and `cf.ca_certs` for the smoke
  tests. Without it, the scheduler stops at startup when it cannot verify the CF
  API, answers requests with 401 when it cannot verify UAA, and fails the calls
  it cannot verify. A server with an expired or wrong-name certificate needs a
  new certificate.
* **Remove any shell escaping from your properties.** Properties of both jobs now
  reach the programs as you write them. If you escaped `$`, a quote, a backquote,
  or a backslash, take the escaping out.
* **Some addresses are refused at startup.** `scheduler.cf.api` and
  `scheduler.uaa.endpoint` must be `http` or `https` URLs. In
  `scheduler.postgres.uri`, write an `@` in the password as `%40`.

# New properties

| Property | Use |
| -------- | --- |
| `scheduler.ca_certs`, `cf.ca_certs` | Extra CAs to trust, as one text or a list |
| `scheduler.skip_ssl_validation`, `cf.skip_ssl_validation` | Do not verify the CF API and UAA. For testing only |
| `scheduler.tls.certificate`, `scheduler.tls.private_key` | Serve the API over TLS. Register the route with `tls_port` |

Without the `tls` properties the scheduler serves plain HTTP, as before.

# Fixes

* A `$`, a backquote, or a backslash in a property no longer changes the value or
  runs as a command.
* The smoke tests no longer put the CF password on a command line, where other
  processes on the VM could read it.
* Damaged CA text, or a `skip_ssl_validation` that is not true or false, stops the
  deployment with a reason.

# Packaged software

* [ocf-scheduler 2.4.0](https://github.com/cloudfoundry-community/ocf-scheduler/releases/tag/v-2.4.0)
  fixes when some schedules run, such as `H/1`, and keeps the result of runs that
  a restart interrupts. Read its notes before you upgrade.
* [ocf-scheduler-cf-plugin 2.1.0](https://github.com/cloudfoundry-community/ocf-scheduler-cf-plugin/releases/tag/v-2.1.0)
  verifies the scheduler's certificate, and exits with 1 when a command fails.

# Deployment
