# Stage 7 — CTS Deployment, Signing Authorization, and Client Access-Boundary Addendum

**Review date:** 5 December 2026 (Asia/Jakarta)  
**Record type:** Additive source-observation and bounded-inference addendum  
**Research repository:** `akira01111/rayls-week1-private-evm-research`  
**Target branch:** `stage7-correction-integration-2026-12-04`

## 1. Direct answer

The inspected Rayls source implements **on-chain authorization for relayer signing addresses** through the `RELAYER` role in `RaylsAccessManager`. This is separate from **RPC caller authorization**.

CTS gRPC requires a client certificate signed by its configured CA and enforces TLS 1.3 or later. However, the inspected gRPC server construction does not install unary/stream interceptors or show a mapping from client-certificate identity to RPC-method permissions. The reviewed handlers do not show a per-method role check.

The deployment references describe a shared-CA model with separate leaf certificates for CTS, Private Relayer, and Public Relayer. A CLI-generated Compose configuration has a more specific weakness: the CA private key and workload private keys are created in a shared certificate volume mounted by multiple services without read-only mount flags. The same generator writes NATS configuration with `verify: false`, so that NATS configuration does not require client certificates.

These are source/configuration findings from separate repository snapshots. They do **not** establish that a production deployment is exposed or vulnerable. Production certificate inventory, deployed configuration, network ACLs, and deployed binary versions remain unverified.

## 2. Findings

### CTS-AUTH-001 — Signing-address authorization is checked on-chain

**Classification:** SOURCE_OBSERVATION  
**Source:** `raylsnetwork/rayls-sovereign-relayer@b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Primary files:** `cts/keymanager/signkeys.go`, `contractclient/accessmanager.go`, `cts/cmd/run/app.go`.

The `SignKeyManager` derives Ethereum addresses from the configured ECDSA private signing keys and polls `RaylsAccessManager` using `hasRoleByName("RELAYER", address)`. Startup waits for authorization of the enabled key sets:

- Private Hub keys, when Private Hub is enabled;
- Privacy Node keys;
- Private Chain keys, when the public-chain stack is enabled; and
- Public Chain keys, when the public-chain stack is enabled.

The source comment explicitly says DvP operator keys are not included in these authorization waits. This addendum does not infer that those keys are unauthorized; it records only that this particular wait sequence does not check them.

The CTS application runs this key manager before completing startup and populating the signing queues.

**Meaning:** this is on-chain authorization of the **signing addresses**. It controls whether those addresses have the `RELAYER` role on the relevant chain access manager.

**Boundary:** this is not authentication or authorization of the service that invokes a CTS gRPC method. It does not establish which workload can call `GetSignKeys`, `GetPaymentSpendKey`, or another CTS RPC.

### CTS-AUTH-002 — The inspected CTS gRPC server does not show per-client, per-method authorization

**Classification:** BOUNDED SOURCE_OBSERVATION  
**Source:** `raylsnetwork/rayls-sovereign-relayer@b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Primary files:** `cts/grpc/server.go`, `cts/grpc/keys_handler.go`, `cts/proto/keys.proto`.

The CTS gRPC server is created with TLS transport credentials and registers the Keys, Encrypt, and available TxOps services. The inspected `grpc.NewServer` call does not supply unary or stream interceptors. The reviewed key handlers do not show a check mapping a peer certificate identity to a role or allowed RPC methods.

The `GetSignKeys` handler accepts a caller-supplied `ServiceType`:
- `PUBLIC_RELAYER` selects Public Chain and Private Chain key sets.
- `PRIVATE_RELAYER` selects Private Hub, Private Hub DvP Operator, and Privacy Node key sets.

The handler serializes the selected ECDSA private keys into the response. A repository search at the pinned source revision found the proto, generated client/server bindings, and handler, but no first-party application call site for `GetSignKeys` in that repository.

The Public Relayer application registers only the Private Chain and Public Chain TxOps CTS clients. The Private Relayer application registers Keys, Encrypt, and its TxOps clients. This describes built-in client wiring; it is not a server-side permission boundary.

**Meaning:** the inspected source demonstrates mTLS transport authentication, but does not demonstrate that CTS enforces a role-based permission boundary between Public Relayer and Private Relayer RPC callers.

**Boundary:** do not claim that any mTLS client can reach CTS or obtain private keys. External network controls, gateways, certificate issuance restrictions, and deployed authorization layers were not examined.

### CTS-DEPLOY-001 — Deployment guidance exists beyond the relayer repository's local Compose

**Classification:** OFFICIAL_DOC_CLAIM + SOURCE_OBSERVATION  
**Sources:**
- `rayls-sovereign-docs@fb802b267a200771de61a89a3cebf14da708c6d8`
- `rayls-sovereign-cli@c356f9211b168c643d8f25d26df709af7dc4dd92`

The public deployment guide describes a greenfield, on-premise participant deployment containing a Privacy Node, Private Network Hub, CTS, Private Relayer, Public Relayer, NATS, PostgreSQL, and supporting services. It documents separate CTS and relayer containers, gRPC mTLS, KMS-backed at-rest encryption, secret-store handling, and internal chain RPC endpoints.

The CLI repository contains a separate Compose generator for a demo stack. It creates CTS (named `kos-<participant>`), private-relayer, and optional pubrelayer services. Its generated configuration is not the same file as `docker-compose.dev-local.yml` in the relayer repository.

The inspected recursive repository trees did not reveal Kubernetes manifests, Helm charts, Terraform modules, or NetworkPolicy files for these CTS/relayer deployments. This is a bounded result for the inspected repository snapshots, not a claim that Rayls has no such deployment assets elsewhere.

**Version boundary:** the documentation and CLI commits are dated August 2026, while the pinned relayer source commit is dated 15 October 2026. These are separate snapshots; they have not been proven to be one coherent release bundle. Do not use their differences alone to assert deployed production behavior.

### CTS-CERT-001 — Separate leaf certificates share a CA in the documented deployment model

**Classification:** OFFICIAL_DOC_CLAIM + SOURCE_OBSERVATION  
**Sources:** deployment security guide and relayer mTLS source.

The deployment guide documents one shared CA issuing separate certificates for the CTS gRPC server, NATS server, CTS-to-NATS client, Private Relayer, and Public Relayer. The relayer mTLS implementation configures CTS to require and verify client certificates against its configured CA and sets TLS 1.3 as the minimum version.

The leaf certificates are distinct; Private Relayer and Public Relayer do not use the same leaf certificate in the documented configuration. The trust anchor is shared.

**Meaning:** mTLS proves that a client presents a certificate trusted by the server's configured CA. The inspected CTS gRPC path does not then map the leaf identity to a specific set of RPC permissions.

### CTS-CERT-002 — CLI-generated Compose shares private certificate material across service mounts

**Classification:** SOURCE_OBSERVATION with a bounded configuration INFERENCE  
**Source:** `rayls-sovereign-cli@c356f9211b168c643d8f25d26df709af7dc4dd92`  
**Primary file:** `internal/docker/docker_config.go`.

The CLI's `certsInitScript` generates:
- `ca.key` and `ca.crt`;
- the CTS server key and certificate;
- the NATS server key and certificate;
- CTS, Private Relayer, Public Relayer, and Governance client keys and certificates.

It writes the material into the `rayls-certs` volume and applies mode `0600` to files ending in `.key`. The generated CTS, Private Relayer, Public Relayer, and NATS services mount this same named volume at `/certs`. The inspected mount declarations do not use a read-only suffix. The generated certificate script does not remove `ca.key` after creating the leaf certificates.

The CTS, Private Relayer, and Public Relayer production Dockerfiles in the inspected relayer source use `FROM scratch` and do not set a `USER`; the CLI-generated services also do not set a per-service user. Under Docker's default container-user behavior, these processes run as root unless overridden by runtime configuration.

**Bounded inference:** in this generated Compose configuration, a root process in any service mounting the shared volume could read private keys belonging to other services, including `ca.key`. File mode `0600` does not separate root processes that share the same mounted volume. A writable shared mount also means the file boundary is not read-only.

**Boundary:** this is a finding about the inspected CLI-generated demo Compose configuration. It is not proof that a production deployment uses this generator, volume layout, container user, or mount permissions. The deployment security guide separately recommends a secret store and read-only certificate mounts.

### CTS-NATS-001 — CLI-generated NATS configuration does not require client certificates

**Classification:** SOURCE_OBSERVATION  
**Source:** `rayls-sovereign-cli@c356f9211b168c643d8f25d26df709af7dc4dd92`  
**Primary file:** `internal/docker/docker_config.go`.

The CLI-generated NATS configuration includes a server certificate, key, and CA file, but sets:

```text
verify: false
```

The nearby source comment explains that clients must use TLS but are not rejected for lacking a client certificate. Therefore this generated NATS configuration encrypts/authenticates the server side of the TLS connection but does not enforce client-certificate verification.

This differs from the separate local relayer Compose NATS configuration and the deployment security guide, which specify `verify: true`.

**Boundary:** the `verify: false` result applies to the CLI-generated Compose configuration at the pinned CLI commit. It must not be generalized to every NATS deployment or production.

### CTS-NET-001 — Local/demo host ports are loopback-bound, but service-level network policy is not demonstrated

**Classification:** SOURCE_OBSERVATION + UNKNOWN  
**Sources:** relayer local Compose and CLI Compose generator.

The inspected Compose configurations map several host-facing CTS, relayer, NATS, and infrastructure ports to `127.0.0.1`. The generated CTS, relayer, and NATS services also join the Compose default network to communicate by service name.

Loopback host bindings limit access through those mapped host ports. They do not, by themselves, establish service-to-service isolation inside the Docker network. The inspected configurations do not show explicit per-service network policies or firewall rules restricting which containers can connect to CTS.

The deployment security guide recommends keeping chain RPC endpoints internal and restricting database access to required workloads. These are documented operational requirements, not evidence that a named deployment has applied them.

**Status:** production network ACLs, firewall rules, service-mesh policy, ingress configuration, and actual CTS reachability remain UNKNOWN.

## 3. Evidence classification summary

| Question | Finding | Classification | Current answer |
|---|---|---|---|
| Is signing authorized on-chain? | `RELAYER` role checked for enabled signing-address sets | SOURCE_OBSERVATION | Yes, for the key sets covered by the inspected wait sequence |
| Is that the same as CTS RPC authorization? | No certificate-to-role/method check visible in reviewed server path | BOUNDED SOURCE_OBSERVATION | Not demonstrated |
| Does CTS use mTLS? | Required/verified client cert and TLS 1.3 minimum | SOURCE_OBSERVATION | Yes, in inspected gRPC implementation |
| Are client leaf certificates identical? | Separate leaves under a documented shared CA | OFFICIAL_DOC_CLAIM + SOURCE_OBSERVATION | No; the CA trust anchor is shared |
| Does the CLI demo Compose isolate private certificate files? | Same writable volume mounted by multiple services | SOURCE_OBSERVATION + INFERENCE | No strong per-service file separation is demonstrated |
| Does CLI-generated NATS require client certificates? | `verify: false` | SOURCE_OBSERVATION | No, not in that generated configuration |
| Are production network ACLs verified? | No deployed rules or runtime tests inspected | UNKNOWN | Not established |

## 4. What must not be claimed

The inspected evidence does **not** support claims that:
- any external or unauthenticated party can reach CTS;
- Public Relayer has successfully called `GetSignKeys`;
- signing-address authorization grants or denies CTS RPC access;
- the CLI-generated shared certificate volume is used in production;
- production NATS runs with `verify: false`;
- production has no firewall, service mesh, gateway, network ACL, or additional authorization control; or
- a production key or certificate has been compromised.

The prior CTS key-material addendum already records the Payment Spend Secret Key response, `GetSignKeys` response, decrypt response, and other cryptographic outputs. This addendum adds the distinction between on-chain signing authorization and RPC caller authorization, plus the deployment/certificate/network findings above; it does not replace the prior addendum.

## 5. Source provenance

### Relayer source — pinned commit `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`

- [`cts/keymanager/signkeys.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/keymanager/signkeys.go)
- [`contractclient/accessmanager.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/contractclient/accessmanager.go)
- [`cts/cmd/run/app.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/cmd/run/app.go)
- [`cts/grpc/server.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/grpc/server.go)
- [`cts/grpc/keys_handler.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/grpc/keys_handler.go)
- [`mtls/mtls.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/mtls/mtls.go)
- [`public-relayer/app/cts.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/public-relayer/app/cts.go)
- [`private-relayer/source/app/cts.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/private-relayer/source/app/cts.go)

### Deployment documentation — pinned commit `fb802b267a200771de61a89a3cebf14da708c6d8`

- [Deployment overview](https://github.com/raylsnetwork/rayls-sovereign-docs/blob/fb802b267a200771de61a89a3cebf14da708c6d8/docs/deploy/network/index.md)
- [Configuration](https://github.com/raylsnetwork/rayls-sovereign-docs/blob/fb802b267a200771de61a89a3cebf14da708c6d8/docs/deploy/network/configuration.md)
- [Security](https://github.com/raylsnetwork/rayls-sovereign-docs/blob/fb802b267a200771de61a89a3cebf14da708c6d8/docs/deploy/network/security.md)
- [Smart-contract deployment](https://github.com/raylsnetwork/rayls-sovereign-docs/blob/fb802b267a200771de61a89a3cebf14da708c6d8/docs/deploy/network/smart-contracts.md)

### CLI Compose generator — pinned commit `c356f9211b168c643d8f25d26df709af7dc4dd92`

- [`internal/docker/docker_config.go`](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/docker/docker_config.go)
- [`internal/docker/sources.go`](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/internal/docker/sources.go)
- [CLI local development mode](https://github.com/raylsnetwork/rayls-sovereign-cli/blob/c356f9211b168c643d8f25d26df709af7dc4dd92/DEV_MODE.md)

## 6. Review limits and Stage disposition

This was a read-only source/configuration review. No container was started; no live RPC endpoint was called; no production environment, secret store, certificate inventory, process memory, firewall, service mesh, or deployed workload was inspected. No private key, certificate private key, token, or secret value was read.

This addendum is separate from the central claim ledger, access-visibility matrix, source register, and checksum manifest. It does not alter those files or promote a production claim.

**Stage 7 remains OPEN. Stage 8 remains HELD.**

---

**Conclusion:** Rayls' inspected code checks signing-address permissions on-chain through the `RELAYER` role. That mechanism does not authorize CTS RPC callers. CTS gRPC uses mTLS, but the inspected server does not demonstrate per-client, per-method authorization. The CLI-generated Compose configuration also shows a shared writable certificate volume and NATS `verify: false`; both are bounded demo-configuration findings, not proof of production exposure. Production identity controls and network restrictions remain UNKNOWN.
