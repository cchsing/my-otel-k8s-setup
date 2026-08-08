# Helm Commands

```
docker pull ghcr.io/open-telemetry/opentelemetry-operator/opentelemetry-operator:latest
docker pull ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector:latest
docker pull ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-contrib:latest
docker pull ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-k8s:latest
docker pull ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:latest
docker pull quay.io/signalfx/splunk-otel-collector:latest
docker pull quay.io/signalfx/splunk-otel-instrumentation-java:latest
docker save -o opentelemetry-operator-latest.tar ghcr.io/open-telemetry/opentelemetry-operator/opentelemetry-operator:latest
docker save -o opentelemetry-collector-latest.tar  ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector:latest
docker save -o opentelemetry-collector-contrib-latest.tar  ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-contrib:latest
docker save -o opentelemetry-collector-k8s-latest.tar  ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-k8s:latest
docker save -o autoinstrumentation-java-latest.tar ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:latest
docker save -o splunk-otel-collector-latest.tar quay.io/signalfx/splunk-otel-collector:latest
docker save -o splunk-otel-instrumentation-java-latest.tar quay.io/signalfx/splunk-otel-instrumentation-java:latest
```


```
docker pull ghcr.io/open-telemetry/opentelemetry-operator/opentelemetry-operator:0.153.0
docker pull ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-contrib:0.155.0
docker pull ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:2.29.0
docker pull quay.io/signalfx/splunk-otel-collector:0.154.2
docker pull quay.io/signalfx/splunk-otel-instrumentation-java:v2.29.0

docker save -o opentelemetry-operator-0.153.0.tar ghcr.io/open-telemetry/opentelemetry-operator/opentelemetry-operator:0.153.0
docker save -o opentelemetry-collector-contrib-0.155.0.tar ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-contrib:0.155.0
docker save -o autoinstrumentation-java-2.29.0.tar ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:2.29.0
docker save -o splunk-otel-collector-0.154.2.tar quay.io/signalfx/splunk-otel-collector:0.154.2
docker save -o splunk-otel-instrumentation-java-v2.29.0.tar quay.io/signalfx/splunk-otel-instrumentation-java:v2.29.0
```