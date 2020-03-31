This is a [custom Prometheus Exporter](https://prometheus.io/docs/instrumenting/writing_exporters/) using [Java Library](https://github.com/prometheus/client_java).

It is using JSOUP for scraping webpages to fetch the data. Fetched data is passed to Prometheus with the help of gauges.
Grafana is used to plot the COVID-19 data.

[[Covid.PNG|Grafana Dashboard]]
