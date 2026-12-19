---
title: "OAuth Transaction Authorization Challenge"
abbrev: "Txn Challenge"
category: std

docname: draft-rosomakho-oauth-txn-challenge-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Web Authorization Protocol"
keyword:
 - Transaction
 - Authorization
 - Human-in-the-loop
 - Human-on-the-loop
 - Human-out-of-the-loop
venue:
  group: "Web Authorization Protocol"
  type: "Working Group"
  mail: "oauth@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/oauth/"
  github: "yaroslavros/oauth-txn-challenge"
  latest: "https://yaroslavros.github.io/oauth-txn-challenge/draft-rosomakho-oauth-txn-challenge.html"

author:
 -
    fullname: Yaroslav Rosomakho
    organization: Zscaler
    email: yrosomakho@zscaler.com
 -
    fullname: "Brian Campbell"
    organization: "Ping Identity"
    email: bcampbell@pingidentity.com
 -
    fullname: Karl McGuinness
    organization: Independent
    email: public@karlmcguinness.com
 -
    fullname: Pieter Kasselman
    organization: Defakto Security
    email: pieter@defakto.security

normative:

informative:
  IANA.HTTP.FieldNames:
    title: Hypertext Transfer Protocol (HTTP) Field Name Registry
    target: https://www.iana.org/assignments/http-fields/
    author:
      -name: IANA
  IANA.OAuth.Parameters:
    title: OAuth Parameters
    target: https://www.iana.org/assignments/oauth-parameters/
    author:
      -name: IANA
  IANA.JSON.Web.Token:
    title: JSON Web Token (JWT)
    target: https://www.iana.org/assignments/jwt/
    author:
      -name: IANA
  FSB-AI:
    title: "Sound Practices for Responsible Adoption of Artificial Intelligence (AI): Final report"
    target: https://www.fsb.org/uploads/P151026-1.pdf
    author:
      org: Financial Stability Board
    date: 2026-10-15

--- abstract

This document defines an OAuth mechanism for transaction-specific authorization challenges.
A protected resource can require additional authorization for a particular operation by
returning a transaction authorization challenge. This is useful when requests are mediated by
agents, automated workflows, or delegated services and the protected resource requires
confirmation from a human user, resource owner, or organizational authority. The client
presents the challenge to an authorization server, which validates the challenge, obtains
any required approval, and issues an OAuth 2.0 access token whose granted authorization details, expressed
using Rich Authorization Requests, describe the approved operation. The access token is then
presented to the protected resource as evidence that the challenged operation was authorized.

--- middle

# Introduction

OAuth 2.0 ({{!OAUTH-FRAMEWORK=RFC6749}}) access tokens authorize access to protected
resources. In many deployments, however, a protected resource cannot determine whether a
requested operation is acceptable based only on the access token that accompanies the request.
The access token might establish that the caller is authorized to interact with the protected
resource, but a particular operation can still require additional, transaction-specific
authorization.

This situation arises when the protected resource needs confirmation that a concrete transaction
has been approved by an appropriate party. The approving party might be the human user on whose
behalf the request is made, a different resource owner, or an organizational authority such as
an administrator, manager, data owner, or policy decision point.

This document defines a transaction authorization challenge. A protected resource uses this
challenge to request additional authorization for a specific operation. The client presents
the challenge to an authorization server. The authorization server
validates the challenge, obtains any required approval, and issues an OAuth 2.0 access token
whose granted authorization details, expressed using Rich Authorization Requests
({{!OAUTH-RAR=RFC9396}}), describe the approved operation and bind the access token to the
challenged transaction. The access token is then presented to the protected resource as
evidence that the challenged operation was authorized. Reusing the OAuth 2.0 access token
abstraction avoids defining a new bearer artifact and allows existing access-token validation
and protection mechanisms, including sender-constrained access tokens, to apply unchanged.

This mechanism is complementary to OAuth step-up authentication defined in {{?OAUTH-STEP-UP=RFC9470}}.
Step-up authentication enables a protected resource to require stronger or fresher authentication
of a user. A transaction authorization challenge instead requests authorization for a specific
transaction. The approving party can be different from the subject associated with the access token
used for the original request.

Automated clients, including AI agents, are deployed with different levels of human oversight {{FSB-AI}}. With human-in-the-loop (HITL), a person approves an action before it is taken. With human-on-the-loop (HOTL), actions proceed and a person can intervene or stop them. With human-out-of-the-loop (HOOTL), no person is involved when the action is taken, and authorization is decided by policy that a person previously approved. This document supports all three modes by letting the authorization server obtain approval asynchronously from the appropriate party.

## Human Approval for Agent-Mediated Actions

Software agents, automated workflows, and delegated services can perform operations on behalf of
users. Some operations are sufficiently sensitive that a protected resource might require explicit
approval before processing them. Examples include sending a payment, publishing content, deleting
data, modifying access policy, or disclosing sensitive information.

Local confirmation mechanisms within an agent framework can reduce risk, but they are not always
visible to the protected resource and do not necessarily produce authorization evidence that the
protected resource can validate. A transaction authorization challenge allows the protected resource
to require explicit authorization for the concrete operation and to receive an access token
representing that authorization.

In this document, such software can act as an OAuth client. The mechanism does not depend on whether
a client is an agent.

## Authorization by a Different Resource Owner

The party that initiated an operation is not always the party authorized to approve it. For example,
an agent acting on behalf of one user might request access to a resource owned or controlled by
another user. The protected resource can determine that approval from the resource owner, or
from another party authorized to act for that resource owner, is required before the operation
can proceed.

In this case, the transaction authorization challenge allows the protected resource to describe the
requested operation and the authorization server to determine the appropriate approving party. The
resulting access token represents authorization of the challenged operation by the party
selected according to authorization server policy.

## Organizational Approval

Some operations require approval by an organizational authority rather than by an individual end
user. Examples include approving access to regulated data, authorizing a production deployment,
granting elevated administrative access, or permitting data transfer to an external party.

A transaction authorization challenge allows the protected resource to request authorization evidence from
an authorization server or associated policy infrastructure. The authorization server validates the challenge,
applies organizational policy, obtains any required approval, and issues an access token only when the
required authorization has been obtained.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses the terms "client", "authorization server", "access token", "refresh token", and "protected
resource" as defined by {{OAUTH-FRAMEWORK}}. Unless stated otherwise, "client" refers to the client that presents a
transaction authorization challenge to the authorization server identified by its `aud` claim.

This document uses the term "authorization details" as defined by {{OAUTH-RAR}}.

This document defines the following additional terms:

Approving Party:
: The human user, resource owner, organizational authority, or policy authority whose approval is required
  before the challenged transaction can proceed.

Requester:
: The party that sends the request to the protected resource that causes a transaction authorization challenge to
  be issued (the triggering request), and that presents the access token issued in response. The requester is the
  client unless it relays the challenge to a client ({{challenge-relay}}).

Transaction Authorization Challenge:
: A challenge returned by a protected resource to indicate that a specific requested operation requires
  transaction-specific authorization before it can proceed.

Human-in-the-Loop (HITL):
: A mode of operation in which a person approves an action before it is taken.

Human-on-the-Loop (HOTL):
: A mode of operation in which actions proceed without prior approval and a person
  monitors them and can intervene or stop them.

Human-out-of-the-Loop (HOOTL):
: A mode of operation in which no person is involved when an action is taken, and
  authorization is decided by policy that a person previously approved.

# Architecture

A transaction authorization challenge involves a protected resource, a client, an authorization server, and an
approving party.

The protected resource receives a request and determines whether the authorization currently presented
with the request is sufficient. If the protected resource determines that the requested operation requires
transaction-specific authorization, it returns a transaction authorization challenge.

The client sends the request to the protected resource, presents the resulting transaction authorization challenge
to the authorization server, and presents the access token that it obtains to the protected resource. The client
does not need to interpret all application-specific details of the challenged transaction, but it MUST preserve the
integrity of the challenge when presenting it to the authorization server.

The authorization server validates the transaction authorization challenge, determines the approving party,
obtains any required approval, and issues an access token whose granted authorization details describe the
approved operation. The authorization server can use local policy, resource metadata, resource-owner
information, organizational policy, or other authorization context to determine whether the requested operation
can be approved.

The approving party is the human user, resource owner, organizational authority, or policy authority whose
approval is required. The approving party can be the same subject on whose behalf the client is acting, but
this is not required.

The following figure shows the basic protocol flow:

~~~aasvg
+----------+                 +--------------------+
|  Client  |<--------------->| Protected Resource |
+----------+                 +--------------------+
     |
     | transaction authorization challenge
     v
+----------------------+
| Authorization Server |
+----------------------+
     |
     | approval interaction
     v
+-----------------+
| Approving Party |
+-----------------+
~~~
{: #fig-architecture title="Overall architecture of Transaction Authorization Challenge"}

The flow is as follows:

1. The client sends a request to the protected resource using its existing authorization context.

1. The protected resource determines that the request requires transaction-specific authorization.

1. The protected resource returns a transaction authorization challenge to the client.

1. The client presents the transaction authorization challenge to the authorization server.

1. The authorization server validates the challenge, determines the approving party, and obtains any required approval.

1. The authorization server issues an access token to the client. The access token's granted authorization
   details describe the approved operation, and the access token is bound to the challenged transaction.

1. The client retries or continues the request and presents the access token to the protected resource.

1. The protected resource validates the access token, including its authorization details, and processes the
   request if the token authorizes the challenged operation.

The party that sends the request, the requester, is usually the client. A requester that is not a client of the
authorization server that the challenge identifies relays the challenge to a client that is, and presents the access
token that the client returns to it ({{challenge-relay}}).

# Transaction Authorization Challenge

A transaction authorization challenge is a signed JWT ({{!JWT=RFC7519}}) generated by a protected resource to
request transaction-specific authorization for a particular operation. The challenge describes the operation to be
authorized, identifies the authorization server expected to process the challenge, identifies the intended
audience of the resulting access token, and contains freshness and integrity protection. It can also identify a key
to which the resulting access token is bound ({{access-token-key-binding}}).

The challenge is consumed by the authorization server and can also be validated by the client before the client
presents it to the authorization server. A party that relays the challenge to the client ({{challenge-relay}}) is not
trusted to modify the challenge or to describe the challenged transaction.

## Challenge Capability Signal

A requester indicates that it supports the transaction authorization challenge mechanism by sending the
`Accept-Txn-Challenge` header field with a true value in requests to a protected resource.

The `Accept-Txn-Challenge` header field is an Item Structured Field; see {{Section 3.3 of !STRUCTURED-FIELDS=RFC9651}}.
Its value MUST be a Boolean. Any other value type MUST be handled by recipients as if the field were not present.
For example, if this field is included multiple times, its type will become a List and the field will be ignored.

This document does not define any parameters for the `Accept-Txn-Challenge` header field value, but future
documents might define parameters. Receivers MUST ignore unknown parameters.

The following example indicates support for transaction authorization challenges:

~~~
Accept-Txn-Challenge: ?1
~~~
{: #fig-challenge-capability title="Requester indicating support for transaction authorization"}

An `Accept-Txn-Challenge` header field with a false value has the same semantics as when the header field is not present.

A requester MUST NOT include the `Accept-Txn-Challenge` header field unless it can validate a transaction
authorization challenge and present it to an authorization server, or can relay the challenge to a client that can
do so ({{challenge-relay}}).

A protected resource MUST NOT return a transaction authorization challenge, or a response requesting establishment
of a binding key as defined in {{establishing-binding-key}}, unless the request includes an `Accept-Txn-Challenge`
header field with a true value, or the protected resource has out-of-band knowledge that the requester supports this
specification.

## Challenge Response

When a protected resource requires transaction-specific authorization, it returns an HTTP error response
indicating that transaction authorization is required. This document defines the OAuth error code
`transaction_authorization_required` for this purpose.

For example, in response to a request with a DPoP-bound access token:

~~~
HTTP/1.1 401 Unauthorized
WWW-Authenticate: DPoP error="transaction_authorization_required",
  error_description="Transaction-specific authorization is required",
  algs="ES256",
  transaction_challenge="eyJhbGciOiJFUzI1NiIsInR5cCI6InR4bi1hdXRoei1jaGFsbGVuZ2Urand0..."
~~~
{: #fig-challenge-response title="Protected resource requesting transaction authorization"}

The challenge uses the authentication scheme of the access token in the request ({{Section 7.2 of DPOP}}) or, if
there is none, a scheme that the protected resource accepts.

The `transaction_challenge` parameter contains a transaction authorization challenge encoded as a JWS Compact
Serialization object as specified in {{!JWS=RFC7515}}. The challenge MUST be signed by the protected resource. The
parameter is absent only when the operation requires a binding key that the request does not provide
({{establishing-binding-key}}).

The `error_description` parameter MAY be included to provide a human-readable diagnostic description. The
`error_description` parameter MUST NOT be used as the basis for an authorization decision.

A protected resource SHOULD use status code 401 when the request was understood but requires additional
transaction-specific authorization. Other status codes MAY be used when appropriate for the application
protocol.

### Challenge Representation

A transaction authorization challenge is a JWT secured using JWS. The JOSE header `typ` value MUST be
`txn-authz-challenge+jwt`. The `alg` value MUST identify an asymmetric digital signature algorithm.
The `alg` value MUST NOT be `none`.

The `kid` value in the JOSE header is used to identify the signing key in the protected resource's JWK Set.

The challenge claims identify the protected resource, the authorization server expected to process the
challenge, the transaction being authorized, and the intended audience of the resulting access token.

### Challenge Claims

A transaction authorization challenge MUST contain the following claims:

`iss`:
: Issuer claim defined in {{JWT}}. Identifier of the protected resource that generated the challenge. The
  access token issued in response to the challenge MUST use this value as its audience unless an
  application profile defines a different audience binding.

`aud`:
: Audience claim defined in {{JWT}}. Identifier of the authorization server expected to validate the challenge
  and issue an access token for the challenged operation. The value is selected by the protected resource
  and need not be the issuer of the access token presented with the original request. The protected resource
  MUST select an authorization server that it trusts to evaluate the challenge and issue access tokens
  for the requested operation.

`iat`:
: Issued At claim defined in {{JWT}}. Time at which the challenge was issued.

`exp`:
: Expiration Time claim defined in {{JWT}}. Time at which the challenge expires.

`jti`:
: JWT ID claim defined in {{JWT}}. Unique identifier for the challenge object.

`txn`:
: Transaction Identifier claim defined in {{!SET=RFC8417}}. Transaction identifier for the challenged operation.
   in response to the challenge MUST contain the same transaction identifier. The
  transaction identifier MUST be unique within the context of the protected resource for the lifetime of the
  challenge and any access token issued in response to it.

`authorization_details`:
: Claim containing Authorization Details as defined in {{OAUTH-RAR}}. Structured description of the operation
  for which transaction-specific authorization is requested. The granted authorization details carried by the
  access token issued in response to the challenge are derived from this value.

`reason`:
: Human-readable explanation of why transaction-specific authorization is required. This value is intended for
  display to the client, the user, or the approving party. The value is integrity protected as part of the
  challenge.

A transaction authorization challenge MAY contain the following claims:

`cnf`:
: Confirmation claim {{!POP-KEY=RFC7800}} identifying the key to which the authorization server binds the issued
  access token ({{access-token-key-binding}}). Unlike `cnf` in a sender-constrained access token
  ({{Section 6 of DPOP}}, {{Section 3.1 of MTLS}}), the party presenting the challenge need not hold the key; it is
  held by the requester, which is the client unless the challenge was relayed to it ({{challenge-relay}}). The claim
  contains exactly one confirmation method. As {{Section 3.1 of POP-KEY}} permits, an authorization server that does
  not support that method rejects the challenge instead of ignoring the member.

`reason_uri`:
: URI identifying additional information about the transaction authorization request. The URI MUST be controlled by
  the protected resource or by a party trusted by the protected resource. The client and authorization server MAY
  dereference this URI to obtain additional information for display or policy evaluation.

`act`:
: Actor claim defined in {{!OAUTH-TOKEN-EXCHANGE=RFC8693}}. Information about the actor or delegation context
  associated with the request that caused the challenge. The value identifies the party that attempted the
  challenged operation, or the delegated actor acting on behalf of another party.

The challenge MAY contain additional claims. The authorization server MUST ignore claims it does not understand
unless local policy requires otherwise.

Information obtained from `reason_uri` MUST NOT override the security-relevant contents of the signed challenge
unless an application profile defines how that information is authenticated and bound to the challenge.

Application profiles MAY define additional claims that bind the challenge to the original request or to selected
security-relevant request components.

The following example shows the claims of a transaction authorization challenge:

~~~
{
  "iss": "https://resource.example.com",
  "aud": "https://as.example.com",
  "iat": 1710000000,
  "exp": 1710000300,
  "jti": "f1f7c8c4-2f8c-4c6a-83d1-example",
  "txn": "97053963-771d-49cc-a4e3-20aad399c312",
  "cnf": {
    "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I"
  },
  "authorization_details": [
    {
      "type": "payment",
      "actions": ["initiate"],
      "locations": ["https://payments.example.com/accounts/123"],
      "instructedAmount": {
        "currency": "GBP",
        "amount": "5000.00"
      },
      "creditorName": "Example Ltd"
    }
  ],
  "reason": "Approval is required before initiating this payment.",
  "reason_uri": "https://resource.example.com/transactions/97053963-771d-49cc-a4e3-20aad399c312",
  "act": {
    "sub": "spiffe://example.com/aiagent/6526f880-1895-400b-a929-11a7eecf9753"
  }
}
~~~
{: #fig-challenge-example title="Example transaction authorization challenge"}

## Challenge Signing and Key Discovery

A protected resource that issues transaction authorization challenges MUST sign each challenge using an
asymmetric signing key. The client and authorization server MUST validate the challenge signature before using
any claim from the challenge for an authorization decision or for display to the user.

A protected resource that issues transaction authorization challenges MUST make the public keys needed to
validate those challenges available to clients and authorization servers. This document defines protected
resource metadata parameters, using the OAuth 2.0 Protected Resource Metadata mechanism described in
{{!OAUTH-PROT-METADATA=RFC9728}}. Deployments MAY also use preconfigured trust relationships or other
mechanisms to establish the same keying information.

This document defines the following protected resource metadata parameters:

`txn_challenge_jwks_uri`:
: URL of the protected resource's JSON Web Key Set containing public keys used to validate transaction authorization challenges.

`txn_challenge_signing_alg_values_supported`:
: JSON array containing the JWS `alg` values supported by the protected resource for transaction authorization challenges.

If a protected resource uses the same JWK Set for transaction authorization challenges and for other protected
resource signing keys, the value of `txn_challenge_jwks_uri` MAY be the same as another JWK Set URI published by
the protected resource.

When the challenge-signing key is published in the JWK Set identified by `txn_challenge_jwks_uri`, the `kid` value in the JOSE header of a
transaction authorization challenge MUST identify the signing key in that JWK Set.

If the challenge cannot be validated, the client or authorization server MUST NOT treat the challenge as authentic.

## Access Token Key Binding {#access-token-key-binding}

A protected resource can request that the access token issued for a challenge be
bound to a key by including in the challenge a `cnf` claim that identifies that
key (the binding key). The binding key is a key that the requester demonstrated
possession of when sending the triggering request. The authorization server binds
the issued access token to the binding key ({{authorization-server-processing}}).
The binding key comes from a sender-constrained access token in the triggering request
({{existing-token-binding}}) or, otherwise, from a DPoP proof or client certificate sent with that request
({{establishing-binding-key}}).

The protected resource MUST validate the access token, including any sender constraint, and if validation fails,
returns the error response specified for that access token ({{Section 3.1 of BEARER}}, {{Section 7.1 of DPOP}},
{{Section 3 of MTLS}}).

A protected resource SHOULD include a binding key in the challenge whenever the access token in the triggering
request is sender-constrained, and for high-impact or non-idempotent operations. It MUST NOT do so unless it knows,
for example by configuration, that the authorization server supports binding keys in challenges with the
confirmation method used.

### Using an Existing Token Binding {#existing-token-binding}

If the access token in the triggering request is sender-constrained, the `cnf` claim identifies its key, using the
confirmation method and value verified when validating that access token. A DPoP proof sent with an access token
bound using mutual-TLS is not used for `cnf`. The protected resource rejects a DPoP-bound access token sent with the
`Bearer` scheme ({{Section 7.2 of DPOP}}).

### Establishing a Binding Key {#establishing-binding-key}

If the triggering request does not contain a sender-constrained access token, the protected resource can take the
binding key from a DPoP proof or a mutual-TLS client certificate sent with the access token, which is presented
using the `Bearer` scheme. Whether an access token is sender-constrained is determined from the token itself, such
as its `cnf` claim or introspection response, not from the authentication scheme. This document extends {{DPOP}},
which defines DPoP proofs at a protected resource only for DPoP-bound access tokens ({{Section 7 of DPOP}}). Such a
proof only determines the binding key; it does not authenticate the request or authorize access.

To include a binding key in the challenge, the protected resource processes a request that does not contain a
sender-constrained access token as follows:

1. If the operation requires a binding key and the request contains no access token, the protected resource ignores
   any DPoP proof and responds as specified in {{Section 3.1 of BEARER}}, including a `DPoP` challenge if it accepts
   DPoP-bound access tokens.

1. If the request contains a DPoP proof, the protected resource MUST validate it as specified in
   {{Section 4.3 of DPOP}}, omitting the key comparison in item 12; the proof MUST contain an `ath` claim
   ({{Section 4.2 of DPOP}}). If the proof is not valid, it returns a 401 (Unauthorized) response with a `Bearer`
   challenge that contains `algs` and the `invalid_dpop_proof` error or, if a nonce that it requires
   ({{Section 9 of DPOP}}) is missing or unacceptable, the `use_dpop_nonce` error with a `DPoP-Nonce` header field.

1. The key of the DPoP proof (`jkt`, {{Section 6.1 of DPOP}}) or, if there is none, of the mutual-TLS client
   certificate (`x5t#S256`, {{Section 3.1 of MTLS}}) shows only that the sender of the request holds it
   ({{security-considerations}}). If the challenge would contain requester context derived from the access token,
   such as an `act` claim, the protected resource MUST NOT use that key unless it authenticates the key holder and
   verifies that the holder is authorized to act in that requester context.

1. If the protected resource can use that key and the authorization server supports its confirmation method
   ({{access-token-key-binding}}), the `cnf` claim of any transaction authorization challenge for the request
   identifies it. Otherwise, a challenge for the request has no `cnf` claim, and if the operation requires a binding
   key, the next step applies.

1. If the operation requires a binding key and the request does not establish a key that the protected resource can
   use, it returns a 401 (Unauthorized) response with:

   * if it can use the key of a DPoP proof for this operation and requester context and the authorization server
     supports `jkt`, a `Bearer` challenge with the `binding_key_required` error and `algs`; or

   * if it requires a sender-constrained access token, a `Bearer` challenge with the
     `transaction_authorization_required` error and no `transaction_challenge`, and, if it accepts DPoP-bound access
     tokens, a `DPoP` challenge with `algs` ({{Section 7.2 of DPOP}}).

The `binding_key_required` error indicates that the operation requires a binding key and that repeating the request
with the same access token and a DPoP proof can provide it. This document defines `algs` as a `Bearer`
authentication parameter ({{Section 3 of BEARER}}) with the meaning given in {{Section 7.1 of DPOP}}. A `DPoP`
challenge can accompany the `Bearer` challenge if the protected resource accepts DPoP-bound access tokens, but the
retry does not need it. Without a `transaction_challenge` parameter, the `transaction_authorization_required` error
indicates that the request needs to be repeated with a sender-constrained access token, such as a DPoP-bound or
certificate-bound access token.

To avoid the `binding_key_required` round trip, a request that contains the `Accept-Txn-Challenge` header field with
a true value can include a DPoP proof from the start.

For example, a protected resource requests a DPoP proof:

~~~
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="binding_key_required", algs="ES256"
~~~
{: #fig-binding-key-required title="Protected resource requesting a DPoP proof for a binding key"}

The request is then repeated with the same access token and a DPoP proof:

~~~
POST /payments HTTP/1.1
Host: resource.example.com
Authorization: Bearer mF_9.B5f-4.1JqM
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7...
Accept-Txn-Challenge: ?1
Content-Type: application/json

{"amount": "5000.00", "currency": "GBP", "recipient": "Example Ltd"}
~~~
{: #fig-dpop-proof-request title="Repeating a request with a DPoP proof for a binding key"}

The DPoP proof is formed as specified in {{Section 4.2 of DPOP}}, with `ath` computed over the bearer access token.
The JWK SHA-256 thumbprint of its key is the `jkt` value in the `cnf` claim of the resulting challenge.

## Challenge Relay {#challenge-relay}

The requester is not always a client of the authorization server identified by the `aud` claim of the challenge. For
example, a delegated service can hold an access token obtained by the client that it works for, without being a
client of that authorization server itself. Such a requester relays the challenge to that client using a
deployment-specific protocol. The client presents the challenge to the authorization server and returns the issued
access token, which the requester presents to the protected resource. The requirements that {{token-presentation}}
places on the client apply to the requester.

Whether a requester relays the challenge depends on its relationship with the authorization server, not on the kind
of software it is. A requester that is a client of the authorization server identified by the `aud` claim, for
example because it obtained its access token there by token exchange ({{OAUTH-TOKEN-EXCHANGE}}), MAY present the
challenge itself if that authorization server permits it to use the transaction authorization grant. It is then the
client in this exchange: it holds the binding key, if any, and can use the same key to obtain and present the access
token. A requester that works for another client SHOULD relay the challenge to that client when that client or its
user needs to be able to decline before the challenge is disclosed to the authorization server
({{security-considerations}}).

A requester that relays the challenge can present a sender-constrained access token only if the challenge contains a
`cnf` claim, which binds the access token to the requester's key ({{access-token-key-binding}}). The requester can
provide that key by sending a DPoP proof with its request ({{establishing-binding-key}}). Without a `cnf` claim, an
access token that the client obtains with a DPoP proof, as {{DEFERRED}} requires of a public client, is bound to the
client's key, and the requester cannot present it. With a `cnf` claim, relay through such a client depends on
resolving the binding conflict described in {{deferred-processing}}.

Each party that relays the transaction authorization challenge MUST relay it without modifying it and MUST NOT
replace it with a description of the requested operation that it generates. The client MUST treat any description
supplied by such a party as advisory. Any authorization decision, user display, or disclosure decision MUST be based
on the validated challenge or on protected resource state identified by the validated challenge.

A protocol that carries transaction authorization challenges to the client SHOULD distinguish a transaction
authorization challenge from other messages or natural-language content. For example, such a protocol can carry the
challenge using a field named `transaction_challenge` whose value is the JWS Compact Serialization of the transaction
authorization challenge.

A transaction authorization challenge MAY be relayed through more than one party before reaching the client, for
example when one party delegates work to another. A party that relays the challenge MUST NOT replace it with a new
challenge unless it is itself acting as a protected resource for a distinct operation and generates a new signed
transaction authorization challenge for that operation.

The client returns the access token to the requester. The access token MAY be relayed through one or more
intermediate parties. Each party that relays the access token MUST relay it without modification and MUST NOT use it
for a different transaction, different protected resource, or different requester context.

## Client Processing

Before presenting the challenge to the authorization server, the client MUST validate the challenge signature,
issuer, audience, and expiration. The client MUST verify that the `aud` claim identifies the authorization
server to which the client intends to present the challenge.

The client MAY display the challenge contents to the user before sending the challenge to the authorization server.
This allows the user to decide whether to continue and whether to disclose the challenged transaction to the authorization server.

When displaying challenge information, the client MUST use information obtained from the validated challenge or from
protected resource state identified by the validated challenge. The client MUST NOT rely on an unprotected description
supplied by a party that relayed the challenge.

If the user declines to continue, or if the client cannot validate the challenge, the client MUST NOT present the challenge
to the authorization server.

## Authorization Server Processing {#authorization-server-processing}

The authorization server MUST validate the transaction authorization challenge before accepting it for processing or
issuing an access token.

At a minimum, the authorization server MUST verify that:

* the challenge signature is valid;

* the challenge was issued by a protected resource recognized by the authorization server;

* the challenge has not expired;

* no challenge with the same `iss` and `jti` values has previously been accepted for processing, unless the same client
  resubmits it, in which case the authorization server continues the original transaction authorization request; the
  authorization server retains this state until the challenge expires;

* the `aud` claim identifies the authorization server;

* the authorization server is willing to issue access tokens for the protected resource identified by the `iss`
  claim and for the requested operation;

* the access token issued in response to the challenge will use the protected resource identified by the `iss` claim
  as its audience, unless an application profile defines a different audience binding;

* the `txn` claim is present, is a string, and is acceptable;

* the requested operation is sufficiently described;

* the client is permitted to request transaction authorization for the challenged operation;

* if the challenge contains a `cnf` claim, that claim contains exactly one confirmation method, `jkt` or `x5t#S256`,
  with a well-formed value, and the authorization server supports it ({{access-token-key-binding}}).

When requester context, such as the `act` claim, is present in the challenge, the authorization server MUST consider that
context when determining whether the challenged operation can be approved. If the authorization server knows of
restrictions on a delegation that the requester context identifies, for example because it issued the access token
presented with the triggering request, it MUST NOT issue an access token for an operation that those restrictions
prohibit. Approval can authorize an operation beyond the currently delegated authority only where those restrictions
permit it. The authorization server MUST NOT treat `cnf` as identifying or authenticating the requester.

The authorization server determines the approving party according to local policy. The approving party can be the subject
associated with the original request, a different resource owner, an administrator, an organizational approval workflow,
or another policy authority.

The authorization server MUST obtain any required approval before issuing an access token. The authorization server
SHOULD present the approving party with sufficient information to understand the operation being authorized. The
authorization server MUST NOT rely on an unprotected description supplied by the client or by a party that relayed
the challenge as the basis for the authorization decision.

If the authorization server accepts the challenge for processing, the client obtains the result using the transaction
authorization flow described in {{transaction-authorization-flow}}. If the authorization server rejects the challenge,
cannot validate the challenge, or cannot obtain the required approval, it MUST NOT issue an access token for the
challenged operation.

When the challenge contains a `cnf` claim, the authorization server MUST bind the access token to the key identified
by `cnf` as specified in {{Section 6 of DPOP}} or {{Section 3 of MTLS}}, with `token_type` `DPoP` for `jkt`
({{Section 5 of DPOP}}) or `Bearer` for `x5t#S256`, and MUST NOT bind it to any other key. It MUST NOT issue a
refresh token, because a refreshed access token would be bound to a key that the client proves
({{Section 5 of DPOP}}).

The authorization server does not verify possession of the binding key and does not require the client to
demonstrate it; it relies on the protected resource identified by the `iss` claim, which verified possession on the
triggering request and asserts the key in the signed challenge ({{access-token-key-binding}}). Client authentication
still applies. As an exception to {{Section 5.2 of DPOP}}, the authorization server does not require a DPoP proof on
a transaction authorization request whose challenge contains a `cnf` claim, or on a poll for that request, even if
the client's `dpop_bound_access_tokens` metadata is `true`.

# Transaction Authorization Flow {#transaction-authorization-flow}

The client presents the transaction authorization challenge to the token endpoint
({{Section 3.2 of OAUTH-FRAMEWORK}}) using the transaction authorization grant
defined in this document. When the authorization server cannot issue a token
response immediately, for example because satisfying the challenge requires
approval from the resource owner, an administrator, or an organizational policy
authority, it uses the OAuth Deferred Token Response mechanism
{{!DEFERRED=I-D.ietf-oauth-deferred-token-response}}, with the transaction
authorization grant as the originating grant.

A token response to the grant (returned immediately or, after deferral, on a polling request) authorizes the
challenged operation. A deferred response is not a token response: it only indicates that the authorization
server has accepted the challenge for processing.

The level of human oversight is a deployment choice and does not change the protocol. The client uses the same grant and the same deferred token response flow whether the challenge is approved by a person before the operation proceeds (HITL), approved automatically subject to human monitoring and intervention (HOTL), or approved by policy a person established in advance (HOOTL).

The following figure shows the transaction authorization flow when the request is deferred:

~~~aasvg
+--------+                         +----------------------+    +-----------------+
| Client |                         | Authorization Server |    | Approving Party |
+--------+                         +----------------------+    +-----------------+
    |                                         |                         |
    | POST /token  grant: txn-authz-challenge |                         |
    | transaction_challenge, deferred         |                         |
    |---------------------------------------->|                         |
    |                                         |                         |
    | 400 authorization_pending               |                         |
    | deferral_code, interval                 |                         |
    |<----------------------------------------|                         |
    |                                         | Approval Request        |
    |                                         |------------------------>|
    |                                         |                         |
    | POST /token  grant: deferred            |                         |
    | deferral_code                           |                         |
    |---------------------------------------->|                         |
    | 400 authorization_pending               |                         |
    |<----------------------------------------|                         |
    |                                         | Approval Result         |
    |                                         |<------------------------|
    |                                         |                         |
    | POST /token  grant: deferred            |                         |
    | deferral_code                           |                         |
    |---------------------------------------->|                         |
    | 200 token response (access token)       |                         |
    |<----------------------------------------|                         |
    |                                         |                         |
~~~
{: #fig-transaction-authorization-flow title="Transaction authorization flow using a deferred token response"}

## Transaction Authorization Grant

This document defines the grant type `urn:ietf:params:oauth:grant-type:txn-authz-challenge`. The client presents a
validated challenge by making a token request to the token endpoint with the
following parameters in the `application/x-www-form-urlencoded` request body:

`grant_type`:
: REQUIRED. MUST be `urn:ietf:params:oauth:grant-type:txn-authz-challenge`.

`transaction_challenge`:
: REQUIRED. The transaction authorization challenge received from the protected resource.

`completion_mode`:
: OPTIONAL. Including the value `deferred`, as defined by {{DEFERRED}}, signals that the client accepts a deferred
  token response. Because the approval that satisfies a challenge is typically asynchronous, a client SHOULD
  include `deferred`. An authorization server MUST NOT return a deferred response to a client that has not
  signaled `deferred`. If the authorization server cannot approve the operation synchronously for such a client,
  it MUST return the `access_denied` error ({{Section 3.5 of ?OAUTH-DEVICE=RFC8628}}); the client can then repeat
  the request with `deferred` included in `completion_mode`.

`client_id`:
: REQUIRED if the client is not authenticating with the authorization server as described in
  {{Section 3.2.1 of OAUTH-FRAMEWORK}}.

The client authentication requirements of {{Section 3.2.1 of OAUTH-FRAMEWORK}} apply, and requests MUST use TLS
following the best practices of {{!BCP-195=RFC7525}}. The authorization server MUST validate the challenge as
described in {{authorization-server-processing}} before accepting the request. If the challenge fails validation,
the error code is `invalid_grant` ({{Section 5.2 of OAUTH-FRAMEWORK}}) unless a more specific code applies, such
as `unauthorized_client` for a client that is not permitted to request transaction authorization for the operation.

For example, a public client, which {{DEFERRED}} requires to present a DPoP proof ({{DPOP}}) on this request, sends
the following request:

~~~
POST /token HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6IkVDIiwiY3J2IjoiUC0yNTYi...

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Atxn-authz-challenge
&client_id=s6BhdRkqt3
&completion_mode=deferred
&transaction_challenge=eyJhbGciOiJFUzI1NiIsInR5cCI6InR4bi1hdXRoei1jaGFsbGVuZ2Urand0In0...
~~~
{: #fig-transaction-authorization-request title="Transaction authorization grant request"}

## Deferred Processing and Polling {#deferred-processing}

If the authorization server can approve the challenged operation without further interaction, it returns a token
response as described in {{successful-access-token-response}}.

Otherwise, if the client signaled `completion_mode=deferred`, the authorization server returns a deferred token
response as defined in {{DEFERRED}}: an HTTP 400 response whose body carries the `authorization_pending` or
`interaction_required` error code, a `deferral_code`, an `expires_in`, and an `interval`. The client then polls the
token endpoint using the deferred grant of {{DEFERRED}} (`grant_type=urn:ietf:params:oauth:grant-type:deferred`
with the `deferral_code`) until it receives a token response or a terminal error. The polling cadence, the
`interaction_required`, `slow_down`, `expired_token`, and `access_denied` errors, optional completion-callback
notifications, and cancellation via the revocation endpoint are all as defined in {{DEFERRED}}.

When approval requires interaction that the client can facilitate, the authorization server returns
`interaction_required` with an `interaction_uri`, on the deferred response or on a later polling response, as
defined in {{DEFERRED}}. The client presents the `interaction_uri` to the user or other approving party, or opens
it in a user agent, and continues polling.

The `deferral_code` is sender-constrained as defined in {{DEFERRED}}; this protects the polling credential. If the
challenge contains a `cnf` claim, the access token issued on a polling request is bound to the key identified by
`cnf` ({{authorization-server-processing}}), even if {{DEFERRED}} binds the `deferral_code` to the client's DPoP
key. Otherwise, if the client presents a DPoP proof on the transaction authorization grant request, as {{DEFERRED}}
requires of a public client, {{DEFERRED}} binds both the `deferral_code` and the access token later issued on a
polling request to the client's DPoP key; if it does not, the format and binding of the issued access token are as
described in {{successful-access-token-response}}. The `txn` value correlates the challenge, the issued token, and
any re-evaluation.

If the `cnf` claim contains `jkt` and the client is the requester, the client holds that key. If it
presents a DPoP proof with that key on the transaction authorization grant request, the `deferral_code` and the issued
access token are bound to the same key.

> Editor's note: When the challenge contains a `cnf` claim and the client presents a DPoP proof on the transaction
> authorization grant request, binding the access token to the key identified by `cnf` conflicts with {{DEFERRED}}
> unless `cnf` contains `jkt` identifying the key used for that proof. {{DEFERRED}} requires the access token to be
> bound to the client's DPoP key in both its sender-constraint requirements and its sender-constraining continuity
> guarantee. The conflict arises, for example, when the challenge was relayed to a client that proves its own key
> ({{challenge-relay}}) or when `cnf` contains `x5t#S256`. Resolving this requires {{DEFERRED}} to let the
> originating grant define how the issued access token is bound, separately from the binding of the
> `deferral_code`.

For example, the authorization server returns a deferred response, and the client then polls:

~~~
HTTP/1.1 400 Bad Request
Content-Type: application/json
Cache-Control: no-store

{
  "error": "authorization_pending",
  "deferral_code": "LRGidcSAeVs_xYpEDt5pNx0A0TBr7qPHbh_Se6pfdf4",
  "expires_in": 300,
  "interval": 5
}
~~~
{: #fig-deferred-response title="Deferred token response"}

~~~
POST /token HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6IkVDIiwiY3J2IjoiUC0yNTYi...

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Adeferred
&client_id=s6BhdRkqt3
&deferral_code=LRGidcSAeVs_xYpEDt5pNx0A0TBr7qPHbh_Se6pfdf4
~~~
{: #fig-deferred-poll title="Polling a deferred transaction authorization request"}

## Discovery

An authorization server indicates support for this mechanism by including
`urn:ietf:params:oauth:grant-type:txn-authz-challenge` in the `grant_types_supported` value of its metadata
{{!OAUTH-AS-METADATA=RFC8414}}, and by setting the `deferred_token_response_supported` metadata parameter defined in
{{DEFERRED}} to `true`.

## Successful Access Token Response {#successful-access-token-response}

If the transaction authorization request is approved, the authorization server returns an access token response.

The response uses the access token response format defined in {{Section 5.1 of OAUTH-FRAMEWORK}} and the
`authorization_details` response parameter defined in {{Section 7 of OAUTH-RAR}}. The granted
`authorization_details` value MUST describe the operation approved for the challenged transaction and MUST
be derived from the `authorization_details` claim of the transaction authorization challenge. The
authorization server MAY normalize, narrow, or otherwise constrain the granted authorization details
relative to those requested by the challenge, but MUST NOT broaden them.

The authorization_details parameter in the token response is returned by the authorization server as required
by Section 7 of {{OAUTH-RAR}} and conveys the authorization details as granted, which MAY differ from those
requested in the challenge. This response parameter is informational for the client. The protected resource
MUST determine authorization from the granted authorization details bound to the access token
(see {{access-token}}), and MUST NOT rely on the token response parameter.

The access token MUST contain the `txn` value from the transaction authorization challenge, MUST be bound
to the granted authorization details, and MUST use the `iss` value from the transaction authorization
challenge as its audience unless an application profile defines a different audience binding. The
authorization server MAY issue this access token in any access token format negotiated with the protected
resource; when JWT access tokens defined in {{?JWT-AT=RFC9068}} are used, the `txn` and
`authorization_details` claims are included as defined in {{SET}} and {{Section 9 of OAUTH-RAR}}
respectively.

The access token issued in response to a transaction authorization challenge is scoped to the challenged
operation and MUST NOT be accepted as authorization for any operation that is not described by its granted
authorization details.

For example:

~~~
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token": "eyJhbGciOiJFUzI1NiIsInR5cCI6ImF0K2p3dCJ9...",
  "token_type": "DPoP",
  "expires_in": 120,
  "authorization_details": [
    {
      "type": "payment",
      "actions": ["initiate"],
      "locations": ["https://payments.example.com/accounts/123"],
      "instructedAmount": {
        "currency": "GBP",
        "amount": "5000.00"
      },
      "creditorName": "Example Ltd"
    }
  ]
}
~~~
{: #fig-access-token-response title="Successful access token response"}


The access token MUST have a limited lifetime. The authorization server SHOULD issue the access token with a short lifetime because it represents
authorization for a specific operation. When the challenge contains a `cnf` claim, the access token is sender-constrained to
the key identified by `cnf`, using DPoP {{!DPOP=RFC9449}} or mutual-TLS {{!MTLS=RFC8705}}
({{authorization-server-processing}}). Otherwise, the authorization server MAY sender-constrain the access token to
a key that the client proves; only the client can then present it. A client that returns the access token to the
requester ({{challenge-relay}}) also returns its `token_type`. The client need not possess the binding key, and does
not generate DPoP proofs for the protected resource; the requester presents the access token using the indicated
token type.

# Access Token {#access-token}

The access token issued in response to a transaction authorization challenge represents authorization for the challenged operation.
It is an OAuth 2.0 access token whose granted authorization details, expressed using the `authorization_details` parameter and claim
defined in {{OAUTH-RAR}}, describe the operation that was approved.

The access token is issued by the authorization server identified by the `aud` claim of the transaction authorization challenge and is
presented to the protected resource that issued the challenge.

The access token MUST contain sufficient information for the protected resource to determine that the token authorizes the challenged
operation. At a minimum, the access token MUST be bound to the `txn` value from the challenge and MUST carry granted authorization
details that describe the approved operation. The granted authorization details MAY be the value of the `authorization_details` claim
from the challenge, a value derived from it, or a reference to protected resource state agreed between the protected resource and the
authorization server.

When requester context, such as the `act` claim, is present in the transaction authorization challenge, the authorization server MUST
include equivalent requester context in the access token or otherwise bind the access token to that context.

This access token is scoped to the challenged operation. Clients and protected resources MUST NOT assume that the
access token issued in response to a transaction authorization challenge confers authorization beyond the operation described by its
granted authorization details.

## Token Presentation {#token-presentation}

The client presents the access token to the protected resource together with the request for the challenged
operation. If the challenge was relayed to the client, the requester presents the access token instead
({{challenge-relay}}).

The client MUST NOT use the access token for a different transaction, different protected resource, or different
requester context.

When the challenge contains a `cnf` claim, only the holder of the key identified by `cnf` can present the access
token; another party, such as one acting for the key holder, can obtain its own challenge.

When HTTP is used, the access token MUST be presented to the protected resource as defined by {{OAUTH-FRAMEWORK}}. Bearer access
tokens are presented using the `Authorization` request header field as specified in {{!BEARER=RFC6750}}. Sender-constrained access
tokens are presented using the mechanism defined by the corresponding access token format, for example {{!DPOP=RFC9449}} or
{{!MTLS=RFC8705}}.

For example:

~~~
POST /payments HTTP/1.1
Host: resource.example.com
Authorization: DPoP eyJhbGciOiJFUzI1NiIsInR5cCI6ImF0K2p3dCJ9...
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6IkVDIiwiY3J2IjoiUC0yNTYi...
Content-Type: application/json

{
  "amount": "5000.00",
  "currency": "GBP",
  "recipient": "Example Ltd"
}
~~~
{: #fig-access-token-presentation title="Presenting the access token to a protected resource"}

The party presenting the access token MUST NOT modify it. If that party cannot present the access token to the
protected resource, the challenged operation cannot be completed using this mechanism.

## Protected Resource Validation {#protected-resource-validation}

Before accepting the access token as authorization for a challenged operation, the protected resource MUST validate the access token
according to {{OAUTH-FRAMEWORK}}, the access token format in use, and the requirements of this document.

At a minimum, the protected resource MUST verify that:

* the access token was issued by the authorization server identified by the `aud` claim of the transaction authorization challenge;

* the access token audience identifies the protected resource, unless an application profile defines a different audience binding;

* the access token has not expired;

* the access token is bound to the same `txn` value as the transaction authorization challenge;

* if the challenge, as recorded by the protected resource, contains a `cnf` claim, the access token is
  sender-constrained with the confirmation method and value in that claim, and the request satisfies that constraint
  ({{Section 7.1 of DPOP}}, {{Section 3 of MTLS}});

* the granted authorization details associated with the access token authorize the requested operation and are consistent with the
  `authorization_details` claim of the transaction authorization challenge;

* any requester context required by the transaction authorization challenge is present and matches the challenged transaction;

* no access token for the same `txn` value has previously been accepted, if the protected resource requires single use for the
  challenged operation.

A protected resource MUST reject an access token that does not correspond to the transaction authorization challenge for the requested
operation.

A protected resource SHOULD treat access tokens issued in response to a transaction authorization challenge as single-use when the
challenged operation is non-idempotent or high impact. If single-use semantics are required, the protected resource MUST maintain
sufficient state to detect replay of the transaction identifier.

The protected resource MUST NOT accept an access token issued in response to a transaction authorization challenge as general
authorization for operations other than the challenged operation. In particular, the protected resource MUST NOT honour the granted
authorization details of such an access token for any operation that is not the challenged operation described by those authorization
details.

# Security Considerations

Transaction authorization challenges and the access tokens issued in response to them are security-sensitive
artifacts. A transaction authorization challenge requests authorization for a specific operation, and the
access token issued in response represents evidence that the challenged operation was authorized. Implementations
need to ensure that these artifacts cannot be modified, replayed, substituted, or used for a different operation.

A protected resource MUST sign each transaction authorization challenge using an asymmetric signing key. Clients and
authorization servers MUST validate the challenge signature before using any claim from the challenge for display,
policy evaluation, or authorization decisions. If a challenge cannot be validated, it MUST NOT be treated as
authentic.

The authorization server MUST verify that the `aud` claim identifies the authorization server and that the protected
resource identified by the `iss` claim is trusted to request transaction authorization for the requested operation. An
authorization server MUST NOT issue an access token for a challenge issued by an unrecognized or unauthorized
protected resource.

The transaction authorization challenge and the resulting access token MUST be bound to the same transaction
identifier. The protected resource MUST verify that the `txn` value bound to the access token matches the `txn`
value from the challenge. An access token issued in response to a transaction authorization challenge MUST NOT be
accepted as authorization for any operation other than the challenged operation.

Access tokens issued in response to a transaction authorization challenge can be replayed if they are not
sufficiently constrained. Authorization servers MUST issue these access tokens with short lifetimes, and protected
resources can require key binding ({{access-token-key-binding}}). Protected resources SHOULD treat these access tokens
as single-use for non-idempotent or high-impact operations, and maintain sufficient state to detect replay where
single-use semantics are required.

A binding key protects the access token issued for a challenge. The `cnf` claim is part of the signed challenge, so a party that relays the challenge cannot remove or replace the binding key. A party that does not hold the binding key, such as an intermediate party that relays the challenge, cannot present the access token. If that party submits the challenge itself, the resulting access token is bound to the same key, so it cannot present that token either. The authorization server accepts a challenge only once, so such a party can at most prevent the transaction from completing.

The strength of this protection depends on where the binding key comes from. If it is the key of a sender-constrained access token, a party that captured that token cannot substitute its own key. If it comes from a DPoP proof or a client certificate, it only shows that the requester holds the key. A party that obtained a bearer access token can then obtain a challenge with its own key as the binding key. Any requester context derived from that access token, such as an `act` claim ({{Section 4.1 of OAUTH-TOKEN-EXCHANGE}}), still identifies the original requester to the approving party. For this reason, {{establishing-binding-key}} restricts this source of binding keys when the challenge would contain such requester context.

Key binding does not replace single use ({{protected-resource-validation}}), because the holder of the key can
present the access token more than once.

Because the access token issued in response to a transaction authorization challenge carries granted
authorization details that describe a specific operation, protected resources MUST evaluate those authorization
details against the operation being requested. Accepting such an access token without evaluating its
authorization details would allow a token issued for one operation to authorize a different operation.

A party that relays the challenge is not trusted to modify or summarize it. Clients and authorization servers MUST NOT
rely on an unprotected description of the operation, such as one supplied by such a party, as the basis for user
display, policy evaluation, or authorization decisions. Information presented to the user or approving party SHOULD
be derived from the validated challenge, from protected resource state identified by the challenge, or from
information otherwise authenticated and bound to the challenge.

When requester context is relevant to the authorization decision, the protected resource SHOULD include that context
in the challenge, for example using the `act` claim. The authorization server MUST consider requester context when it
is present. This helps prevent an approval obtained for one client, user, or delegation context from being used
to authorize a transaction initiated by another requester.

A requester that presents a challenge itself instead of relaying it ({{challenge-relay}}), such as one that obtained
its access token by token exchange, does not approve the operation by presenting the challenge. The authorization
server still determines the approving party, obtains any required approval, and does not issue an access token for
an operation that known restrictions of the delegation prohibit ({{authorization-server-processing}}).

The client can inspect the challenge before presenting it to the authorization server. This is important because the
challenge can contain sensitive information about the requested operation, user intent, protected resources, or
organizational policy. Clients SHOULD allow the user to decline before disclosing the challenge to the authorization
server when the challenge contains privacy-sensitive transaction details. When a requester presents a challenge
itself instead of relaying it to the client that it works for, that client and its user cannot decline before the
challenge is disclosed.

Challenges and the access tokens issued in response to them can reveal sensitive information if logged or exposed
to unintended parties. In particular, the granted authorization details carried by the access token can describe
the operation in detail. Implementations SHOULD minimize the information included in challenges and in the
granted authorization details of the access token, avoid logging them unless necessary, and protect them in
transit and at rest.

Application profiles that define additional challenge claims, request binding mechanisms, or alternative audience
bindings MUST describe how those extensions preserve challenge integrity, prevent replay and substitution, and avoid
confused-deputy attacks.


# IANA Considerations

This document registers the `Accept-Txn-Challenge` HTTP field name, two
OAuth error codes, one OAuth parameter, one OAuth grant type, two OAuth Protected Resource
Metadata parameters, and two JWT claims. It relies on the deferred token response registrations (the
`completion_mode` and `interaction_uri` parameters, the deferred grant type, the deferral-code type, and the
token endpoint usage of the `interaction_required` error) defined by {{DEFERRED}}.

## HTTP Field Name Registration

IANA is requested to register the following field name in the "HTTP Field Name" registry {{IANA.HTTP.FieldNames}} as a structured Header Field:

Field Name:
: Accept-Txn-Challenge

Status:
: permanent

Structured Type:
: Item

Reference:
: this document

## OAuth Extensions Error Registration

IANA is requested to register the following error values in the "OAuth Extensions Error" registry {{IANA.OAuth.Parameters}}:

Error name:
: transaction_authorization_required

Usage location:
: resource access error response

Protocol extension:
: OAuth Transaction Authorization Challenge

Change controller:
: IETF

Reference:
: this document

Error name:
: binding_key_required

Usage location:
: resource access error response

Protocol extension:
: OAuth Transaction Authorization Challenge

Change controller:
: IETF

Reference:
: {{establishing-binding-key}} of this document

## OAuth Parameter Registration

IANA is requested to register the following parameters in the "OAuth Parameters" registry {{IANA.OAuth.Parameters}}:

Name:
: transaction_challenge

Parameter Usage Location:
: WWW-Authenticate response, token request

Change controller:
: IETF

Reference:
: this document


## OAuth Protected Resource Metadata Registration

IANA is requested to register the following values in the "OAuth Protected Resource Metadata" registry {{IANA.OAuth.Parameters}}.

Metadata name:
: txn_challenge_jwks_uri

Metadata description:
: URL of the protected resource's JSON Web Key Set containing public keys used to validate transaction authorization challenges.

Change controller:
: IETF

Reference:
: this document

Metadata name:
: txn_challenge_signing_alg_values_supported

Metadata description:
: JSON array containing the JWS `alg` values supported by the protected resource for transaction authorization challenges.

Change controller:
: IETF

Reference:
: this document

## OAuth URI Registration

IANA is requested to register the following value in the "OAuth URI" registry {{IANA.OAuth.Parameters}}, in
accordance with {{!OAUTH-URI=RFC6755}}.

URN:
: urn:ietf:params:oauth:grant-type:txn-authz-challenge

Common Name:
: Grant type URI for presenting an OAuth transaction authorization challenge to the token endpoint.

Change controller:
: IETF

Reference:
: this document

## JSON Web Token Claims Registration

IANA is requested to register the following claims in the "JSON Web Token Claims" registry {{IANA.JSON.Web.Token}}.

Claim Name:
: reason

Claim Description:
: Human-readable explanation of why authorization, confirmation, or other processing is required.

Change Controller:
: IETF

Reference:
: this document

Claim Name:
: reason_uri

Claim Description:
: URI identifying additional information about why authorization, confirmation, or other processing is required.

Change Controller:
: IETF

Reference:
: this document


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
