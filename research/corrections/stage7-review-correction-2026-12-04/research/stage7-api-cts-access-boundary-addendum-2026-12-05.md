# Stage 7 — Governance API and CTS Access-Boundary Addendum

**Review date:** 5 December 2026 (Asia/Jakarta)  
**Repository:** `akira01111/rayls-week1-private-evm-research`  
**Target branch:** `stage7-correction-integration-2026-12-04`  
**Record type:** Additive source-observation addendum  
**Reviewed Rayls source revisions:**
- `raylsnetwork/rayls-sovereign-pnh-governance` — `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3`
- `raylsnetwork/rayls-sovereign-relayer` — `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`

## 1. Purpose and disposition

This addendum records a read-only follow-up review of the Governance Audit API and CTS HTTP/gRPC access boundaries. It supplements the existing Stage 7 architecture/access-boundary review and correction pack. It does not replace or edit the seven previously integrated Stage 7 artefacts.

The findings below are classified as source observations about the exact public repository revisions listed above. Where an access consequence is inferred from route registration, service registration, and handler behavior, it is identified as an inference and the conditions are stated.

**No deployment-level exposure is established by this addendum.** No named Rayls deployment, ingress controller, reverse proxy, service mesh, firewall policy, certificate issuance policy, deployed CA bundle, production service identity, or live RPC endpoint was inspected. No RPC was called, no key material or customer payload was obtained, and no tests were executed.

**Stage disposition is unchanged:** Stage 7 remains OPEN pending user review and sign-off; Stage 8 remains HELD. Existing claims ST7-R15, ST7-R16 and ST7-R17 retain their current statuses. In particular, ST7-R17 remains UNKNOWN for deployment-specific key custody, process isolation, network/API ACLs, and access to governance services or decrypted data.

## 2. Findings

### AD-API-001 — Governance Audit API routes do not receive the application's JWT middleware

**Classification:** SOURCE_OBSERVATION  
**Pinned repository:** `raylsnetwork/rayls-sovereign-pnh-governance`  
**Commit:** `2f2bf83ab08805e42c7d4f0f60cbb232572c6ac3`  
**Primary file:** `cmd/api/app/app.go`  
**Supporting files:** `cmd/api/middleware/require_auth.go`; transaction, participant and token handlers.

In the inspected router setup, the following route groups are registered directly on the Gin router without the `RequireAuth` middleware argument:

- `GET /audit/transactions` and its message-ID, Enygma-batch, regular-batch, DvP transaction and DvP swap lookups;
- `GET /audit/participants` and `GET /audit/participants/:chainId`;
- `GET /audit/tokens` and `GET /audit/tokens/:resourceId`;
- `GET /audit/header-proofs`;
- `GET /flagged`.

The same `app.go` applies `middleware.RequireAuth(authService)` to a separate set of routes: `/resources/:chainid/*resourceid`, `/resource_info_all_chains/:resourceid`, `/resource_info_list_chains`, `/participant_info/:chainId`, and `/token_status/:resourceid`.

The inspected `RequireAuth` middleware reads the `Authorization` cookie and validates its JWT. The relevant distinction is therefore not that the code lacks JWT authentication entirely; it is that this middleware is attached to selected routes and is not attached to the audit routes listed above in the inspected router registration.

The transaction response shape is also relevant to the access-boundary review. `dto/transaction_detail.go` defines fields including source and destination addresses, amount, source/destination chain IDs, resource ID, message type, transaction hashes, timestamps and an optional `payload`. `cmd/api/core/transaction_mapper.go` maps the domain transaction's `Payload` into that response field. The handlers return service results as JSON. Participant and token audit handlers similarly return participant records and token response fields.

**What this establishes:** in the inspected application router, the listed audit endpoints are not protected by the application's `RequireAuth` JWT middleware. Their handler/DTO implementation can return the fields declared by the response types when corresponding records are returned by the service.

**What this does not establish:** it does not prove that the API is reachable from the public internet, that an unauthenticated request succeeds against a deployed instance, or that the `payload` field contains plaintext private transaction content in a particular deployment. Network ACLs, reverse-proxy authentication, gateway policy, ingress rules, service-mesh policy, database contents, and live response behavior remain uninspected.

**Follow-up needed:** obtain the approved deployment's API ingress and proxy policy; confirm whether authentication is enforced upstream; then, under an authorized test scope, verify which audit routes can be reached without an application JWT and classify the actual returned fields. Do not use production customer records for this check.

### AD-CTS-001 — CTS gRPC server configures mTLS transport but no per-RPC authorization is visible in the reviewed registration path

**Classification:** SOURCE_OBSERVATION, with a conditional access inference  
**Pinned repository:** `raylsnetwork/rayls-sovereign-relayer`  
**Commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Primary files:** `cts/grpc/server.go`, `mtls/mtls.go`  
**Supporting files:** `cts/grpc/keys_handler.go`, `cts/grpc/encrypt_handler.go`, `cts/proto/keys.proto`, `cts/proto/encrypt.proto`, `cts/service/keys.go`.

The CTS gRPC server creates its listener with `net.Listen("tcp", addr)`, loads the mTLS server configuration, and constructs the server with:

```go
grpc.NewServer(grpc.Creds(credentials.NewTLS(tlsConf)))
```

It then registers the Encrypt and Keys services and the configured TxOps services. No unary or stream interceptor is supplied in this server-construction call. In the reviewed Keys and Encrypt handlers, methods perform request-parameter checks and call their service methods; the inspected handlers do not show a per-method check of the client's certificate identity or a role/permission decision.

The absence is bounded to the reviewed server registration and handler paths. It is not a claim that every possible network or deployment layer lacks an authorization control.

#### Sensitive RPC response capabilities in the inspected source

The registered Keys service includes these methods:

- `GetSignKeys`: the handler selects public-relayer or private-relayer key sets and serializes the resulting ECDSA private keys into response strings. The service retrieves encrypted key records and decrypts them through the configured encryptor before returning the key structures.
- `GetPaymentSpendKey`: the handler returns both `SecretKey` and `PublicKey` in the RPC response.
- `GenerateKeyAgreement`: the handler returns `ciphertext`, `sharedSecret` and `digest`.
- `GenerateEnygmaSharedSecrets`: the handler returns generated secret, hash-secret and message-tag arrays.
- `RecoverViewSalt`: the handler returns the recovered salt.

The Encrypt service includes decryption RPCs such as `Decrypt`, `DecryptWithoutFP`, `DecryptWithoutFPWithSS` and `DecryptEnygmaTransferBatch`. When the service reports successful decryption, the handlers put the plaintext into the response.

The RPC schemas explicitly define the returned fields, including `PaymentSpendKeyResponse.secretKey`, `GenerateKeyAgreementResponse.sharedSecret`, `DecryptResponse.plaintext` and `DecryptEnygmaTransferBatchResponse.plaintext`.

**Conditional inference:** a client that can reach the CTS gRPC listener and complete the configured mTLS handshake can invoke the registered RPC methods at the transport layer. Since the reviewed registration path does not add per-RPC interceptors and the inspected handlers do not check client identity/roles, the reviewed code does not demonstrate a method-level authorization distinction between different trusted client certificates. This inference does not establish that an untrusted party has a valid certificate, can reach the listener, or has called any sensitive method.

**What remains unknown:** actual CA certificate contents and issuance controls; which workloads hold client private keys; certificate revocation/rotation practices; network reachability of the gRPC port; upstream identity authorization; any deployment-specific wrapper not represented in these source files; and whether the deployed binary matches this source revision.

**Follow-up needed:** obtain a sanitized certificate-issuance and workload-identity map, the CTS gRPC network policy, and any service-mesh or proxy authorization configuration. Establish which client identities are allowed to call each Keys/Encrypt/TxOps method. Verify method-level denials using non-production credentials and synthetic keys in an approved environment.

### AD-CTS-002 — mTLS trusts client certificates through a configured CA; the reviewed implementation does not map certificate identity to RPC roles

**Classification:** SOURCE_OBSERVATION  
**Pinned repository:** `raylsnetwork/rayls-sovereign-relayer`  
**Commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Files:** `mtls/mtls.go`; `mtls/mtls_test.go`.

The server TLS configuration loads the supplied CA into a certificate pool, sets `ClientAuth: tls.RequireAndVerifyClientCert`, and sets the minimum TLS version to TLS 1.3. The package comment states that the relayers, CTS and NATS use mutual TLS and that all peers trust the same CA. This is a statement in the inspected source comment; it is not a verification of the certificate files or trust configuration deployed by any operator.

The mTLS test source creates a test CA, starts a local gRPC health server, verifies that a client certificate signed by the trusted test CA can connect, and verifies that a certificate signed by a foreign CA is rejected. The test does not call the CTS Keys or Encrypt RPC methods and does not test per-method authorization or role separation. **The test source was inspected but not executed during this review.**

**What this establishes:** the source implements client-certificate verification against a configured CA for the CTS gRPC server and has a test designed to verify trusted-versus-foreign CA handshake behavior.

**What this does not establish:** it does not establish that two certificates signed by the trusted CA receive different RPC permissions, nor that all certificates in a deployed CA bundle are narrowly scoped to specific workloads. The inspected implementation does not show certificate subject/SAN identity mapped to RPC authorization roles.

**Follow-up needed:** inspect the actual deployed CA chain and issuance policy in sanitized form; identify certificate subjects/SANs and owning workloads without disclosing private keys; verify whether distinct client certificates are granted different method-level permissions.

### AD-CTS-003 — CTS HTTP bootstrap endpoints have no authentication in the inspected handler; only public signing addresses are returned

**Classification:** SOURCE_OBSERVATION  
**Pinned repository:** `raylsnetwork/rayls-sovereign-relayer`  
**Commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Files:** `cts/http/server.go`, `cts/cmd/run/app.go`.

The CTS HTTP server registers `GET /health`, `GET /ready` and `GET /public/addresses` directly on a standard HTTP mux. No authentication middleware or TLS configuration is added in the inspected `cts/http/server.go` implementation. The `/public/addresses` handler returns public signing addresses for the public or private relayer service selection; it does not return the corresponding private signing keys.

The startup code starts this HTTP server early. Its comment explains the bootstrap dependency: the contracts deployment service polls `/public/addresses` to learn which addresses to authorize, so this endpoint must be available before on-chain authorization is complete.

**What this establishes:** these HTTP handlers do not themselves enforce authentication in the inspected source, and the address endpoint is designed to return public address data for bootstrap.

**What this does not establish:** it does not establish that the HTTP port is reachable outside an intended internal network, or that no ingress layer terminates TLS or applies network restrictions. The HTTP server's lack of TLS in this file is not proof that the deployed external connection is plaintext end-to-end.

**Follow-up needed:** confirm the intended network exposure for the HTTP port and whether an ingress or service mesh limits access to the deployment/bootstrap components that require it. Keep the public-address bootstrap path distinct from the sensitive Keys/Encrypt gRPC capabilities.

### AD-CTS-004 — CTS HTTP and gRPC listeners are configured with an unspecified host address

**Classification:** SOURCE_OBSERVATION  
**Pinned repository:** `raylsnetwork/rayls-sovereign-relayer`  
**Commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Files:** `cts/cmd/run/app.go`, `cts/grpc/server.go`, `cts/http/server.go`.

The CTS startup code constructs the listener addresses as `":" + conf.HTTPPort` and `":" + conf.GRPCPort`. The gRPC and HTTP server constructors pass those addresses to `net.Listen("tcp", addr)`. With an unspecified host component, the process requests a listener on the available interfaces for that port.

**What this establishes:** the inspected startup code does not bind either listener to an explicit loopback or single-interface address.

**What this does not establish:** it does not establish internet exposure or even reachability from another workload. Host networking, container networking, Kubernetes Services, firewall rules, security groups, ingress rules and service-mesh policies were not inspected.

**Follow-up needed:** inspect the deployment manifests and effective network policy for the HTTP and gRPC ports; record which workloads can connect to each listener.

## 3. Cross-finding interpretation and relationship to existing Stage 7 claims

These observations refine the deployment questions already recorded in ST7-R17:

- The Governance Audit API source contains unauthenticated-at-router-layer audit routes whose response structures include transaction and participant information.
- The CTS gRPC source provides sensitive key and decryption operations behind mTLS transport, but the reviewed server/handler path does not show per-RPC authorization by client identity.
- The CTS HTTP bootstrap address endpoint is unauthenticated in the handler source but returns public signing addresses; it should not be conflated with the more sensitive gRPC methods.
- Both CTS listeners are configured without an explicit bind host. Actual reachability remains a deployment/network question.

These observations **do not contradict** the architecture-level proposition in ST7-R15 about an individual Hub validator not obtaining decryption capability merely from consensus participation. They also do not prove that validators can access CTS or governance APIs. They identify concrete service-level boundaries that must be checked before ST7-R17 can be resolved for a named deployment.

No new status is assigned to ST7-R15, ST7-R16 or ST7-R17. No claim is promoted to runtime-verified. This addendum is not a penetration test, cryptographic audit, production configuration review or proof of exploitation.

## 4. Source provenance

All source contents were fetched read-only from the immutable commits stated below. Blob SHA values identify the exact Git blobs inspected.

### Governance repository

| Path | Blob SHA |
|---|---|
| `cmd/api/app/app.go` | `79e2688c802c530cfc78eaeea0ad15d52907a483` |
| `cmd/api/middleware/require_auth.go` | `274d26d06d9ca2249766b55e985b81bafe7b8e59` |
| `cmd/api/adapters/handlers/transaction_handler.go` | `d25108d1d0a696ebe987b46a1ea46ea2721f1412` |
| `cmd/api/adapters/handlers/participant_handler.go` | `3006c877add243d3a20c64a117d339af392b4b48` |
| `cmd/api/adapters/handlers/token_handler.go` | `a48d03c01b440122ec1b8aba18a51c6a953f860a` |
| `cmd/api/core/transaction_mapper.go` | `49e117ae1685aeebda881275ff87b61053333f51` |
| `dto/transaction_detail.go` | `6ba80737769e5b262c322810a1380eab027de159` |
| `cmd/api/core/auth_service.go` | `fde45342fbe23a5dda1aba28a6faef26d46629a` |

### Relayer repository

| Path | Blob SHA |
|---|---|
| `cts/grpc/server.go` | `65d9b890ac04f037b6ac7a34ec7caa13c6532ecc` |
| `mtls/mtls.go` | `984f19d7d388f410bfb3c336f1e7e229d2fa9983` |
| `mtls/mtls_test.go` | `25e3c8d54e278a7b800a6c5226c6ab19f34e7872` |
| `cts/grpc/keys_handler.go` | `0d8e284708237484364378a42634c783e7b5e222` |
| `cts/grpc/encrypt_handler.go` | `32fa22eb8814ce668e96f8f27b3d0831c93b774a` |
| `cts/proto/keys.proto` | `22aa1d2c50cbfa00dd1267333b9e45f0b0986225` |
| `cts/proto/encrypt.proto` | `edfe9fd90afe80b9f09d6e51de63d9d256a174e6` |
| `cts/http/server.go` | `fddd479f4bc488dd542097bfefaa8a2391db1b06` |
| `cts/cmd/run/app.go` | `431c9884714f9894b361d48958af7aff25bf4969` |
| `cts/service/keys.go` | `26ecc27c40db5742c8e2d15e8782267707e680a8` |
| `private-relayer/cmd/run/run.go` | `03fa7c7a8f3a0d06097f0ddae084f98b984051ef` |

## 5. Review method and validation boundaries

- Retrieved source files from the exact pinned commits above.
- Inspected route registration, middleware attachment, handler response construction, DTO fields, gRPC service registration, TLS configuration, mTLS test source, HTTP mux registration, and CTS listener address construction.
- Performed read-only repository/source inspection only.
- Did not execute the Go test suite, compile or run the services, call a live API, perform port scanning, access a deployed environment, inspect secrets, or submit transactions.
- Did not change any Rayls upstream repository or deployment.
- The addendum has not been merged into the central Stage 7 claim ledger, access-visibility matrix, source register or correction manifest. The findings remain separately documented here to preserve the exact scope of the seven-file Stage 7 correction integration.

## 6. Recommended evidence request for Rayls

For an authorized, non-secret-bearing response, request:

1. Whether every Governance Audit API route listed in AD-API-001 is intended to be protected by an upstream authentication layer, and the sanitized ingress/proxy policy that enforces it.
2. The CTS client identity inventory: which workloads receive certificates signed by the CA trusted by CTS, how certificates are scoped/rotated/revoked, and which identities are authorized for each Keys, Encrypt and TxOps RPC method.
3. Whether CTS applies method-level authorization outside the reviewed server/handler source path; if so, identify the exact component, source revision and policy mapping.
4. The deployed network policy for CTS HTTP and gRPC ports, including which workloads can connect to each listener.
5. Confirmation that private signing keys, PaymentSpendKey secret material, shared secrets, recovered view salts and decryption plaintext are not returned to caller classes outside their intended service boundary.

Do not request private keys, CA private keys, live customer payloads, credentials, or unredacted production configuration.

---

**Conclusion:** the reviewed code demonstrates that transport-level mTLS is present on CTS gRPC, while per-RPC authorization is not visible in the reviewed registration/handler path; separately, the Governance Audit API's audit routes do not receive the application's JWT middleware in the inspected router. Both findings warrant deployment-boundary verification. Neither is evidence of public internet exposure, unauthorized access, or compromise.
