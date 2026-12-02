# Upgrade from strimzi-1.0.1-kafka-4.2.0-trifork-2.1.1 to strimzi-1.0.1-kafka-4.2.0-trifork-2.2.0

Only the Trifork image moves. The authorizer now writes every authorization decision to Kafka's audit logger. Strimzi 1.0.1 and Kafka 4.2.0 are unchanged, so this is a straight rolling restart: no operator, CRD or metadata version change.

## Reason for upgrade

Audit logging: who was allowed or denied what, in the same format as Kafka's own `StandardAuthorizer`.

Starting state should be:

- Strimzi Cluster Operator on 1.0.1.
- Kafka brokers running healthy on `ghcr.io/trifork/cheetah-infrastructure-utils-kafka:strimzi-1.0.1-kafka-4.2.0-trifork-2.1.1`, Kafka 4.2.0, `metadataVersion: "4.2-IV1"`.
- Every Kafka CR reports `Ready=True`.

## Steps for upgrading Strimzi Kafka

**Prerequisite - audit log appender and level.** The audit lines go to Kafka's logger `kafka.authorizer.logger`, so you only see them where you have an appender and a level for it. Allowed requests are logged at DEBUG, denied requests at INFO, and checks Kafka did not ask for explicitly at TRACE. At INFO you therefore see denials only.

Example - a rolling file (100MB, 9 backups) with DEBUG, in Log4j2 syntax. `logger.authorizer` is Strimzi's predefined logger for `kafka.authorizer.logger`; `appenderRef.console.ref` points it to the file instead of the console. The `/mnt/logs` path must be a writable volume mounted into the Kafka container.

```yaml
spec:
  kafka:
    logging:
      type: inline
      loggers:
        appender.audit.type: RollingFile
        appender.audit.name: AuditAppender
        appender.audit.fileName: /mnt/logs/kafka-authorizer.log
        appender.audit.filePattern: /mnt/logs/kafka-authorizer.log.%i
        appender.audit.layout.type: PatternLayout
        appender.audit.layout.pattern: "[%d] %p %m (%c)%n"
        appender.audit.policies.type: Policies
        appender.audit.policies.size.type: SizeBasedTriggeringPolicy
        appender.audit.policies.size.size: 100MB
        appender.audit.strategy.type: DefaultRolloverStrategy
        appender.audit.strategy.max: "9"
        logger.authorizer.level: DEBUG
        logger.authorizer.appenderRef.console.ref: AuditAppender
```

**Prerequisite - removed plugin log lines.** The plugin's own debug lines `Action was Denied` and `Granting access to superuser <name>` no longer exist; the audit lines replace them. Update any alert or dashboard that matches that text.

1. **Bump the image.** On the Kafka CR change only `image`. `version` and `metadataVersion` stay as they are.

   ```yaml
   spec:
     kafka:
       image: ghcr.io/trifork/cheetah-infrastructure-utils-kafka:strimzi-1.0.1-kafka-4.2.0-trifork-2.2.0
   ```

2. **Watch the roll and verify.** All pods Running, `Ready=True`, `observedGeneration == generation`. No metadata or CRD change is involved, so reverting the image tag is the way back.

3. **Verify the audit log.** Produce or consume something and look for lines like:

   ```text
   [2026-12-02 14:55:12,622] DEBUG Principal = User:<id> is Allowed operation = WRITE from host = 10.100.5.152 on resource = Topic:LITERAL:<topic> for request = Produce with resourceRefCount = 1 based on rule JwtClaims (kafka.authorizer.logger)
   ```

## Notes for upgrading

**Same lines as Kafka.** Level and text are identical to what Kafka's `StandardAuthorizer` writes, except the text after `based on rule`: `SuperUser`, `JwtClaims`, `DefaultDeny` or `NoClaim` (the JWT does not have the configured claim). The principal is shown as type and name only. A unit test compares the plugin with `StandardAuthorizer` whenever the image is built.

**Denied idempotent producers are only visible at TRACE.** As in Kafka, a producer that is denied `IDEMPOTENT_WRITE` on the cluster is not logged at INFO. The client gets a `ClusterAuthorizationException`.

**Log volume at DEBUG.** Every allowed request is logged, including inter-broker traffic. On our dev cluster that was about 19 lines per second. Use INFO to log denials only.

## Tests performed by Trifork

### Documentation

- Review Kafka 4.2.0's audit logging source (`StandardAuthorizerData`, the default `Authorizer#authorizeByResourceType` and the `InitProducerId` handling in `KafkaApis`) and align the plugin with it.

### Local test

- Unit tests pass.
- New black-box unit test: Kafka's `StandardAuthorizer` and the plugin handle the same requests, and every audit line and decision is compared (48 comparisons). It fails when the plugin's logging is deliberately broken.
- Upload the image to the container registry, pull it and verify its version label and contents.
- Development infrastructure run with the image: `kafka-setup` over OAuth, `tests/kafka.sh` and no broker errors. Audit lines checked for an allowed write, a denied write and a denied idempotent producer.

### Cluster test

- Roll the image through GitOps on the dev cluster. Final state verified: Kafka CR `Ready=True`, `observedGeneration == generation`, all pods Running on the new image without restarts, no errors in broker, controller and operator logs apart from transient leader-change messages.
- Verify the audit lines in the collector output: allowed `Produce`, `Fetch` and `OffsetCommit` via `JwtClaims` and inter-broker `SuperUser` lines, all in the expected format. A producer job's writes were matched to its pod.
