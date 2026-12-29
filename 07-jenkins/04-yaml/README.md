# YAML: Jenkins

Jenkins Pipeline uses Groovy syntax, not YAML. YAML can describe supporting infrastructure around a Jenkins controller. This Kubernetes Service example gives in-cluster clients a stable name when matching Jenkins Pods listen on port 8080:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: jenkins
  labels:
    app: jenkins
spec:
  selector:
    app: jenkins
  ports:
    - name: http
      port: 8080
      targetPort: 8080
```

The selector must match the controller Pods' labels. `port` is the Service port; `targetPort` is the port on the selected Pod. This manifest does not create Jenkins or expose it outside the cluster. Confirm the actual controller port before applying it.
