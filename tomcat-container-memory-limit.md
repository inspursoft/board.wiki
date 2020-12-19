# Tomcat evaluate *JAVA_OPTS* environment for jvm memory setting.

JAVA_OPTS="-Xms4096m -Xmx4096m -XX:PermSize=512M -XX:MaxPermSize=1024m"

# Kubernetes Pod use *request/limit* for memory setting.
```yaml
resources:
  limits:
    cpu: "1"
    memory: 5Gi
  requests:
    cpu: "1"
    memory: 2Gi
```

# Customize Tomcat Pod should be like this:

``` yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    instance: t1
    name: t1-nlp-segment
  name: t1-nlp-segment
spec:
  containers:
  - env:
    - name: JAVA_OPTS
      value: -Xms4096m -Xmx4096m -XX:PermSize=512M -XX:MaxPermSize=1024m
    image: 10.111.24.131:5000/library/nlp-cs-segment:1.1
    imagePullPolicy: IfNotPresent
    name: nlp
    ports:
    - containerPort: 8080
      name: http
      protocol: TCP
    resources:
      limits:
        cpu: "1"
        memory: 5Gi
      requests:
        cpu: "1"
        memory: 2Gi
```