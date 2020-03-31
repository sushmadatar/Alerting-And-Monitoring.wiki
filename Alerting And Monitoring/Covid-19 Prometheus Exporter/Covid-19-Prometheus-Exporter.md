This is a [custom Prometheus Exporter](https://prometheus.io/docs/instrumenting/writing_exporters/) using [Java Library](https://github.com/prometheus/client_java).

It uses JSOUP to scrape data from web-page. The scraped data is then converted into metrics. These metrics are periodically scraped by [Prometheus](https://prometheus.io/) and stored as time series data.

At the end of the monitoring tool chain is the [Grafana](https://grafana.com/). 
Grafana is used to plot the COVID-19 data.

[[Covid.PNG|Grafana Dashboard]]
