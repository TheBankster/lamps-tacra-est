---
title: Remote Attestation Extensions for EST
category: info

docname: draft-novak-lamps-tacra-est-latest
submissiontype: IETF
number:
date:
# consensus: true
v: 3
area: "Security"
workgroup: "Limited Additional Mechanisms for PKIX and SMIME"
keyword:
 - trustworthy workload identity
 - remote attestation
 - credential enrollment
 - credential retrieval
venue:
  group: "Limited Additional Mechanisms for PKIX and SMIME"
  type: "Working Group"
  mail: "spasm@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/spasm/"
  github: "TheBankster/lamps-tacra-est"
  latest: "https://TheBankster.github.io/lamps-tacra-est/draft-novak-lamps-tacra-est.html"

author:
 - ins: M. Novak
   name: Mark F. Novak
   org: J.P. Morgan Chase & Co.
   email: mark.f.novak@jpmchase.com

 - ins: M. Richardson
   name: Michael Richardson
   org: Sandelman Software Works
   email: mcr+ietf@sandelman.ca

 - ins: H. Birkholz
   name: Henk Birkholz
   org: Fraunhofer SIT
   email: Henk.Birkholz@ietf.contact

 - ins: S. Nikolaichuk
   name: Serhii Nikolaichuk
   org: The Capital Index LLC
   email: nikolaichuk.s.f@gmail.com

normative:
  RFC4648:
  RFC5198: NET-UNICODE
  RFC6838:
  RFC7030: EST
  RFC8259:
  RFC8610: CDDL
  RFC8951:
  RFC9110:
  RFC9180: HPKE
  RFC9334: RATS
  RFC9741:

informative:
  ATTESTATION-FRESHNESS: I-D.ietf-lamps-attestation-freshness
  CSR-ATTEST: I-D.ietf-lamps-csr-attestation
  HPKE-PQ: I-D.ietf-hpke-pq
  INTERACTION-MODELS: I-D.ietf-rats-reference-interaction-models
  TACRA: I-D.novak-rats-tacra
  WIMSE: I-D.ietf-wimse-workload-creds
  RFC5280:
  RFC6585:
  RFC7519:
  RFC8792:
  RFC9148:
  RFC9457:
  TWISIGDef:
    -: TWISIGDef
    target: https://github.com/confidential-computing/twi/blob/main/TWI_Definitions.md
    title: Trustworthy Workload Identity (TWI) Special Interest Group - Definitions
    author:
      org: Confidential Computing Consortium Trustworthy Workload Identity SIG
  TWISIGReq:
    -: TWISIGReq
    target: https://github.com/confidential-computing/twi/blob/main/TWI_Requirements.md
    title: Trustworthy Workload Identity (TWI) Special Interest Group - Requirements
    author:
      org: Confidential Computing Consortium Trustworthy Workload Identity SIG

...

--- abstract

This document specifies extensions to Enrollment over Secure Transport (EST) that realize the Trustworthy Acquisition of Credentials via Remote Attestation (TACRA) architecture.
Remote Attestation Procedures (RATS) are used as an authorization input for workload credential provisioning.

Two modes are defined:

1. Enrollment: the Attester submits a PKCS#10 CSR and Evidence.
  A Credential Authority, as RATS Relying Party, authorizes issuance from Attestation Results and binds the credential to the CSR key.
2. Retrieval: the Attester submits Evidence that includes a Credential Encryption Key (CEK).
  A Secret Vault, as RATS Relying Party, releases an existing credential bundle with secrets encrypted to CEKpub.

These extensions add EST resources for a two-leg exchange: optional `attest-initiate`, followed by either `attest-enroll` or `attest-retrieve`.

This memo is informational and intended to support discussion and implementation experience.
It is not a completed interoperability specification.

--- middle


# Introduction {#intro}

EST ({{!RFC7030}}) defines an HTTPS-based protocol for certificate enrollment and management, typically between an EST Client and an EST Server acting as an interface to a Credential Authority.
In modern environments (e.g., cloud, containers, confidential computing), workloads often lack pre-provisioned credentials and require issuance based on runtime properties.
Zero trust environments place additional restrictions limiting which parties have access to secrets and credentials.
This means that EST Clients and Servers may not be trusted to handle such restricted information in plaintext.

RATS ({{!RFC9334}}) defines an architecture and roles for Remote Attestation.
This document extends EST to match the TACRA {{TACRA}} architecture: the Attester generates keys, Evidence, and CSRs; the EST Client and EST Server are conduits that carry them to a Verifier and a RATS Relying Party (RRP) ({{INTERACTION-MODELS}}, Section 10 of {{RFC9334}}, {{ATTESTATION-FRESHNESS}}).
The RRP in this case is either a Secret Vault, where pre-provisioned credentials are stored, or a Credential Authority capable of creating new ones.

Two modes are defined:

1. Enrollment: issuance of a fresh credential bound to a workload-generated Credential Signing Key (CSK)
2. Retrieval: release of a shared credential bundle, with secrets encrypted to an attester-supplied Credential Encryption Key (CEK)


# Conventions and Definitions

{::boilerplate bcp14-tagged}

## RATS Entities

* Attester: the workload instance producing Evidence
* Verifier: the component that appraises Evidence and produces Attestation Results
* RATS Relying Party (RRP): consumes Attestation Results to make an authorization decision; in the context of this document, the authorization decision pertains to issuing new or releasing existing credentials to the Attester

## TACRA Entities

* CAS: Credential Acquisition System
* RATS-Unaware Relying Party (RUP): authenticates the Attester using credentials issued by or retrieved from the RRP

## EST Entities

* EST Client: TACRA CAS Client for EST.
  Renders Attester payloads as EST requests, and EST Server responses as payloads to the Attester.
* EST Server: TACRA CAS Server for EST.
  Forwards Freshness Handles, Evidence, Attestation Results, CSRs, and encrypted material between the EST Client, the Verifier, and a RATS Relying Party (Credential Authority or Secret Vault).

## Artifacts

* Evidence: attestation evidence produced by the Attester
* Attestation Results: RATS Verifier output
* CSR: PKCS#10 certification request
* PoP: proof-of-possession of the private key corresponding to the CSR public key
* CEK: Credential Encryption Key; when used, CEKpub is carried in Evidence, the response is encrypted to CEKpub
* Credential Bundle: the plaintext the Secret Vault seals (Section "Sealing the Released Credential" of {{TACRA}}): credential items with their attributes, and metadata
* Container: the sealed object that carries a Credential Bundle to the Attester, the EncryptedCredentialBundle of that section, which this profile returns as the response of `attest-retrieve` ({{bundle}})
* Credential Hint: optional, implementation-defined information supplied by the Attester about the credential it expects.
  The Credential Authority or Secret Vault MAY use the hint, ignore it, or reject the request.
  The hint does not authorize issuance or release.
* Freshness Kind: the recency method, one of `absent-timestamp`, `absent-none`, `absent-epoch`, `present-nonce` or `present-epoch` ({{TACRA}})
* Freshness Handle: the value `attest-initiate` returns for `present-nonce` and `present-epoch` ({{TACRA}}, {{INTERACTION-MODELS}})
* Freshness element: the octets the binding digest covers ({{TACRA}}): the Freshness Handle, the Attester's timestamp, a locally held epoch marker, or nothing for `absent-none`.
  On `attest-enroll` and `attest-retrieve` it is the `handle` member, when present


# Architecture

The EST encoding is the same in the Passport model and in the Background Check model.
The Attester does not talk to the Verifier and does not hold Attestation Results (Design Goal 8 of {{TACRA}}).
This profile uses the names of {{TACRA}}:

* Passport: the EST Server forwards Evidence to the Verifier and forwards the Attestation Results to the Credential Authority or Secret Vault.
* Background Check: the EST Server forwards Evidence to the Credential Authority or Secret Vault, which obtains the Attestation Results by contacting the Verifier itself.

In {{RFC9334}}, the Passport model is where the Attester obtains the Attestation Results from the Verifier and sends them to the Relying Party.
Under TACRA, the Attester always uses the Background Check model.
The difference between the two models is whether the EST Server or the RATS Relying Party obtains the Attestation Results from the Verifier.
Who originates a Freshness Handle, the Verifier or the RATS Relying Party, is independent of that split ({{TACRA}}).
Only the Passport model is illustrated.

Both models use two EST legs: optional `attest-initiate` ({{attest-initiate}}), followed by either `attest-enroll` ({{attest-enroll}}) or `attest-retrieve` ({{attest-retrieve}}).
Note that `attest-initiate` is optional: in cases where the Attester can know with certainty which Freshness Kind to use (and that the Freshness Kind is not either `present-nonce` or `present-epoch`), whether to ask for new or existing credentials, as well as which ciphers the RRP expects, it can be omitted.

Neither EST Client nor EST Server has a RATS role.
Both are subject to the following restrictions:

* MUST NOT generate keys, Evidence, or CSRs
* MUST NOT mint `present-nonce` or `present-epoch` Freshness Handles
* MUST NOT appraise Evidence or Attestation Results
* MUST NOT authorize credential issuance or release.
  Correlating a Handle with the `attest-initiate` that returned it is not authorization.
  Deciding on the Credential Type or the Credential Hint is, and belongs to the RATS Relying Party.

## Attested Enrollment Mode

~~~~ ascii-art
{::include attested_enrollment.txt}
~~~~
{: #fig-enroll title="Attested Enrollment Mode (Passport)"}

1. Attester initiates Remote Attestation
2. EST Client forwards to EST Server (`attest-initiate`)
3. If Freshness is required: EST Server obtains Freshness from the Verifier or RATS Relying Party and returns it via the EST Client
4. Attester generates CSK, CSR, and Evidence bound to the CSR and Freshness
5. EST Client POSTs CSR and Evidence (`attest-enroll`)
6. EST Server forwards Evidence to the Verifier
7. EST Server forwards CSR and Attestation Results to the Credential Authority, which verifies PoP and authorizes issuance; the credential is returned to the Attester via the EST Client

## Attested Retrieval Mode

~~~~ ascii-art
{::include attested_retrieval.txt}
~~~~
{: #fig-retrieve title="Attested Retrieval Mode (Passport)"}

1. Attester initiates Remote Attestation
2. EST Client forwards to EST Server (`attest-initiate`)
3. If Freshness is required: EST Server obtains Freshness from the Verifier or RATS Relying Party and returns it via the EST Client
4. Attester generates CEK and Evidence including CEKpub, bound to Freshness
5. EST Client POSTs Evidence (`attest-retrieve`)
6. EST Server forwards Evidence to the Verifier
7. EST Server forwards Attestation Results to the Secret Vault, which seals the matching Credential Bundle to CEKpub in a container and signs it.
  The EST Server, through the EST Client, returns that container to the Attester, which verifies the associated data and container signature before decrypting it with CEKpri.


# Protocol Overview

Three new EST operations are added under the EST well-known prefix (Section 3.2.2 of {{RFC7030}}):

1. `/.well-known/est/attest-initiate`
2. `/.well-known/est/attest-enroll`
3. `/.well-known/est/attest-retrieve`

They sit beside the operations of {{RFC7030}}.
An EST Server that uses the optional path segment of Section 3.2.2 of {{RFC7030}}, `/.well-known/est/arbitraryLabel1/simpleenroll` for instance, MUST offer the `attest-*` operations under that segment as well, `/.well-known/est/arbitraryLabel1/attest-initiate` and likewise for the other two.
As that section requires, it serves them without the segment too.
The label MUST NOT be `attest-initiate`, `attest-enroll` or `attest-retrieve`.
The segment selects the Credential Authority or Secret Vault the EST Server uses, as it selects a CA in {{RFC7030}}.
It is not the Target, which stays the `target` query parameter or member ({{TACRA}}).
For `attest-*` the client uses the same segment it uses for `simpleenroll` at that issuer.
Example exchanges are in {{examples}}.
They support TACRA Initiate-Credential-Acquisition, Enroll-Credential, and Retrieve-Credential {{TACRA}} commands, encoded with EST semantics.

All exchanges MUST use HTTPS as required by {{RFC7030}}.
EST Server authentication via TLS is REQUIRED.


# Resources and Methods

## attest-initiate {#attest-initiate}

The first leg of both modes is where the Attester initiates Remote Attestation by invoking the EST Client.

* Method: GET
* Request: no body; query parameters `target` (REQUIRED) and `credential_type` and `credential_hint` (OPTIONAL)
* Success: 200 OK
* Response: AttestationInitiationResponse ({{initiation-response}}): Freshness kind, Credential Acquisition Mode (`enroll` or `retrieve`), acceptable ciphers
* Error: 400 when `target` is absent or `credential_type` is not a Credential Type of {{credential-type}}, 404 when the EST Server does not serve that Target, 422 when the RATS Relying Party does not serve that Credential Type for it, 400 or 403 for a Credential Hint the policy does not know or denies ({{errors}})

Query parameters:

* `target`: the Target of Initiate-Credential-Acquisition (Section 5.1 of {{TACRA}}), an octet string.
  In this profile a configured name is UTF-8 in Normalization Form C ({{RFC5198}}), a URI for instance.
  The client percent-encodes that string in the query.
  The EST Server decodes it and compares the octets.
* `credential_type`: the Credential Type the Attester plans to use with this Target ({{credential-type}}).
  If omitted, the EST Server returns the mode and algorithms its policy sets for the Target.
  The second leg then MAY omit `credential_type` or name the Credential Type those imply.
  When `attest-initiate` named one, the second leg of the same `present-nonce` exchange MUST name the same Credential Type ({{enrollment-processing}}, {{retrieval-processing}}).
* `credential_hint`: the Credential Hint of Initiate-Credential-Acquisition (Section 5.1 of {{TACRA}}).
  The client percent-encodes the string in the query, as for `target`.
  If omitted, the second leg MAY omit `credential_hint` or name one.
  When `attest-initiate` named one, the second leg of the same `present-nonce` exchange MUST name the same string ({{enrollment-processing}}, {{retrieval-processing}}).

* If the EST Client already knows all the information the Attester needs to proceed, i.e., it is already configured for an absent Freshness kind (`absent-timestamp`, `absent-none`, or `absent-epoch`), and it knows what Credential Acquisition Mode is expected, and which ciphers to use, it MAY complete `attest-initiate` locally and, in that case, MUST NOT contact the EST Server.
* The EST Server, if contacted, obtains the Freshness Kind and Handle, if any, from the configured Verifier or RATS Relying Party and returns that result.
* For `present-nonce`, that GET returns a single-use Handle its originator minted, and the EST Server records it for the correlation of {{enrollment-processing}} and {{retrieval-processing}}, as the nonce resource of {{ATTESTATION-FRESHNESS}} associates its nonce with the next request ({{relationship}}).
* `present-nonce` and `present-epoch` MUST include a Freshness Handle from the party chosen by the EST Server.
  `absent-*` Freshness Kinds carry no Freshness Handle.
* The EST Client forwards the response to the Attester.
* The Attester produces Evidence as the Freshness Kind requires.
* The EST Client then POSTs `attest-enroll` or `attest-retrieve` as the Attester indicates.

A Credential Authority or Secret Vault issues or releases credentials for a Target per its policy for that Target, since the Target only recognizes credentials from an issuer it already trusts.
The Target itself takes no part in this profile: it is the RATS-unaware Relying Party of {{TACRA}}, named in the request and in the binding.
If the second leg fails because a `present-epoch` moved, a `present-nonce` is no longer valid, or the RATS Relying Party changed the array of acceptable algorithms after `attest-initiate` returned it, the Attester retries `attest-initiate`.

## attest-enroll {#attest-enroll}

* Method: POST
* Request: AttestedEnrollmentRequest ({{enrollment-request}}): CSR and Evidence
* Success: 200 OK
* Response: enrollment response as for simpleenroll (Section 4.2.3 of {{RFC7030}})

## attest-retrieve {#attest-retrieve}

* Method: POST
* Request: AttestedRetrievalRequest ({{retrieval-request}}): CEKpub and Evidence
* Success: 200 OK
* Response: EncryptedCredentialBundle ({{bundle}})


# Relationship to Other LAMPS Work {#relationship}

Two LAMPS documents cover parts of the exchange defined here.

{{ATTESTATION-FRESHNESS}} defines a nonce request and response for certificate management protocols, including an EST resource at `/.well-known/est/nonce` (GET, or POST with `application/est-attestation-freshness+json`) whose response carries a `nonce` of 8 to 64 bytes and an OPTIONAL `expiry` in seconds (Section 5.1 of {{ATTESTATION-FRESHNESS}}).
`attest-initiate` ({{attest-initiate}}) is the first leg that returns the Freshness Handle: such a nonce for `present-nonce`, the current epoch marker for `present-epoch`, and none for the `absent-*` kinds.
It returns in addition the Freshness Kind itself, the Credential Acquisition Mode and the acceptable CSK or CEK algorithms ({{initiation-response}}), none of which the nonce resource carries.
A `present-nonce` Handle of this profile is a nonce as {{TACRA}} specifies: 16 to 64 octets, at least 128 bits of entropy, issued once and not reused.
That range lies within the 8 to 64 octets of Section 5.1 of {{ATTESTATION-FRESHNESS}}.
`expires_in` is that document's `expiry`.
That section requires the server to associate the nonce with the subsequent request.
This profile does so by correlating the Handle with the `attest-initiate` that returned it, in the server processing of both modes, and by the RATS Relying Party's recomputation of the digest that carries the Handle ({{est-binding}}).
It does not use a TLS session or a cookie for that: either would bind the EST Client, the conduit, and not the Attester.
A request of this profile takes no nonce length: the Handle reaches the Evidence through the digest, so no platform needs a Handle of a particular size.
An EST Server MAY offer both resources.
They are not interchangeable: a nonce returned by the nonce resource is not a Freshness Handle of this profile, and `attest-enroll` and `attest-retrieve` take a Handle from `attest-initiate`, or none for the `absent-*` kinds.

{{CSR-ATTEST}} conveys attestations inside the CSR, in its `id-aa-attestation` attribute.
It makes the Certification Authority or Registration Authority that processes the CSR responsible for ensuring that the binding between those attestations and the CSR's public key has been validated (Section 6.1 of {{CSR-ATTEST}}).
This profile conveys the Evidence that carries the binding of {{TACRA}} beside the CSR, in the AttestedEnrollmentRequest ({{enrollment-request}}).
That Evidence is produced over the digest of {{est-binding}}, which includes the finished CSR, so it cannot travel inside it, and {{CSR-ATTEST}} does not replace it.
Evidence beside the CSR is what this profile requires.
Attestations in the CSR as well, per {{CSR-ATTEST}}, are a second attestation, optional, about properties of the CSR key that this digest does not prove, under the rules of {{TACRA}} and of Section 6.1 of {{CSR-ATTEST}}.
Whether a Credential Authority requires them is agreed out of band.
This choice is specific to Enrollment; Retrieval has no CSR and binds Evidence to CEKpub ({{evidence-to-cek}}).


# Media Types and Encodings {#media-types}

The messages of the `attest-*` resources are JSON ({{RFC8259}}), as defined in CDDL ({{RFC8610}}) in {{cddl}}; implementations MUST support this encoding.
A CBOR encoding, for EST over secure CoAP ({{RFC9148}}), is left for future work.
Evidence is an opaque byte string.

As each EST message type has its own media type (Section 3.2.4 of {{RFC7030}}), so does each JSON message of the `attest-*` resources ({{iana}}):

| Resource | Request | Response |
|---|---|---|
| `attest-initiate` | none: a GET, query string, no body | `application/est-attest-initiate+json` |
| `attest-enroll` | `application/est-attest-enroll+json` | `application/pkcs7-mime; smime-type=certs-only`, as simpleenroll |
| `attest-retrieve` | `application/est-attest-retrieve+json` | `application/est-attest-bundle+json` |
{: title="Media types of the attest-* messages"}

A client MUST send a POST of the resource's media type.
An `attest-initiate` GET has no body; the client SHOULD set Accept to `application/est-attest-initiate+json`.
An `attest-initiate` GET for `present-nonce` is not idempotent: each one returns a Handle its originator issued anew, as the nonce resource of {{ATTESTATION-FRESHNESS}} does.
An EST Server responds to a request of another media type with 415 (Unsupported Media Type) and SHOULD name the resource's media type in an Accept header field (Section 15.5.16 of {{RFC9110}}).

## Message Definitions {#cddl}

In the definitions below, a byte string is carried as a text string holding its unpadded base64url encoding (Section 5 of {{RFC4648}}), as the control operator `.b64u` defines it (Section 2.1 of {{RFC9741}}): only characters of the base64url alphabet, no padding, and the bits that encode no octet set to zero.
The group choices tie each member to the Freshness Kinds and modes its description below names: in a response, `handle` and `expires_in` to `present-nonce` and `present-epoch`, `max_age` to `absent-timestamp`, `acceptable_csk` to `enroll` and `acceptable_cek` to `retrieve`; in a request, `handle` to every Freshness Kind but `absent-none`.
The container of `attest-retrieve` is the `encrypted-credential-bundle` of {{TACRA}}, with its plaintext, and is not repeated here.

~~~ cddl
{::include est-attest.cddl}
~~~


# Common Structures

## AttestationInitiationResponse {#initiation-response}

Fields:

* `freshness_kind` (string, REQUIRED): one of the Freshness Kinds of {{TACRA}}
    * `absent-timestamp`: stamp Evidence from a trusted clock
    * `absent-none`: no freshness claim
    * `absent-epoch`: embed an epoch marker already held locally
    * `present-nonce`: single-use Freshness Handle; embed it in Evidence
    * `present-epoch`: current epoch marker as Freshness Handle; embed it in Evidence; retry `attest-initiate` if the epoch moved
* `handle` (bytes, 16 to 64 octets for `present-nonce`, 8 to 64 for `present-epoch`): Freshness Handle, REQUIRED for `present-nonce` and `present-epoch`, and MUST be absent otherwise ({{attest-initiate}}).
  A `present-nonce` Handle is a nonce as {{TACRA}} specifies: 16 to 64 octets, at least 128 bits of entropy, issued once and not reused.
* `expires_in` (integer, OPTIONAL): seconds until a `present-nonce` or `present-epoch` Handle is no longer valid, the `expiry` of {{ATTESTATION-FRESHNESS}}.
  The Handle originator SHOULD NOT set it below 60 seconds ({{TACRA}}).
* `max_age` (integer, OPTIONAL): for `absent-timestamp`, the maximum Evidence age in seconds acceptable to the Verifier or RATS Relying Party
* `mode` (string, REQUIRED): `enroll` or `retrieve`
* `acceptable_cek` (array, REQUIRED when `mode` is `retrieve` and absent otherwise): the CEK suites the Secret Vault accepts, in its order of preference, the most preferred first, tokens of {{alg-tokens}}, at least one
* `acceptable_csk` (array, REQUIRED when `mode` is `enroll` and absent otherwise): the CSK algorithms the Credential Authority accepts, in its order of preference, the most preferred first, tokens of {{alg-tokens}}, at least one
* `acceptable_evidence` (array, OPTIONAL): the Evidence formats the EST Server forwards, each named by its media type ({{alg-tokens}}).
  A request of the second leg MUST name the format of its Evidence in `profile`, one of them.
  When the list is absent, or `attest-initiate` was completed locally, the EST Client sends no `profile`

For `present-nonce`, the Freshness Handle originator MUST ensure uniqueness and MUST correlate the second-leg request with the Handle from this `attest-initiate`.
For `present-epoch`, it checks that the Handle is still the current epoch marker ({{TACRA}}).
The Verifier appraises whether Evidence is bound to a still-valid Freshness Handle.


## The Binding in This Profile {#est-binding}

This profile uses the digest of Section "Binding Credential Keys to Evidence" of {{TACRA}}.
The Attester writes that digest into the user data of its Evidence, the Direct form of that section.
The Verifier reports the value it read.
The Credential Authority or the Secret Vault recomputes the digest from the request and from the array of tokens it accepts for that request, and refuses the request with 400 Bad Request unless the two are equal.

The four octet strings of that construction are, in this profile:

* `freshness`: the freshness element of the request, the octets of `handle`.
  For `present-nonce` and `present-epoch` that is the Freshness Handle `attest-initiate` returned.
  For `absent-epoch` it is the epoch marker the Attester holds.
  For `absent-timestamp` it is the Attester's timestamp, 8 octets, as {{TACRA}} encodes it.
  For `absent-none` it is empty, and `handle` is absent.
* `target`: the octets of the `target` member, the Target octet string of {{TACRA}}, neither recoded nor normalized.
  The member carries the same string as the Target of the `attest-initiate`, on the wire or completed locally.
* `subject`: for Enrollment, the DER encoding of the PKCS#10 CSR, the octets of `csr`.
  For Retrieval, CEKpub as the request carries it, the octets of `cek_pub`, in the encoding of its KEM in Section "Sealing the Released Credential" of {{TACRA}}.
* `ciphers`: the list of {{TACRA}} is the array `acceptable_csk`, for Enrollment, or `acceptable_cek`, for Retrieval, as `attest-initiate` returned it, on the wire or completed locally, in the decreasing order of preference.
  The `name` of each algorithm is its token ({{alg-tokens}}) as ASCII octets, one octet for each character of the token; a token is not recoded or normalized.
  The request does not carry the array: the Credential Authority or the Secret Vault recomputes over the array it accepts for that request.

The digest is SHA-512, as {{TACRA}} sets for user data of 64 octets, which matches REPORT_DATA of AMD SEV-SNP, REPORTDATA of Intel TDX and the Realm challenge of Arm CCA.
A platform whose user data is not 64 octets is outside this document's mandatory method.

The `binding` object ({{cddl}}) carries no octets of its own.
It names the method and the hash:

* `method` (string, REQUIRED): `binding-input`, the construction above and the only method this document defines.
* `hash` (string, REQUIRED): `sha512`.

A Credential Authority or Secret Vault that does not recognize `method` refuses the request with 400 Bad Request.

## Credential Types {#credential-type}

`credential_type`, on `attest-initiate` and in both requests, takes one of the Credential Types of {{TACRA}}, which this profile uses as follows:

* `x509`: an X.509 certificate ({{RFC5280}}).
  Enrollment mints one.
  Retrieval MAY return one that was issued before.
* `wic`: a WIMSE Workload Identity Certificate (Section 6.1 of {{WIMSE}}), an X.509 certificate whose Workload Identifier is its one URI SubjectAltName.
  Enrollment mints one, and the Credential Authority sets the Workload Identifier under its policy, as it sets the subject names of any certificate it issues.
  Retrieval MAY return one that was issued before.
* `wit`: a WIMSE Workload Identity Token ({{WIMSE}}).
  Retrieval only.
* `jwt`: a JSON Web Token used as a bearer token ({{RFC7519}}).
  Retrieval only.
* `api-key`: an API key.
  Retrieval only.
* `psk`: a pre-shared symmetric key.
  Retrieval only.

`attest-enroll` mints `x509` or `wic`.
A `credential_type` other than these on `attest-enroll` is a Credential Type the RATS Relying Party does not serve, and the request is refused with 422 Unprocessable Content ({{errors}}).
When `credential_type` is absent, on `attest-enroll` and on `attest-retrieve` alike, the client takes what the RATS Relying Party issues or releases under its policy.
A client that needs a Credential Type names it.
`attest-retrieve` MAY carry any Credential Type above.
The Secret Vault selects what it releases from the Attestation Results, its policy and the Credential Hint.
Where the request names a `credential_type`, it releases that Credential Type or refuses the request.
A Credential Type the RATS Relying Party does not serve is refused with 422 Unprocessable Content, and the response names the Credential Types it serves for that `target` ({{errors}}).
The RATS Relying Party appraises the Evidence, or takes the Attestation Results, before it applies its policy to the Credential Type: a request whose attestation failed is refused with 403 Forbidden whatever its `credential_type` ({{errors}}).
A `credential_type` that is not a Credential Type of this section is refused with 400 Bad Request.


## Protocol Tokens {#alg-tokens}

`acceptable_csk`, `acceptable_cek` and `acceptable_evidence` are arrays of ASCII tokens, and `profile` is one such token.
This document defines them.
Further tokens, for other CSK algorithms, digests and user data of another size, are left for a later revision.

CSK algorithms, for Enrollment:

* `ecdsa-p256-sha256`: ECDSA on P-256 with SHA-256, the signature of the CSR.
  Implementations MUST support it.
* `ecdsa-p384-sha384`: ECDSA on P-384 with SHA-384, the signature of the CSR, which a Credential Authority MAY offer.

CEK suites, for Retrieval: the HPKE suites of the container of {{TACRA}}, each named by its KEM, its KDF and its AEAD as the HPKE registries name them ({{RFC9180}}), joined with `+`:

* `DHKEM(P-256, HKDF-SHA256)+HKDF-SHA256+AES-256-GCM`: the mandatory suite of {{TACRA}}.
  Implementations MUST support it.
* `MLKEM768-P256+HKDF-SHA256+AES-256-GCM`: the suite with the hybrid KEM of {{HPKE-PQ}}, which a Secret Vault MAY offer where a released secret must stay confidential against a later quantum computer.

A Credential Authority or Secret Vault names in `acceptable_csk` or `acceptable_cek` the tokens it accepts, in its order of preference, the most preferred first.
The Attester generates its key for the first token of the array that it supports, and does not continue the exchange when it does not support any of them ({{TACRA}}).

Evidence formats: the media type of the Evidence, in the format the Verifier recognizes, for example `application/vnd.veraison.tsm-report+cbor`.

A client MUST NOT use a token the `attest-initiate` response did not list.
A client that completed `attest-initiate` locally gives the Attester the tokens its configuration names, in the order of that configuration.
The request is refused unless that array is the one the RATS Relying Party accepts for that request, token for token and in the same order ({{est-binding}}).

# Attested Credential Acquisition Modes

## Credential Enrollment Mode

### Request: AttestedEnrollmentRequest {#enrollment-request}

Fields:

* target (string, REQUIRED): the Target of Enroll-Credential (Section 5.2 of {{TACRA}})
* freshness_kind (string, REQUIRED): MUST match the preceding `attest-initiate` response, or the configuration under which the EST Client completed `attest-initiate` locally ({{attest-initiate}})
* handle (bytes): the freshness element ({{est-binding}}) - REQUIRED when `freshness_kind` is not `absent-none` and MUST be absent otherwise.
  For `present-nonce` and `present-epoch` it MUST equal the Freshness Handle returned by `attest-initiate`.
  For `absent-timestamp` it is the 8-octet timestamp and for `absent-epoch` the locally held epoch marker.
  Its size is 16 to 64 octets for `present-nonce`, 8 to 64 for `present-epoch` and `absent-epoch`, and 8 for `absent-timestamp` ({{cddl}}).
* csr (bytes, REQUIRED): DER-encoded PKCS#10 CSR
* evidence (bytes, REQUIRED): MUST be bound to the Freshness returned by `attest-initiate`, if any
* profile (string, OPTIONAL): the media type of `evidence`, one of the `acceptable_evidence` of the `attest-initiate` ({{initiation-response}}).
  It MUST be absent when that response carried no `acceptable_evidence` or `attest-initiate` was completed locally, and MUST be one of the listed tokens otherwise.
  The EST Server refuses another value with 415 Unsupported Media Type, as a format it does not accept.
  If absent, the EST Server forwards the Evidence as it is, and the Verifier recognizes its format.
  A format the EST Server does not accept is refused with 415 Unsupported Media Type.
* binding (object, REQUIRED): declares how the CSR key is bound to Evidence
* credential_type (string, OPTIONAL): `x509` or `wic` ({{credential-type}}).
  If absent, the client takes what the Credential Authority mints.
  When the `attest-initiate` of a `present-nonce` exchange named a `credential_type`, this member MUST carry the same Credential Type ({{enrollment-processing}}).
* credential_hint (string, OPTIONAL): Credential Hint supplied by the Attester; the Credential Authority MAY use it, ignore it, or reject the request.
  When the `attest-initiate` of a `present-nonce` exchange named a `credential_hint`, this member MUST carry the same string ({{enrollment-processing}}).

### Response (Success)

On success, the EST Server returns the enrollment response produced by the Credential Authority, as for simpleenroll in {{RFC7030}}.

### Key Binding and PoP Requirements {#key-binding}

1. PoP: The Credential Authority MUST verify possession of the CSR private key.
2. Evidence-to-CSR, Evidence-to-Target and Evidence-to-Freshness: the Evidence MUST carry the digest of {{est-binding}}, the binding of Section "Binding Credential Keys to Evidence" of {{TACRA}}, with the DER-encoded CSR as its subject.
  As that section requires, the Verifier reports the bound value in the Attestation Results, and the Credential Authority recomputes it from the request and from the array of `acceptable_csk` it accepts, and refuses the request with 400 Bad Request on a mismatch.
  A substituted CSR, Target or freshness element fails that check, as does a changed array.

The `binding` object ({{cddl}}) is as {{est-binding}} defines it.

### Enrollment Server Processing {#enrollment-processing}

Upon receiving AttestedEnrollmentRequest, the EST Server MUST:

1. Validate syntax, media type, and size limits.
2. Check that a Credential Authority serves this `target`, and that the `mode` the EST Server's configuration sets for it, which `attest-initiate` reports ({{initiation-response}}), is `enroll`.
  Refuse the request with 400 Bad Request when a Secret Vault serves them.
3. For `present-nonce`, correlate `handle` with the `attest-initiate` that returned it.
  Refuse the request with 400 Bad Request when no `attest-initiate` returned this Handle, when it has expired or was used before, or when its `target` or `freshness_kind` differ from the corresponding `attest-initiate`.
  Refuse it likewise when that `attest-initiate` named a `credential_type` and the request omits it or names another Credential Type, or named a `credential_hint` and the request omits it or names another string.
  A request MAY name a `credential_type` its `attest-initiate` omitted, the one the mode and the algorithms returned imply.
  A request MAY name a `credential_hint` its `attest-initiate` omitted.
  A `present-nonce` Handle is single-use.
  For `present-epoch`, `handle` is the epoch marker that every `attest-initiate` of the epoch returned for this `target`, and it serves all requests during that epoch.
  Refuse the request with 400 Bad Request when the marker has moved.
  For the `absent-*` Freshness Kinds no Handle was returned, and the RATS Relying Party checks the freshness element under the Freshness Kind its policy sets for the Target ({{TACRA}}).
  For `present-epoch` and the `absent-*` Freshness Kinds the EST Server does not correlate `credential_type` or `credential_hint` and forwards them to the RATS Relying Party, which decides under its policy ({{credential-type}}).
  This correlation keeps the two legs of one exchange together at the EST Server.
  It is not authorization: the Credential Authority takes the Freshness Kind from its policy for the Target, recomputes the digest and decides ({{TACRA}}).
4. Passport: forward Evidence to the Verifier and obtain Attestation Results.
  Background Check: skip this step; the Credential Authority obtains Attestation Results itself.
5. Forward the CSR and Attestation Results (Passport) or the CSR and Evidence (Background Check) to the Credential Authority, which verifies PoP and authorizes issuance.
  It refuses a request whose attestation failed with 403 Forbidden before it considers the `credential_type`, and a Credential Type it does not serve for the `target` with 422 Unprocessable Content ({{errors}}).
6. Return the Credential Authority's enrollment response.

The Credential Authority MUST NOT mint identities (e.g., DNS names) beyond policy for the attested identity context.

## Credential Retrieval Mode

### Request: AttestedRetrievalRequest {#retrieval-request}

Fields:

* target (string, REQUIRED): the Target of Retrieve-Credential (Section 5.3 of {{TACRA}})
* freshness_kind (string, REQUIRED): MUST match the preceding `attest-initiate` response, or the configuration under which the EST Client completed `attest-initiate` locally ({{attest-initiate}})
* handle (bytes): the freshness element ({{est-binding}}) - REQUIRED when `freshness_kind` is not `absent-none` and MUST be absent otherwise.
  For `present-nonce` and `present-epoch` it MUST equal the Freshness Handle returned by `attest-initiate`.
  For `absent-timestamp` it is the 8-octet timestamp and for `absent-epoch` the locally held epoch marker.
  Its size is 16 to 64 octets for `present-nonce`, 8 to 64 for `present-epoch` and `absent-epoch`, and 8 for `absent-timestamp` ({{cddl}}).
* evidence (bytes, REQUIRED) -- MUST include CEKpub; MUST be bound to the Freshness returned by `attest-initiate`, if any
* cek_pub (bytes, REQUIRED): CEKpub in the encoding of its KEM in Section "Sealing the Released Credential" of {{TACRA}}, to which the Secret Vault seals the bundle
* profile (string, OPTIONAL): the media type of `evidence`, one of the `acceptable_evidence` of the `attest-initiate` ({{initiation-response}}).
  It MUST be absent when that response carried no `acceptable_evidence` or `attest-initiate` was completed locally, and MUST be one of the listed tokens otherwise.
  The EST Server refuses another value with 415 Unsupported Media Type, as a format it does not accept.
  If absent, the EST Server forwards the Evidence as it is, and the Verifier recognizes its format.
  A format the EST Server does not accept is refused with 415 Unsupported Media Type.
* binding (object, REQUIRED): declares how CEKpub is bound to Evidence
* credential_type (string, OPTIONAL): one of the Credential Types of {{credential-type}}.
  If absent, the client takes what the Secret Vault releases.
  When the `attest-initiate` of a `present-nonce` exchange named a `credential_type`, this member MUST carry the same Credential Type ({{retrieval-processing}}).
* credential_hint (string, OPTIONAL): Credential Hint supplied by the Attester; the RATS Relying Party (Secret Vault or Credential Authority) MAY use it, ignore it, or reject the request.
  When the `attest-initiate` of a `present-nonce` exchange named a `credential_hint`, this member MUST carry the same string ({{retrieval-processing}}).

### Evidence-to-CEK Binding {#evidence-to-cek}

The Evidence MUST carry the digest of {{est-binding}} with the octets of `cek_pub` as its subject.
As Section "Binding Credential Keys to Evidence" of {{TACRA}} requires, the Verifier reports the bound value in the Attestation Results, and the Secret Vault recomputes it from the request and from the array of `acceptable_cek` it accepts, and denies release with 400 Bad Request on a mismatch.
The `binding` object is as {{est-binding}} defines it.

### Credential Group ID Determination {#group-id}

The Secret Vault maps Attestation Results to a credential group, as {{TACRA}} requires: stable for replica workloads, and distinct across security domains, tenants and the credentials it releases.
The mapping is the Secret Vault's policy.
This profile does not specify the construction of `group_id`, and different Secret Vaults need not compute the same value.
`credential_hint` MAY select among the credentials the policy allows for the attested context and MUST NOT enlarge that set.
A Credential Hint the policy does not know is ignored, or the request is refused with 400 Bad Request.
The `group_id` the container carries ({{bundle}}) is the one the Secret Vault chose, an opaque string to everyone else.

### Response: EncryptedCredentialBundle {#bundle}

The EST Server returns the container the Secret Vault produced, the `encrypted-credential-bundle` of Section "Sealing the Released Credential" of {{TACRA}}, as the body of media type `application/est-attest-bundle+json`.
The EST Client and the EST Server MUST treat it as opaque.
That section specifies the container: its members, its suites, the `info` and the associated data of its HPKE sealing, the Secret Vault's container signature, and its plaintext, the Credential Bundle.
In its `aad`, `target` is the base64url of the Target octets of the request, the octets of the `target` member of {{attest-retrieve}}.
This profile adds nothing to it.
The Secret Vault names in `acceptable_cek` the ciphers it accepts ({{alg-tokens}}), the mandatory suite of {{TACRA}} among them, and the Attester generates its CEK for the first of them that it supports.

The Attester proceeds as {{TACRA}} requires: before opening `ciphertext` with CEKpri, it checks that `aad` names its Target, its freshness element and its Credential Hint, checks the suite, and (when Secret Vault verification material is configured, as required when releasing secrets) verifies `signature` over `sig_input` against its attested Secret Vault public keys or PKIX trust anchors and identity constraints.
It MUST refuse the container otherwise.
Only after those checks pass does the Attester unseal `ciphertext` with CEKpri; when no verification material is configured (unauthenticated Retrieval), it refuses any secret item in the unsealed bundle ({{TACRA}}, {{security}}).

### Retrieval Server Processing {#retrieval-processing}

Upon receiving AttestedRetrievalRequest, the EST Server MUST:

1. Validate syntax, media type, and size limits.
2. Check that a Secret Vault serves this `target`, and that the `mode` the EST Server's configuration sets for it, which `attest-initiate` reports ({{initiation-response}}), is `retrieve`.
  Refuse the request with 400 Bad Request when a Credential Authority serves them.
3. For `present-nonce`, correlate `handle` with the `attest-initiate` that returned it, as in Enrollment.
  Refuse the request with 400 Bad Request when no `attest-initiate` returned this Handle, when it has expired or was used before, or when its `target` or `freshness_kind` differ from the corresponding `attest-initiate`.
  Refuse it likewise when that `attest-initiate` named a `credential_type` and the request omits it or names another Credential Type, or named a `credential_hint` and the request omits it or names another string.
  A request MAY name a `credential_type` its `attest-initiate` omitted, the one the mode and the algorithms returned imply.
  A request MAY name a `credential_hint` its `attest-initiate` omitted.
  A `present-nonce` Handle is single-use.
  For `present-epoch`, `handle` is the epoch marker that every `attest-initiate` of the epoch returned for this `target`, and it serves all requests during that epoch.
  Refuse the request with 400 Bad Request when the marker has moved.
  For the `absent-*` Freshness Kinds no Handle was returned, and the RATS Relying Party checks the freshness element under the Freshness Kind its policy sets for the Target ({{TACRA}}).
  For `present-epoch` and the `absent-*` Freshness Kinds the EST Server does not correlate `credential_type` or `credential_hint` and forwards them to the RATS Relying Party, which decides under its policy ({{credential-type}}).
  This correlation keeps the two legs of one exchange together at the EST Server.
  It is not authorization: the Secret Vault takes the Freshness Kind from its policy for the Target, recomputes the digest and decides ({{TACRA}}).
4. Passport: forward Evidence to the Verifier and obtain Attestation Results.
  Background Check: skip this step; the Secret Vault obtains Attestation Results itself.
5. Forward Attestation Results (Passport) or Evidence (Background Check) to the Secret Vault, which computes group_id, authorizes, fetches the bundle, seals it to CEKpub, and signs the container ({{bundle}}).
  It refuses a request whose attestation failed with 403 Forbidden before it considers the `credential_type`, and a Credential Type it does not serve for the `target` with 422 Unprocessable Content ({{errors}}).
6. Return the EncryptedCredentialBundle produced by the Secret Vault.

A variant in which the EST Server receives a plaintext secret from the Secret Vault and seals it to CEKpub itself is not permitted: it would expose the secret to the EST Server ({{TACRA}}).


# Error Handling {#errors}

An error response carries one of the status codes below, and a human-readable body of media type `text/plain`, as a simpleenroll error does (Section 4.2.3 of {{RFC7030}}, updated by Section 5.1 of {{RFC8951}}):

* 400 Bad Request: a request that does not match its definition ({{cddl}}), or an `attest-initiate` with no `target`.
  A `credential_type` that is not a Credential Type of {{credential-type}}.
  A `present-nonce` request that omits `credential_type`, or names another Credential Type, when its `attest-initiate` named one.
  A `present-nonce` request that omits `credential_hint`, or names another string, when its `attest-initiate` named one.
  A binding digest that does not recompute ({{est-binding}}).
  A `present-nonce` Handle that no `attest-initiate` returned, that has expired or was used before, or a `present-epoch` marker that has moved.
  A Credential Hint the policy does not know and does not ignore.
  A `present-nonce` request whose `target` or `freshness_kind` differs from the `attest-initiate` that returned its Handle, or a request to the resource of the other `mode` ({{enrollment-processing}}, {{retrieval-processing}}).
* 401 Unauthorized: missing/invalid authentication required by deployment policy
* 403 Forbidden, forwarded from the RATS Relying Party: attestation failed, or its policy denies the enrollment or retrieval, the Credential Hint included.
  Attestation is how the Attester authenticates, so this refusal comes before the ones of 422 and of 400 for a Credential Hint: the RATS Relying Party appraises the Evidence, or takes the Attestation Results, before it applies its policy to the request.
* 404 Not Found: a `target` the EST Server does not serve (Section 15.5.5 of {{RFC9110}}: the query is part of the target URI, and a request of the second leg names the same `target`)
* 413 Content Too Large: a request larger than the server takes (Section 15.5.14 of {{RFC9110}})
* 415 Unsupported Media Type: a request not of the resource's media type ({{media-types}}), or Evidence of a format that is not accepted, a `profile` the `attest-initiate` response did not list among them
* 422 Unprocessable Content (Section 15.5.21 of {{RFC9110}}): a Credential Type the RATS Relying Party does not serve for the `target`, at `attest-initiate` and on the second leg alike; the body names the Credential Types it serves for that `target`
* 429 Too Many Requests: rate limiting (Section 4 of {{RFC6585}})
* 500 Internal Server Error: internal error
* 502 Bad Gateway: the RATS Relying Party did not answer, or answered with a message the EST Server cannot pass on
* 503 Service Unavailable: the Verifier is unavailable

A client acts on the status code.
A machine-readable body ({{RFC9457}}) is left for a revision in which a client needs the reason.

Error bodies MUST NOT leak sensitive attestation details.
Servers MAY provide a correlation identifier for debugging.


# Security Considerations {#security}

## Specific to Attested Enrollment Mode

* Key Substitution: attestation success is not sufficient without Evidence-to-CSR binding and PoP
* Identity Over-Issuance: Credential Authority policy must constrain subject/SAN to the attested identity context

## Specific to Attested Retrieval Mode

* Shared Signing Key distribution: If the credential bundle includes a private signing key shared across replicas, compromise of one replica compromises the group. This mode SHOULD be restricted to environments where unwrap and key use are strongly protected.
* Non-Exportability Requirements: Deployments that transport a signing key SHOULD require Evidence to attest that CEKpri is non-exportable and that decryption/unwrapping occurs only within an approved protected environment (e.g., TEE/TPM-sealed key usage).
* Origin of the container: the EST Client and the EST Server saw CEKpub and could try to seal a container of their own to it, or return a Secret Vault's container from another request.
  As {{TACRA}} specifies, the Secret Vault signs the container (binding `cek_pub` into `sig_input`) when releasing secrets, and the Attester verifies `signature` against attested Secret Vault verification material before unsealing `ciphertext` with CEKpri.
  A container forged by the EST Client or the EST Server fails signature verification because neither possesses the Secret Vault's container-signing key; a container from another request fails step 1 if its `aad` differs, fails signature verification on `cek_pub` when its `aad` matches and verification material is configured, and fails to unseal under CEKpri in either case.
  Unauthenticated Retrieval (omitting `signature` and verification material) MUST NOT be used for secrets; the Trust Model of {{TACRA}} covers unattested verification material and clock-dependent {{RFC5280}} validation.
* Attribution: Shared keys eliminate per-instance attribution.
  If accountability is required, consider per-instance keys with identical identity claims, or a centralized signing service.

## Common to Both Modes

* Freshness: the Freshness Kinds and the freshness element are those of {{TACRA}}, built on the recency methods of Section 10 of {{RFC9334}}.
  A `present-*` Handle comes from the Verifier or the RATS Relying Party, a timestamp from the Attester's clock, and an epoch marker from a local hold or a returned Handle.
  Evidence MUST carry the freshness element in the binding ({{est-binding}}).
  The originator of a Handle MUST reject `present-nonce` reuse and a stale `present-epoch`.
* Evidence and Attestation Results: the EST Client and the EST Server see Evidence and, in the Passport model, Attestation Results in plaintext (Section 12.2 of {{RFC9334}}, the Trust Model of {{TACRA}}).
  A retrieved secret stays inside the EncryptedCredentialBundle ({{bundle}}), an enrolled certificate is public, and CSKpri and CEKpri never leave the Attester.
* Channel binding: the digest of {{est-binding}} binds no TLS session and no Credential Authority or Secret Vault.
  It binds the Target name, so an EST Server can relay the exchange to another RATS Relying Party that serves the same Target, and that party recomputes the same digest.
  For authenticated Retrieval, the EST Server's choice of Secret Vault is bounded by the attested Secret Vault verification keys or PKIX trust anchors and identity constraints the Attester holds ({{TACRA}}).
  What it obtains, and that Evidence can reach any RATS Relying Party, is in the Trust Model of {{TACRA}}.
  A TLS channel binding would have to reach the Attester from the EST Client, which this architecture does not assume (Design Goal 8 of {{TACRA}}), so this profile puts none in the Evidence.
* Downgrade of an algorithm: `acceptable_csk` and `acceptable_cek` reach the Attester through the EST Server and the EST Client, which can remove tokens from the array or reorder it.
  The digest of {{est-binding}} covers the array as the Attester received it, and the RATS Relying Party recomputes it over the array it accepts, so a request made under a changed array is refused (the Trust Model of {{TACRA}}).
  That holds for an `attest-initiate` completed locally as well: the array then comes from the configuration of the EST Client.
* Client authentication: {{TACRA}} leaves the authentication of the EST Client to the EST Server to profiles.
  This profile requires none for the `attest-*` resources: Remote Attestation authenticates the Attester, and the EST Client holds no credential of its own.
  A deployment MAY require TLS client authentication on them, as on simpleenroll (Section 3.3 of {{RFC7030}}).
  An EST Server that returns `present-nonce` Handles on an unauthenticated `attest-initiate` SHOULD rate-limit those requests and cap the Handles outstanding per client.
* The channels from the EST Server to the Verifier and to the Credential Authority or Secret Vault MUST provide integrity, authenticity, and replay protection.
* The EST Server SHOULD enforce size and rate limits on Evidence.
* The Credential Type and the Credential Hint are not in the binding.
  The RATS Relying Party decides by its policy what it issues or releases for them.
  The EST Server's correlation of a `present-nonce` Handle with its `attest-initiate` only checks that the second leg does not change a `credential_type` or `credential_hint` the `attest-initiate` named, and authorizes nothing ({{TACRA}}).
* If classic EST and attested resources both exist, the RATS Relying Party MUST be able to require attestation.
  The EST Server MUST NOT substitute a classic EST operation for an attested request.

# Privacy Considerations {#privacy}

Evidence can identify the device, its firmware level and the launched software (Section 11 of {{RFC9334}}).
The EST Client, the EST Server, the Verifier and the RATS Relying Party see it.
The Trust Model of {{TACRA}} states what the EST Client and the EST Server read, and a deployment that operates them accepts that exposure.
Error bodies MUST NOT echo Evidence or Attestation Results.

# IANA Considerations {#iana}

The `attest-*` resources are additional services of an EST server (Section 3.2.2 of {{RFC7030}}), under the well-known URI suffix "est" that {{RFC7030}} registered.
No registry of EST operation paths exists, so none is requested.

IANA is requested to register the media types of {{media-types}} in the "Media Types" registry ({{RFC6838}}).

The operation names this document adds are `attest-initiate`, `attest-enroll` and `attest-retrieve`.

## application/est-attest-initiate+json

Type name:
: application

Subtype name:
: est-attest-initiate+json

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: binary

Security considerations:
: See {{security}} of this document.

Interoperability considerations:
: The response of `attest-initiate`.

Published specification:
: This document.

Applications that use this media type:
: EST implementations of the `attest-*` resources of this document.

Fragment identifier considerations:
: The syntax and semantics of fragment identifiers are as specified for "application/json".
At publication of this specification, no fragment identification syntax is defined for "application/json".

Additional information:
: Deprecated alias names for this type: N/A; Magic number(s): N/A; File extension(s): N/A; Macintosh file type code(s): N/A

Person & email address to contact for further information:
: Mark F. Novak <mark.f.novak@jpmchase.com>

Intended usage:
: COMMON

Restrictions on usage:
: N/A

Author:
: See the Authors' Addresses section of this document.

Change controller:
: IESG

## application/est-attest-enroll+json

Type name:
: application

Subtype name:
: est-attest-enroll+json

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: binary

Security considerations:
: See {{security}} of this document.

Interoperability considerations:
: The request of `attest-enroll`; its response is that of simpleenroll.

Published specification:
: This document.

Applications that use this media type:
: EST implementations of the `attest-*` resources of this document.

Fragment identifier considerations:
: The syntax and semantics of fragment identifiers are as specified for "application/json".
At publication of this specification, no fragment identification syntax is defined for "application/json".

Additional information:
: Deprecated alias names for this type: N/A; Magic number(s): N/A; File extension(s): N/A; Macintosh file type code(s): N/A

Person & email address to contact for further information:
: Mark F. Novak <mark.f.novak@jpmchase.com>

Intended usage:
: COMMON

Restrictions on usage:
: N/A

Author:
: See the Authors' Addresses section of this document.

Change controller:
: IESG

## application/est-attest-retrieve+json

Type name:
: application

Subtype name:
: est-attest-retrieve+json

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: binary

Security considerations:
: See {{security}} of this document.

Interoperability considerations:
: The request of `attest-retrieve`; its response is `application/est-attest-bundle+json`.

Published specification:
: This document.

Applications that use this media type:
: EST implementations of the `attest-*` resources of this document.

Fragment identifier considerations:
: The syntax and semantics of fragment identifiers are as specified for "application/json".
At publication of this specification, no fragment identification syntax is defined for "application/json".

Additional information:
: Deprecated alias names for this type: N/A; Magic number(s): N/A; File extension(s): N/A; Macintosh file type code(s): N/A

Person & email address to contact for further information:
: Mark F. Novak <mark.f.novak@jpmchase.com>

Intended usage:
: COMMON

Restrictions on usage:
: N/A

Author:
: See the Authors' Addresses section of this document.

Change controller:
: IESG

## application/est-attest-bundle+json

Type name:
: application

Subtype name:
: est-attest-bundle+json

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: binary

Security considerations:
: See {{security}} of this document.

Interoperability considerations:
: The response of `attest-retrieve`, the EncryptedCredentialBundle ({{bundle}}).
  The JSON object is the `encrypted-credential-bundle` that {{TACRA}} specifies.

Published specification:
: This document.

Applications that use this media type:
: EST implementations of the `attest-*` resources of this document.

Fragment identifier considerations:
: The syntax and semantics of fragment identifiers are as specified for "application/json".
At publication of this specification, no fragment identification syntax is defined for "application/json".

Additional information:
: Deprecated alias names for this type: N/A; Magic number(s): N/A; File extension(s): N/A; Macintosh file type code(s): N/A

Person & email address to contact for further information:
: Mark F. Novak <mark.f.novak@jpmchase.com>

Intended usage:
: COMMON

Restrictions on usage:
: N/A

Author:
: See the Authors' Addresses section of this document.

Change controller:
: IESG

--- back

# Example Messages {#examples}

These examples are informative.
They are exchanges recorded on 29 October 2026 between an EST Client and an EST Server that implement this profile, on an AMD SEV-SNP guest, with the mandatory CEK suite.
The Targets, the Handles and the structures are as they crossed the wire, with long base64url values shortened to their first 24 characters and marked `...`.
An EST Server that uses a path segment of Section 3.2.2 of {{RFC7030}} serves the same resources under it, `/.well-known/est/arbitraryLabel1/attest-initiate` for instance.
The Host header names the EST Server as this document's examples do.
Lines longer than 69 characters are folded as {{RFC8792}} describes.

## attest-initiate for Enrollment {#ex-initiate-enroll}

~~~
NOTE: '\' line wrapping per RFC 8792

GET /.well-known/est/attest-initiate?credential_type=x509&\
    credential_hint=payments.workload.tacra.example&target=https%3A%\
    2F%2Fdb-nonce.tacra.example HTTP/1.1
Host: est.tacra.example
Accept: application/est-attest-initiate+json

HTTP/1.1 200 OK
Content-Type: application/est-attest-initiate+json

{
  "freshness_kind": "present-nonce",
  "handle": "JguWe4G_4VRGo0tZY4URL8xT...",
  "expires_in": 300,
  "acceptable_evidence": [
    "application/vnd.veraison.tsm-report+cbor"
  ],
  "acceptable_csk": [
    "ecdsa-p256-sha256"
  ],
  "mode": "enroll"
}
~~~

## attest-enroll {#ex-enroll}

~~~
POST /.well-known/est/attest-enroll HTTP/1.1
Host: est.tacra.example
Content-Type: application/est-attest-enroll+json

{
  "target": "https://db-nonce.tacra.example",
  "credential_type": "x509",
  "freshness_kind": "present-nonce",
  "handle": "JguWe4G_4VRGo0tZY4URL8xT...",
  "csr": "MIHkMIGMAgEAMCoxKDAmBgNV...",
  "evidence": "o2dhdXhibG9iWRKbY9p1jeZk...",
  "binding": {
    "method": "binding-input",
    "hash": "sha512"
  },
  "profile": "application/vnd.veraison.tsm-report+cbor",
  "credential_hint": "payments.workload.tacra.example"
}

HTTP/1.1 200 OK
Content-Type: application/pkcs7-mime; smime-type=certs-only

MIICswYJKoZIhvcNAQcCoIICpDCCAqACAQExADAL...
~~~

## attest-initiate for Retrieval {#ex-initiate-retrieve}

~~~
NOTE: '\' line wrapping per RFC 8792

GET /.well-known/est/attest-initiate?credential_type=api-key&\
    credential_hint=payments.workload.tacra.example&target=https%3A%\
    2F%2Fledger-nonce.tacra.example HTTP/1.1
Host: est.tacra.example
Accept: application/est-attest-initiate+json

HTTP/1.1 200 OK
Content-Type: application/est-attest-initiate+json

{
  "freshness_kind": "present-nonce",
  "handle": "JRAAJxYwTJ-tsqU1Kqk_PQpA...",
  "expires_in": 300,
  "acceptable_evidence": [
    "application/vnd.veraison.tsm-report+cbor"
  ],
  "acceptable_cek": [
    "DHKEM(P-256, HKDF-SHA256)+HKDF-SHA256+AES-256-GCM"
  ],
  "mode": "retrieve"
}
~~~

## attest-retrieve {#ex-retrieve}

~~~
NOTE: '\' line wrapping per RFC 8792

POST /.well-known/est/attest-retrieve HTTP/1.1
Host: est.tacra.example
Content-Type: application/est-attest-retrieve+json

{
  "target": "https://ledger-nonce.tacra.example",
  "credential_type": "api-key",
  "freshness_kind": "present-nonce",
  "handle": "JRAAJxYwTJ-tsqU1Kqk_PQpA...",
  "cek_pub": "MFkwEwYHKoZIzj0CAQYIKoZI...",
  "evidence": "o2dhdXhibG9iWRKbY9p1jeZk...",
  "binding": {
    "method": "binding-input",
    "hash": "sha512"
  },
  "profile": "application/vnd.veraison.tsm-report+cbor",
  "credential_hint": "payments.workload.tacra.example"
}

HTTP/1.1 200 OK
Content-Type: application/est-attest-bundle+json

{
  "container": "hpke-base",
  "suite": {
    "kem": "DHKEM(P-256, HKDF-SHA256)",
    "kdf": "HKDF-SHA256",
    "aead": "AES-256-GCM"
  },
  "enc": "BFR-7sH5nfSJ7HuGs5K0dydE...",
  "ciphertext": "FrhDDRwvpBSZgk-1tjX-IBHR...",
  "aad": {
    "group_id": "0156b1ec5fc72a6ccc6c04b33e23cb114c9e19979cd3fe68bdd\
    7e9495544a46c",
    "target": "aHR0cHM6Ly9sZWRnZXItbm9uY2UudGFjcmEuZXhhbXBsZQ",
    "handle": "JRAAJxYwTJ-tsqU1Kqk_PQpA...",
    "credential_hint": "payments.workload.tacra.example"
  }
}
~~~

Note: this response was recorded before {{TACRA}} added container signing; an authenticated Retrieval response also carries the `signature` member specified in Section "Sealing the Released Credential" of {{TACRA}}.


# Acknowledgments
{:numbered="false"}

The authors thank the Confidential Computing Consortium's Trustworthy Workload Identity (TWI) Special Interest Group ({{TWISIGDef}}, {{TWISIGReq}}) for creating the TACRA architecture.
