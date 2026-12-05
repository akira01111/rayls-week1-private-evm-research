# Stage 7 — CTS Key Material and RPC Access-Boundary Addendum

**Review date:** 5 December 2026 (Asia/Jakarta)  
**Record type:** Additive source-observation addendum  
**Research repository:** `akira01111/rayls-week1-private-evm-research`  
**Target branch:** `stage7-correction-integration-2026-12-04`  
**Source repository:** `raylsnetwork/rayls-sovereign-relayer`  
**Pinned source commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`

## 1. Purpose and disposition

This addendum records a read-only review of the CTS gRPC key and encryption services, their transport security configuration, and the Private Relayer's CTS client integration.

The findings concern **what the inspected source code returns or configures**. They do not, by themselves, establish that an unauthorized party can reach CTS, obtain a valid client certificate, invoke a sensitive RPC, or access production key material.

This addendum is separate from the seven Stage 7 correction artefacts and the previously added Governance configuration-boundary addendum. It does not replace or modify the central claim ledger, access-visibility matrix, source register, or checksum manifest.

**Stage disposition is unchanged:** Stage 7 remains OPEN and Stage 8 remains HELD. No existing Stage 7 claim is promoted or downgraded by this addendum.

## 2. Findings

### CTS-KEY-001 — GetPaymentSpendKey returns decrypted Payment Spend Secret Key bytes to the gRPC caller

**Classification:** SOURCE_OBSERVATION  
**Pinned source commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Primary files:** `cts/service/keys.go`, `cts/grpc/keys_handler.go`  
**Supporting files:** `cts/repository/payment_spend_keys.go` (repository implementation path to be rechecked if a later review needs exact storage-layer line references), `private-relayer/source/app/cts.go`, `private-relayer/cmd/run/run.go`, `dvp/service/proof.go`, `dvp/service/consolidation.go`, `enygma/service/proof.go`.

The CTS repository path stores the Payment Spend secret in encrypted form. The CTS key service retrieves the encrypted record and uses its configured encryptor to decrypt it. The gRPC `GetPaymentSpendKey` handler then populates the response's `SecretKey` field from the returned secret key bytes and the `PublicKey` field from the public key bytes.

The Private Relayer wires a CTS KeysService client and contains DVP/Enygma code paths that call `GetPaymentSpendKey`. Its CTS client connection is configured with TLS credentials loaded using the CTS client mTLS configuration.

**What this establishes:**
- The inspected CTS source decrypts the stored Payment Spend secret before constructing the RPC response.
- The `GetPaymentSpendKey` RPC response contains the Payment Spend secret key bytes as well as the public key bytes.
- The inspected Private Relayer source contains internal call paths for this RPC.

**What this does not establish:**
- It does not establish that the RPC is exposed to arbitrary or unauthenticated network clients.
- It does not establish that a caller outside the intended Private Relayer workload can obtain a valid client certificate or invoke the method.
- It does not establish compromise, misuse, or production exposure. Returning key material to an authorized service can be an intentional application design.

### CTS-KEY-002 — GetSignKeys serializes ECDSA private signing-key material into its RPC response

**Classification:** SOURCE_OBSERVATION  
**Pinned source commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Primary files:** `cts/grpc/keys_handler.go`, CTS key-service implementation used by that handler.

The `GetSignKeys` handler selects a key set based on the request's `ServiceType`:
- The `PUBLIC_RELAYER` branch assembles Public Chain and Private Chain key sets.
- The `PRIVATE_RELAYER` branch assembles Private Hub, Private Hub DVP Operator, and Private Node key sets.

The handler passes the selected ECDSA private keys to `marshalECDSAKeys`. That helper converts the ECDSA private-key values using `crypto.FromECDSA` and hex-encodes the resulting bytes for the RPC response.

The source search performed in the pinned repository found the RPC definition, generated bindings, and handler, but no first-party application call site for `GetSignKeys` in the inspected repository.

**What this establishes:** the inspected handler is capable of placing the selected ECDSA private signing-key material in a `GetSignKeys` response to a caller that reaches and successfully invokes the RPC.

**What this does not establish:** it does not establish that the Private Relayer calls this method, that any external caller can reach it, or that a caller lacking the required transport trust can invoke it. The request's `ServiceType` is a caller-supplied selector; it is not, by itself, proof of caller identity or role authorization.

### CTS-RPC-001 — CTS gRPC transport requires a client certificate validated against the configured CA and enforces TLS 1.3

**Classification:** SOURCE_OBSERVATION  
**Pinned source commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Primary files:** `cts/grpc/server.go`, `mtls/mtls.go`, `private-relayer/cmd/run/run.go`.

The CTS gRPC server loads its server TLS configuration and creates the gRPC server with TLS transport credentials. The inspected server TLS configuration:
- loads the server certificate;
- loads the configured client CA certificate pool;
- sets `ClientAuth: tls.RequireAndVerifyClientCert`; and
- sets `MinVersion: tls.VersionTLS13`.

The Private Relayer loads its CTS client TLS configuration and uses TLS transport credentials when creating the CTS gRPC client connection.

The mTLS package comment describes a shared-CA trust model in which peers trust certificates issued under the same CA. This is a source-code comment describing the intended model; the actual deployed CA contents and certificate inventory were not inspected.

**What this establishes:** the inspected CTS transport configuration requires a client certificate validated against the configured CA and uses TLS 1.3 or later. The inspected Private Relayer client is configured to use TLS credentials for CTS.

**What this does not establish:** it does not establish which workloads possess certificates trusted by a deployed CTS instance, how certificates are issued or scoped, or which network paths can reach the service.

### CTS-RPC-002 — The inspected gRPC server construction does not configure unary or stream interceptors

**Classification:** BOUNDED SOURCE_OBSERVATION  
**Pinned source commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Primary file:** `cts/grpc/server.go`.

In the inspected `grpc.NewServer` construction path, the server is created with TLS transport credentials and service registrations. No unary or stream interceptor is supplied in that construction call.

The reviewed key and encryption handler paths did not show a peer-certificate identity-to-role authorization check within the handler methods. For `GetSignKeys`, the request's `ServiceType` chooses the key category returned; it does not authenticate the caller.

**What this establishes:** the reviewed server construction path does not visibly install gRPC unary/stream interceptors, and the reviewed handler code does not show an explicit certificate identity-to-role check in those methods.

**Boundary:** this is not proof that no authorization control exists anywhere in a deployment. External gateways, service meshes, network policies, deployment wrappers, certificate issuance controls, or code outside the inspected server/handler path were not assessed. The finding must not be rewritten as “any mTLS client can access every RPC” without deployment and full call-path evidence.

### CTS-ENC-001 — Reviewed CTS decrypt RPC handlers return plaintext bytes in their responses

**Classification:** SOURCE_OBSERVATION  
**Pinned source commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Primary file:** `cts/grpc/encrypt_handler.go`.

The inspected decrypt handler methods populate response `Plaintext` fields with the plaintext bytes returned by the CTS decryption service when the operation succeeds.

**What this establishes:** for the reviewed decrypt RPC methods, plaintext is returned to the RPC caller as response data after successful decryption.

**What this does not establish:** it does not establish that an unauthorized caller can invoke those methods, that plaintext is exposed outside the intended caller, or that any production request was decrypted or accessed during this review.

### CTS-KEY-003 — Other CTS RPCs return sensitive cryptographic outputs, distinct from the Rayls View operator secret key

**Classification:** SOURCE_OBSERVATION  
**Pinned source commit:** `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`  
**Primary files:** `cts/grpc/keys_handler.go`, related CTS key handlers and service methods.

The reviewed source includes RPC responses carrying cryptographic output values, including:
- key-agreement output fields such as ciphertext, shared secret, and digest;
- Enygma shared-secret generation output fields such as secrets, secret hashes, and message tags; and
- a recovered view-salt value from the relevant recovery path.

The reviewed `RecoverViewSalt` service comment states that the Rayls View secret key itself does not leave the CTS process; the RPC returns the recovered salt. This statement is specific to that Rayls View key-recovery path.

**Important distinction:** the Rayls View operator secret key, Payment Spend Secret Key, ECDSA private signing keys, key-agreement shared secrets, and recovered view salt are different key/material categories. A source statement that the Rayls View secret key does not leave CTS must not be generalized to mean that no other secret or cryptographic output is returned by CTS RPCs.

**What this does not establish:** it does not establish that all returned values are exposed to untrusted callers, nor does it establish an authorization bypass.

## 3. Cross-finding interpretation

The inspected source shows that CTS is a cryptographic service boundary, not simply a store that never returns secret-derived material.

The source-observed design includes:
1. encrypted-at-rest Payment Spend key material that CTS decrypts and returns through `GetPaymentSpendKey`;
2. ECDSA private signing-key material serialized in the `GetSignKeys` response;
3. plaintext returned by reviewed decrypt RPCs after successful decryption; and
4. other cryptographic outputs returned by dedicated key-agreement, Enygma, and view-salt RPCs.

The transport boundary is mTLS with client-certificate verification against a configured CA and TLS 1.3 minimum. That transport protection does not, by itself, prove per-method authorization or role separation. Conversely, the absence of an interceptor in the reviewed server construction does not prove that untrusted external clients can reach or invoke the service.

The Private Relayer's use of `GetPaymentSpendKey` is evidence of an internal application integration. It is not, by itself, evidence of a vulnerability. No first-party `GetSignKeys` caller was identified in the inspected repository search.

## 4. Unresolved deployment and runtime questions

The following remain UNKNOWN based on this source review:
- which deployed workloads hold client certificates trusted by CTS;
- how the deployed CA is controlled, which identities it issues, and whether certificates have workload-specific scopes;
- whether network policies, firewalls, gateways, or service-mesh rules restrict CTS reachability;
- whether the deployed CTS binary matches the pinned source revision;
- whether any deployment-specific RPC authorization layer exists outside the inspected server and handler code;
- whether `CTS_API_KEY` / `CTS_SECRET` configuration fields are applied to any relevant transport or handler path; their presence in configuration alone was not treated as proof of gRPC authorization;
- whether production process isolation, KMS/HSM integration, or memory controls add protections not visible in the reviewed source.

No live endpoint was called. No certificate, private key, token, secret value, customer payload, or production configuration was read. No Go tests, integration tests, exploit tests, or runtime experiments were executed as part of this source review.

## 5. Source provenance

All source observations are bounded to the immutable upstream commit:

`raylsnetwork/rayls-sovereign-relayer@b01b427de4cfc2ac66e75eba0d5070b73a3b137c`

Relevant pinned source paths:
- [`cts/grpc/server.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/grpc/server.go)
- [`cts/grpc/keys_handler.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/grpc/keys_handler.go)
- [`cts/grpc/encrypt_handler.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/grpc/encrypt_handler.go)
- [`cts/service/keys.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/cts/service/keys.go)
- [`mtls/mtls.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/mtls/mtls.go)
- [`private-relayer/cmd/run/run.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/private-relayer/cmd/run/run.go)
- [`private-relayer/source/app/cts.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/private-relayer/source/app/cts.go)
- [`dvp/service/proof.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/dvp/service/proof.go)
- [`dvp/service/consolidation.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/dvp/service/consolidation.go)
- [`enygma/service/proof.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/enygma/service/proof.go)
- [`enygma/service/executor.go`](https://github.com/raylsnetwork/rayls-sovereign-relayer/blob/b01b427de4cfc2ac66e75eba0d5070b73a3b137c/enygma/service/executor.go)

The review also used the user's previously saved, bounded terminal inspection output and direct retrieval of the pinned source files. This addendum records source-level findings only; it does not claim a full deployment review.

## 6. Review method and validation boundaries

- Pinned the upstream Relayer source review to commit `b01b427de4cfc2ac66e75eba0d5070b73a3b137c`.
- Inspected CTS gRPC server construction, mTLS configuration, key handlers, key service, encryption handlers, and relevant Private Relayer CTS client wiring/call paths.
- Confirmed that the source-level Payment Spend key response includes secret key bytes and that the Private Relayer contains `GetPaymentSpendKey` call paths.
- Confirmed that `GetSignKeys` serializes selected ECDSA private key material into its response, while no first-party caller was found in the inspected repository search.
- Did not execute tests or run services, call deployed RPC endpoints, inspect production configuration, inspect certificate inventories, or test unauthorized access.
- Did not modify the upstream Relayer repository or any existing central Stage 7 artefact.

## 7. Stage disposition

This addendum adds source observations and bounded access-boundary questions. It does not establish a vulnerability, unauthorized exposure, production behavior, or a change to an existing Stage 7 claim.

**Stage 7 remains OPEN. Stage 8 remains HELD.**

---

**Conclusion:** the pinned CTS source returns Payment Spend secret-key bytes through `GetPaymentSpendKey`, serializes ECDSA private signing-key material in `GetSignKeys`, and returns plaintext or other cryptographic outputs through specific RPC paths. The inspected transport requires certificate-based mTLS and TLS 1.3, but the reviewed server construction does not visibly install gRPC interceptors or show per-method certificate-identity role checks. Whether deployed clients, network controls, and additional authorization layers restrict those RPCs remains UNKNOWN.
