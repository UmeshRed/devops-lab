# Troubleshooting: Monitoring

This section teaches troubleshooting for Monitoring. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `curl -I http://127.0.0.1:8080/health`; expected: sends a local HTTP HEAD request where a service exposes that health path.
4. Check likely causes: Check target discovery, scrape/export errors, timestamp freshness, filters, permissions, and label cardinality.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
