# Grafana Tempo on TOS privacy policy

Tempo receives OpenTelemetry traces from connected applications or collectors for local storage and querying. Traces can include service names, timestamps, operation names and attributes supplied by the sender. Filter credentials and personal data from attributes before export.

Trace blocks and write-ahead logs live under `/data/tempo` in the TOS app data directory. Clients allowed to reach the query endpoint can read stored traces. Restrict collection and query ports to trusted clients or put them behind an authenticated TLS gateway. The package disables Grafana Labs usage reporting. Installing or updating can contact TOS, GitHub and Docker Hub for packages and images. [Tempo usage reporting](https://grafana.com/docs/tempo/latest/configuration/anonymous-usage-reporting/)

The NAS administrator handles data access and removal, monitors the instance's trace retention, and manages any backups. Review TOS data removal options before uninstalling. For packaging issues, use the repository issue tracker with traces and sensitive details removed.
