# itmp

Internet of Things Messaging Protocol (ITMP)

ITMP is a routable protocol that provides two messaging patterns: Publish & Subscribe and Remote Procedure Calls, and the Service Discovery ability. It is intended to connect application components in distributed applications. ITMP uses WebSocket as its default transport and can use other reliable, ordered, bidirectional message transports.

## 1. Introduction

### 1.1. Background

The Internet of Things Messaging Protocol (ITMP) is intended to provide application developers with the semantics they need to handle messaging between components in distributed applications.
ITMP is a route-able protocol, with all components can connect to a ITMP Router, where the ITMP Router performs message routing between the components.
ITMP provides two messaging patterns: Publish & Subscribe and Remote Procedure Calls.
Publish & Subscribe (PubSub) is an established messaging pattern where a component, the _Subscriber_, informs the router that it wants to receive information on a topic (i.e., it subscribes to a topic).
Another component, a _Publisher_, can then publish messages or events to this topic, and the router distributes those events to all Subscribers.
Remote Procedure Calls (RPCs) rely on the same sort of decoupling that is used by the Publish & Subscribe pattern. The router learns which procedures a _Callee_ provides through discovery or configuration (Section 6.3). Other components, _Callers_, can then call the procedure, with the router invoking the procedure on the Callee, receiving the procedure's result, and then forwarding this result back to the Caller. Routed RPCs differ from traditional client-server RPCs in that the router serves as an intermediary between the Caller and the Callee.
The decoupling in routed RPCs arises from the fact that the Caller is no longer required to have knowledge of the Callee; it merely needs to know the identifier of the procedure it wants to call. There is
also no longer a need for a direct connection between the caller and the callee, since all traffic is routed. This enables the calling of procedures in components which are not reachable externally (e.g. on a NATted connection) but which can establish an outgoing connection to the ITMP router.
Combining these two patterns into a single protocol allows it to be used for the entire messaging requirements of an application, thus reducing technology stack complexity, as well as networking overheads. Adding _discovery_ pattern allows both components know facilities each other.

### 1.2. Protocol Overview

The PubSub messaging pattern defines three roles: _Subscribers_ and _Publishers_, which communicate via a _Broker_.
The RPC messaging pattern also defines three roles: _Callers_ and _Callees_, which communicate via a _Dealer_.
A Router is a component which implements one or both of the Broker and Dealer roles. A Client is a component which implements any or all of the Subscriber, Publisher, Caller, or Callee roles.
ITMP _Connections_ are established by Clients to a Router. Connections can use any transport which is message-oriented, ordered, reliable and bi-directional, with WebSocket as the default transport.
ITMP _Sessions_ are established over a ITMP Connection. A ITMP Session is joined to a _Realm_ on a Router. Routing occurs only between ITMP Sessions that have joined the same Realm.

### 1.3. Implementation scope

#### 1.3.1. Application Code

ITMP is designed for application code to run within Clients, i.e. _Peers_ having the roles Callee, Caller, Publisher, and Subscriber.
Routers, i.e. Peers of the roles Brokers are responsible for *generic call and event routing*. This allows the transparent exchange of Broker implementations without affecting the application and to distribute and deploy application components flexibly.

#### 1.3.2. Language Agnostic

ITMP is language agnostic, i.e. can be implemented in any programming language. At the level of arguments that may be part of a ITMP message, ITMP takes a 'superset of all' approach. ITMP implementations may support features of the implementing language for use in arguments.

#### 1.3.3. Router Implementation Specifics

This specification only deals with the protocol level. Specific ITMP Broker and Dealer implementations may differ in aspects such as support for:
authentication and authorization schemes,
message persistence, and,
management and monitoring.
The definition and documentation of such Router features is outside the scope of this document.

### 1.4. Relationship to WebSocket

The WebSocket protocol brings bi-directional real-time connections to the browser. It defines an API at the message level, requiring users who want to use WebSocket connections in their applications to define their own semantics on top of it.
ITMP uses WebSocket as its default transport binding. Section 5.3.1 defines the subprotocol identifiers used during the WebSocket handshake.

## 2. Conformance Requirements

All diagrams, examples, and notes in this specification are non-normative, as are all sections explicitly marked non-normative. Everything else in this specification is normative.
The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 [RFC2119].
Requirements phrased in the imperative as part of algorithms (such as "strip any leading space characters" or "return false and abort these steps") are to be interpreted with the meaning of the key word ("MUST", "SHOULD", "MAY", etc.) used in introducing the algorithm.

Conformance requirements phrased as algorithms or specific steps MAY be implemented in any manner, so long as the end result is equivalent.

### 2.1. Terminology and Other Conventions

Key terms such as named algorithms or definitions are indicated like _this_ when they first occur, and are capitalized throughout the text.

## 3. Realms, Sessions and Transports

A Realm is a ITMP routing and administrative domain, optionally protected by authentication and authorization. ITMP messages are only routed within a Realm. Realm with empty name is default.
A Session is a transient conversation between two Peers attached to a Realm and running over a Transport.
A Transport connects two ITMP Peers and provides a channel over which ITMP messages for a ITMP Session can flow in both directions.
ITMP can run over any Transport which is message-based, bidirectional, reliable and ordered.
WebSocket is the default transport (Section 5.3.1). Section 5.3.3 defines a serial port transport for individually addressed devices on a shared bus.

## 4. Peers and Roles

A ITMP Session connects two Peers. Each ITMP Peer MUST implement one role, and MAY implement more roles.
A Peer MAY implement any combination of the Roles:

* Callee
* Caller
* Publisher
* Subscriber

Some time you need to combine several Roles - you can use

* Broker = [ Callee +  Caller + Publisher + Subscriber ]
* Node = [Calle + Publisher]

This document describes ITMP as in client-to-client communication, client-to-router and router-to-router communication is supported by ITMP by same way.

### 4.1. Symmetric Messaging

It is important to note that though the establishment of a Transport might have an inherent asymmetry (like a TCP client establishing a WebSocket connection to a server), and Clients establish ITMP sessions by attaching to Realms on Routers, ITMP itself is designed to be fully symmetric for application components.
After the transport and a session have been established, any application component may act as Caller, Callee, Publisher and Subscriber at the same time. And Routers provide the fabric on top of which ITMP runs a symmetric application messaging service.

### 4.2. Remote Procedure Call Roles

The Remote Procedure Call messaging pattern involves peers of two different roles:

* Callee
* Caller

A Caller identifies a procedure by its URI or advertised alias and supplies any arguments. The Callee will execute the procedure using the supplied arguments to the call and return the result of the call to the Caller.
The Caller and Callee will usually run application code, while the Broker works as a generic router for remote procedure calls decoupling Callers and Callees.

### 4.3. Publish & Subscribe Roles

The Publish & Subscribe messaging pattern involves peers of two different roles:

* Subscriber
* Publisher

A Publisher sends a concrete topic and its event payload. Each EVENT identifies its topic by URI or advertised numeric alias. For a subtree subscription, the topic is the root of the selected subtree (Section 9.3.3).

Broker act both as Publisher for Subscribers and as Subscriber for Publishers at the same time. Brokers route events incoming from Publishers to Subscribers that are subscribed to respective topics.

The Publisher and Subscriber will usually run application code, while the Broker works as a generic router for events decoupling Publishers from Subscribers.

### 4.4. Peers with multiple Roles

Note that Peers might implement more than one role: e.g. a Peer might act as Caller, Publisher and Subscriber at the same time. Another Peer might act also as Broker.

## 5. Building Blocks

ITMP is defined with respect to the following building blocks

1. Identifiers
2. Serializations
3. Transports

For each building block, ITMP only assumes a defined set of requirements, which allows to run ITMP variants with different concrete bindings.

### 5.1. Identifiers

#### 5.1.1. URIs

ITMP needs to identify the following persistent resources:

1. Topics
2. Procedures
3. Interfaces
4. Catalogue branches

These are identified in ITMP using Uniform Resource Identifiers (URIs) [RFC3986] that MUST be Unicode strings.
When using JSON as ITMP serialization format, URIs (as other strings) are transmitted in UTF-8 [RFC3629] encoding.
_Examples_
"com.myapp.mytopic1"
"com.myapp.myprocedure1"
These URIs form a single, global, hierarchical namespace.
To avoid resource naming conflicts, the package naming convention from Java is used, where URIs SHOULD begin with (reversed) domain names owned by the organization defining the URI.

##### 5.1.1.1. Relaxed/Loose URIs

Dots separate URI components. A component MUST NOT contain a dot, `#`, `` ` `` or whitespace. Components MUST be nonempty unless a message explicitly permits empty components.
The character `#` is reserved for subscription filters (Section 9.2). Canonical topic, procedure and branch URIs MUST NOT contain `@`, the alias delimiter in DESCRIBE. The following expression checks their shared URI syntax. Topic names also reserve `+` and `*` for filters (Section 9.1). The empty URI is accepted separately where a message permits it, such as a root DESCRIBE.

For all four URI patterns below, use `re.fullmatch(pattern, uri)` in Python or `new RegExp(pattern, "u").test(uri)` in JavaScript. Keep multiline mode off. With these calls, a trailing newline makes the URI invalid in both languages.

`\s` differs for six Unicode code points in the loose URI patterns and the DESCRIBE examples in Section 8.1.3. Python counts U+001C–U+001F and U+0085 as whitespace. JavaScript counts U+FEFF as whitespace instead. The strict URI patterns use only ASCII ranges.

```regexp
^([^\s.#@`]+\.)*([^\s.#@`]+)$
```

For messages that allow empty URI components, use this pattern.

```regexp
^(([^\s.#@`]+\.)|\.)*([^\s.#@`]+)?$
```

##### 5.1.1.2. Strict URIs

While the above rules MUST be followed, following a stricter URI rule is recommended: URI components SHOULD only contain lower-case letters, digits and "_".
Use this pattern for a strict URI with nonempty components.

```regexp
^([0-9a-z_]+\.)*([0-9a-z_]+)$
```

For messages that allow empty URI components, use this pattern.

```regexp
^(([0-9a-z_]+\.)|\.)*([0-9a-z_]+)?$
```

Following the suggested regular expression will make URI components valid identifiers in most languages (modulo URIs starting with a digit and language keywords) and the use of lower-case only will make those identifiers unique in languages that have case-insensitive identifiers. Following this suggestion can allow implementations to map topics, procedures and errors to the language environment in a completely transparent way.

#### 5.1.2. IDs

ITMP needs to identify the following ephemeral entities each in the scope noted:

1. Publications (_global scope_)
2. Subscriptions (_router scope_)
3. Requests (_session scope_)

These are identified in ITMP using IDs that are integers between (inclusive) *0* and *2^53* (9007199254740992):
IDs in the _global scope_ MUST be drawn _randomly_ from a _uniform distribution_ over the complete range [0, 2^53]
IDs in the _router scope_ can be chosen freely by the specific router implementation
Request IDs MUST be unique among outstanding requests sent in the same direction on the same session. A sender MAY use a counter starting at 1 or choose an unused random ID.
The reason to choose the specific upper bound is that 2^53 is the largest integer such that this integer and _all_ (positive) smaller integers can be represented exactly in IEEE-754 doubles. Some languages (e.g. JavaScript) use doubles as their sole number type. Most languages do have signed and unsigned 64-bit integer types that both can hold any value from the specified range.
The following is a complete list of usage of IDs in the three categories for all ITMP messages. For a full definition of these see Section 6.

##### 5.1.2.1. Global Scope IDs

* "Publication" in PUBLISHED or RESULT for PUBLISH

##### 5.1.2.2. Router Scope IDs

* "Subscription" in SUBSCRIBED or RESULT for SUBSCRIBE, in UNSUBSCRIBE by ID, and in `EVENT.Options.subscription` when present

##### 5.1.2.3. Session Scope IDs

* "PUBLISH.Request"
* "SUBSCRIBE.Request"
* "UNSUBSCRIBE.Request"
* "CALL.Request"
* "CONNECT.Request", "DESCRIBE.Request" and "EVENT.Request" (EVENT has no reply)

#### 5.1.3. Numeric resource aliases

A node MAY assign one integer alias to a procedure, a concrete event topic or a catalogue branch. It advertises the alias to a peer only when that peer requests it with `"aliases": true` in DESCRIBE. The alias follows the member name, for example `some_event@4!` or `limits@12.`. In a child listing it identifies the canonical URI obtained by joining the parent path and the local name (Section 8.1). An alias used as the entire resource field is an integer, for example `4`. Inside a subtree selector, `@` followed by decimal digits identifies the root by alias (Section 9.3.3). The canonical URI `"some_event"` always remains valid. Aliases use the ID range in Section 5.1.2, including zero, independently of catalogue order.

Each peer owns its catalogue. Within that catalogue, each alias MUST identify a unique URI across all levels and member kinds. Once advertised, each URI-to-alias mapping stays fixed for the lifetime of the session in its Realm. A peer learns the mapping from the owner's successful DESCRIBE reply (Section 8.1.2) and discards it when the session or sessionless binding ends.

DESCRIBE, CALL and SUBSCRIBE use resource aliases from the receiver's catalogue. EVENT and PUBLISH use topic aliases from the sender's catalogue. A Router resolves an incoming alias to its canonical URI before routing, authorization or filter matching. When delivering to a Subscriber, it uses the address form chosen by that subscription and the alias mapping for that link (Section 9.4.1). When relaying discovery results, it applies the requesting peer's `aliases` option and uses its own catalogue for the mappings. An unknown alias yields ERROR 404 for a request expecting a reply. A receiver silently discards an EVENT carrying an unknown alias.

### 5.2. Serializations

ITMP is a message-based protocol that requires serialization of messages to octet sequences to be sent out on the wire.
A message serialization format is assumed that (at least) provides the following types:

* "integer"
* "string" (UTF-8 encoded Unicode)
* "bool"
* "list"
* "dict" (with string keys)

Application payloads may include `null` and other values supported by the negotiated serialization, as described in Section 8.1. A bare `null` in the Arguments field of CALL signals streamed input (Section 10.2).
There is no required serialization or set of serializations for ITMP implementations (but each implementation MUST, of course, implement at least one serialization format). Routers SHOULD implement more than one serialization format, enabling components using different kinds of serializations to connect to each other.
ITMP defines two bindings for message serialization:

1. JSON
2. CBOR

Other bindings for serialization may be defined in future ITMP versions.

#### 5.2.1. JSON

With JSON serialization, each ITMP message is serialized according to the JSON specification as described in RFC4627.
Section 8.1 defines the Base64 representation of packed binary values in JSON.

#### 5.2.2. CBOR

With CBOR ([RFC 7049](https://tools.ietf.org/html/rfc7049)) serialization, each ITMP message is serialized according to the CBOR specification.

### 5.3. Transports

ITMP assumes a transport with the following characteristics:

1. message-based
2. bidirectional at the message level, including over a half-duplex link that schedules both directions
3. reliable and ordered

There is no required transport or set of transports for ITMP implementations (but each implementation MUST, of course, implement at least one transport). Routers SHOULD implement more than one transport, enabling components using different kinds of transports to connect in an application.

#### 5.3.1. WebSocket Transport

The client opens a `ws://` connection, or `wss://` for WebSocket over TLS. During the opening handshake it SHOULD offer the subprotocols it supports in `Sec-WebSocket-Protocol`. A server selecting a subprotocol returns one identifier from that offer. Peers that omit negotiation use a serialization agreed in advance for that endpoint. If they cannot agree on a serialization, they close the connection before exchanging ITMP messages. [RFC 6455, opening handshake](https://datatracker.ietf.org/doc/html/rfc6455#section-4)

In the Basic Profile, one WebSocket data message carries exactly one serialized ITMP message. For example, a root DESCRIBE with request ID 126 has these two representations.

| Subprotocol | WebSocket data message type | Message payload |
| --- | --- | --- |
| `itmp.json` | Text (UTF-8) | `[6,126,""]` |
| `itmp.cbor` | Binary | `83 06 18 7E 60` (hex) |

Both peers MUST use the corresponding data message type throughout the connection. The WebSocket layer reassembles fragmented messages and handles Ping, Pong and Close control frames. ITMP processes the complete data message. In session mode the client starts with CONNECT (Section 7.1). An Advanced Profile may define a separate batched mode. [RFC 6455, fragmentation and control frames](https://datatracker.ietf.org/doc/html/rfc6455#section-5.4)

To avoid incompatibilities merely due to naming conflicts with WebSocket subprotocol identifiers, implementers SHOULD register identifiers for additional serialization formats with the official WebSocket subprotocol registry.

#### 5.3.2. Transport and Session Lifetime

ITMP implementations MAY choose to tie the lifetime of the underlying transport connection for a ITMP connection to that of a ITMP session, i.e. establish a new transport-layer connection as part of each new session establishment. They MAY equally choose to allow re-use of a transport connection, allowing subsequent ITMP sessions to be established using the same transport connection.
Sections 7.1 and 7.2 describe how a session opens and closes on the transport.

#### 5.3.3. Serial Port Transport

Each serial frame carries one CBOR-encoded ITMP message (Section 5.2.2). Configure both ends for the same baud rate and line settings so that all octet values pass transparently. For example, a UART can use eight data bits, no parity, one stop bit (8N1) and disabled software flow control.

After unstuffing, the first octet is the device's address, unique on that bus. The controller uses it as the destination. The device uses the same value as the source in replies and EVENTs. Each device accepts frames for its configured address, and the controller identifies the peer by port and address. Realm routing addresses, when present, are encoded inside the ITMP message (Section 6.3). When using older adapters that write the address byte verbatim, leave `0x7D` and `0x7E` unassigned.

The wire format below uses `||` for byte concatenation. `payload` is the serialized message.

```itmp
0x7E || stuff(address || payload || crc8) || 0x7E
```

1. Compute CRC-8 over the unescaped address and payload. Start at `0xFF`, XOR each octet into the register, then shift right eight times per octet. After each shift whose outgoing bit was one, XOR the register with `0x8C` (the reflected form of polynomial `0x31`). Append the resulting one-byte register value directly.
2. Escape the address, payload and CRC using HDLC byte stuffing. Encode `0x7E` as `7D 5E` and `0x7D` as `7D 5D`. Copy every other octet verbatim. Enclose the result between two `0x7E` flags. [RFC 1662, octet transparency](https://datatracker.ietf.org/doc/html/rfc1662#section-4.2)

For example, the DESCRIBE `[6,126,""]` sent to device `0x46` has CRC `0x7D` over `46 83 06 18 7E 60`. The payload byte `0x7E` and the CRC both require escaping. The complete frame on the wire is

```hex
7E 46 83 06 18 7D 5E 60 7D 5D 7E
```

On receive, synchronize at a flag and retain partial frames and pending escapes across reads. A raw `0x7E` closes the current frame and can also open the next one. Ignore empty frames between flags. Reverse each escape by XORing the following octet with `0x20`. Discard an incomplete or oversized frame, a frame ending in a pending escape, or one whose CRC over the unescaped address, payload and received CRC is nonzero. Resume at the next frame boundary. For a valid frame, remove the address and CRC and decode the entire payload as one ITMP message.

On a half-duplex bus, schedule one transmitter at a time and allow devices to send asynchronous EVENTs as well as replies. CRC-8 checks individual frames. The underlying link must recover lost frames in order or report transport failure for the affected session (Sections 3 and 7.2).

## 6. Messages

An ITMP message body is a list starting with an integer "MessageType". A routed message may have an address prefix before the body (Section 6.3).
[MessageType:integer, ... one or more message type specific elements ...]

The notation "Element:type" denotes a message element named "Element" of type "type", where "type" is one of

* "uri": a string URI as defined in Section 5.1.1
* "alias": an advertised integer resource alias as defined in Section 5.1.3. A vertical bar between types indicates either wire form is accepted.
* "filter": a topic filter string as defined in Section 9.2. The notation "id|filter" accepts either an integer subscription ID or a filter string.
* "id": an integer ID as defined in Section 5.1.2
* "integer": a non-negative integer in a protocol field such as a sequence number or error code. The DESCRIBE application type `integer` also permits negative values (Section 8.1).
* "string": a Unicode string, including the empty string
* "bool": a boolean value ("true" or "false") - integers MUST NOT be used instead of boolean value
* "dict": a dictionary (map) where keys MUST be strings, keys MUST be unique and serialization order is undefined (left to the serializer being used)
* "list": an ordered array. The message definition determines the allowed items. Lists and dictionaries carrying application data may contain values of the types in Section 8.1, including nested containers.

### Example

A "SUBSCRIBE" message has the following format

```itmp
[SUBSCRIBE, Request:id, Topic:filter|alias, Options:dict]
```

Here is an example message conforming to the above format

```json
[16, 713845233, "com.myapp.mytopic1", {}]
```

### 6.1. Extensibility

Some ITMP messages contain "Options:dict" elements. This allows for future extensibility and implementations that only provide subsets of functionality by ignoring unimplemented attributes. Keys in "Options" MUST be of type "string" and MUST match the regular expression "[a-z][a-z0-9_]{2,}" for ITMP predefined keys. Implementations MAY use implementation-specific keys that MUST match the regular expression "[a-z0-9_]{3,}". Attributes unknown to an implementation MUST be ignored.

### 6.2. Polymorphism

Message schemas specify the accepted field types. UNSUBSCRIBE accepts an ID or filter string. The request being answered determines the payload type of RESULT.

#### 6.2.1. Successful replies

For each request below, the responder sends exactly one reply on success. It MAY use the request-specific message type or RESULT (9). Only the message type in the body changes. The request ID, payload, optional Options dictionary and their positions are identical in both forms. For UNSUBSCRIBE, any Options dictionary follows the request ID directly.

| Request | Request-specific type | Example reply | Equivalent RESULT |
| --- | --- | --- | --- |
| DESCRIBE (6) | DESCRIPTION (7) | `[7, 40, ["device:Node", "temp!"]]` | `[9, 40, ["device:Node", "temp!"]]` |
| PUBLISH (14) | PUBLISHED (15) | `[15, 41, 901]` | `[9, 41, 901]` |
| SUBSCRIBE (16) | SUBSCRIBED (17) | `[17, 42, 700, {"min_interval_ms": 500}]` | `[9, 42, 700, {"min_interval_ms": 500}]` |
| UNSUBSCRIBE (18) | UNSUBSCRIBED (19) | `[19, 43]` | `[9, 43]` |

A requester implementing this specification MUST accept either form. It matches the echoed ID to its outstanding request on the same session or binding. A request-specific reply can complete only the corresponding request type.

The responder uses RESULT (9) unless it knows the requester accepts the specific type. A Router applies the same rule on each outgoing link. If any of these four requests fails, the responder sends ERROR (5). A successful CALL, including a poll of an event topic, uses RESULT (9). EVENT receives no reply.

### 6.3. Routing

A routed message may begin with a destination address and then an optional source address, followed by the integer message type. Addresses are text strings, or byte strings in CBOR, scoped to the Realm. A Router resolves the destination within that Realm and binds the source to the sending peer.

For an unaddressed CALL, the Dealer resolves the URI within the Caller's Realm. Known event topics follow the polling rules in Section 10.2.1. For procedures, the Dealer may use a configured URI-to-Callee binding or discover procedures by starting at `DESCRIBE ""`, following branch entries and indexing the resulting canonical URIs (Section 8.1). An unknown URI returns 404. Multiple matching Callees without a configured selection return 409. Bindings learned from a session expire when that session closes.

When forwarding a CALL, the Dealer selects an unused request ID on the Callee's session and records both (session, request ID) pairs. It translates RESULT and ERROR on the way back to the Caller. For an extended call (Section 10), it also translates ARGUMENTS and CANCEL toward the Callee and PROGRESS toward the Caller. The forwarded ID stays reserved until the final RESULT or ERROR, or until the Callee's session closes. If the Caller disconnects first, the Dealer discards subsequent replies. If the Callee disconnects first, the Dealer returns ERROR 410 to the Caller.

### 6.4. Message Definitions

Messages are mandatory for the roles that use them unless marked optional. Section 6.2.1 defines the two forms of a successful reply to DESCRIBE, PUBLISH, SUBSCRIBE and UNSUBSCRIBE.

#### 6.4.1. Session Lifecycle

The default mode uses CONNECT, CONNECTED and DISCONNECT. On a trusted datagram endpoint, peers MAY omit all three only if both are configured in advance for sessionless operation and the same Realm. The endpoint binding supplies the peer identity, lifetime and reliable, ordered delivery required in Section 3. Request IDs and subscriptions are scoped to that binding and are cleared when it is retired.

##### 6.4.1.1. CONNECT

Sent by a Client to initiate opening of a ITMP session to a Server.

```itmp
[CONNECT, Request:id, peer_identifier:string, Options:dict]
```

The Client chooses the request ID for this connection attempt.

##### 6.4.1.2. CONNECTED

Sent by a Server to accept a Client. The ITMP session is now open.

```itmp
[CONNECTED, CONNECT.Request:id, peer_identifier:string, Options:dict]
```

CONNECTED echoes the request ID from CONNECT.

##### 6.4.1.3. DISCONNECT

Sent by a Peer to close an open session. A Peer receiving DISCONNECT sends one DISCONNECT reply unless it has already sent DISCONNECT.

```itmp
[DISCONNECT, Code:integer, Reason:string, Options:dict]
```

#### 6.4.2. Service discovery

##### 6.4.2.1. DESCRIBE and DESCRIPTION

A peer sends DESCRIBE with `""` for the root, or with a canonical URI or advertised integer alias for a branch, procedure or event. Root and branch lookups list one level of children. `Options.full` requests full descriptions of those children and `Options.aliases` requests available numeric aliases (Section 8.1.2). `Options.lang` selects a language for descriptive text (Section 8.1.2.1).

```itmp
[DESCRIBE, Request:id, Topic:uri|alias, Options:dict]
```

The responding peer echoes the request ID in DESCRIPTION or RESULT. A branch reply contains only its immediate child entries. A root reply starts with the node descriptor, and a leaf reply contains the full descriptor of that leaf (Section 8.1).

```itmp
[DESCRIPTION, DESCRIBE.Request:id, description:list, Options:dict]
[RESULT, DESCRIBE.Request:id, description:list, Options:dict]
```

Section 8.1 defines the descriptor syntax. Section 8.1.1 shows how a client can use a descriptor to build a CALL or decode an EVENT.

#### 6.4.3. Publish & Subscribe

##### 6.4.3.1. EVENT

EVENT delivers a publication, or a subtree snapshot or update, without a reply. A receiver silently discards a rejected EVENT (Section 9.4).

```itmp
[EVENT, Request:id, Topic:uri|alias, Arguments, Options:dict]
```

The Broker evaluates each matching ordinary subscription once and applies its delivery options independently. If several ordinary subscriptions of the same Subscriber match a publication, each copy carries the corresponding ID in `EVENT.Options.subscription`. Subtree snapshots and updates carry the root in `Topic` and the selected leaf values in `Arguments` (Section 9.3.3).

##### 6.4.3.2. PUBLISH and PUBLISHED

A Publisher sends PUBLISH when it needs acknowledgement of a publication.

```itmp
[PUBLISH, Request:id, Topic:uri|alias, Arguments, Options:dict]
```

The Broker returns the publication ID in PUBLISHED or RESULT.

```itmp
[PUBLISHED, PUBLISH.Request:id, Publication:id, Options:dict]
[RESULT, PUBLISH.Request:id, Publication:id, Options:dict]
```

##### 6.4.3.3. SUBSCRIBE and SUBSCRIBED

Subscribe request sent by a Subscriber to a Broker to subscribe to a topic.

```itmp
[SUBSCRIBE, Request:id, Topic:filter|alias, Options:dict]
```

The Broker returns the subscription ID in SUBSCRIBED or RESULT.

```itmp
[SUBSCRIBED, SUBSCRIBE.Request:id, Subscription:id, Options:dict]
[RESULT, SUBSCRIBE.Request:id, Subscription:id, Options:dict]
```

##### 6.4.3.4. UNSUBSCRIBE and UNSUBSCRIBED

Unsubscribe request sent by a Subscriber to a Broker to unsubscribe a subscription.

```itmp
[UNSUBSCRIBE, Request:id, Subscription:id|filter, Options:dict]
```

The Broker confirms removal with UNSUBSCRIBED or RESULT. The reply carries the original request ID and optional Options.

```itmp
[UNSUBSCRIBED, UNSUBSCRIBE.Request:id, Options:dict]
[RESULT, UNSUBSCRIBE.Request:id, Options:dict]
```

#### 6.4.4. Remote Procedure Calls

##### 6.4.4.1. CALL

Call as originally issued by the Caller.

```itmp
[CALL, Request:id, Procedure:uri|alias, Arguments, Options:dict]
```

##### 6.4.4.2. ARGUMENTS

The Caller sends additional input to the Callee in data chunks. The shorter form marks the end of input.

```itmp
[ARGUMENTS, CALL.Request:id, Sequence:integer, Arguments, Options:dict]
[ARGUMENTS, CALL.Request:id, Sequence:integer]
```

##### 6.4.4.3. PROGRESS

Result of a call progress returned to Caller during call execution.

```itmp
[PROGRESS, CALL.Request:id, Sequence:integer, Result, Options:dict]
```

##### 6.4.4.4. CANCEL

Cancel the previously called function.

```itmp
[CANCEL, CALL.Request:id, Options:dict]
```

##### 6.4.4.5. RESULT

RESULT carries the final successful reply to a CALL. Section 6.2.1 describes its use for other requests.

```itmp
[RESULT, CALL.Request:id, Result, Options:dict]
```

##### 6.4.4.6. ERROR

The Callee returns ERROR when a CALL fails.

```itmp
[ERROR, CALL.Request:id, Code:integer, Reason:string, Options:dict]
```

### 6.5. List of all messages and codes

| code | Format | desc |
| ---- | ----------- | -------- |
| | __Connection__
| 0 | [CONNECT, Request:id, peer_identifier:string, Options:dict] | open connection |
| 1 | [CONNECTED, CONNECT.Request:id, peer_identifier:string, Options:dict] | confirm connection
| 4 | [DISCONNECT, Code:integer, Reason:string, Options:dict] |  clear finish connection
| | __Error__
| 5 | [ERROR, Request:id, Code:integer, Reason:string, Options:dict] | error notification
| | __Result__
| 9 | [RESULT, Request:id, ...] | successful reply with the fields defined for the request (Sections 6.2.1 and 10.2.2)
| | __Description__
| 6 | [DESCRIBE, Request:id, Topic:uri\|alias, Options:dict] | get description
| 7 | [DESCRIPTION, DESCRIBE.Request:id, description:list, Options:dict] | return a one-level listing or a leaf descriptor
| | __RPC (Basic Profile)__
| 8 | [CALL, Request:id, Procedure:uri\|alias, Arguments, Options:dict] | call
|  | __Extended RPC (optional)__
| 10 | [ARGUMENTS, CALL.Request:id, Sequence:integer, Arguments, Options:dict] | additional arguments for call
| 11 | [PROGRESS, CALL.Request:id, Sequence:integer, Result, Options:dict] | call in progress
| 12 | [CANCEL, CALL.Request:id, Options:dict] | call cancel
| | __publish__
| 13 | [EVENT, Request:id, Topic:uri\|alias, Arguments, Options:dict] | publication or subtree snapshot/update
| 14 | [PUBLISH, Request:id, Topic:uri\|alias, Arguments, Options:dict] | publish with acknowledgement
| 15 | [PUBLISHED, PUBLISH.Request:id, Publication:id, Options:dict] | acknowledge publication
| | __subscribe__
| 16 | [SUBSCRIBE, Request:id, Topic:filter\|alias, Options:dict] | subscribe
| 17 | [SUBSCRIBED, SUBSCRIBE.Request:id, Subscription:id, Options:dict] | acknowledge subscription
| 18 | [UNSUBSCRIBE, Request:id, Subscription:id\|filter, Options:dict] | unsubscribe
| 19 | [UNSUBSCRIBED, UNSUBSCRIBE.Request:id, Options:dict] | acknowledge unsubscription

### 6.6. Extension Messages

ITMP uses type codes from the core range [0, 19]. Implementations MAY define and use implementation specific messages with message type codes from the extension message range [35, 255]. For example, a router MAY implement router-to-router communication by using extension messages.

### 6.7. Empty Options

Where a message form defines a trailing Options dictionary, it is optional. Receivers MUST accept either an omitted dictionary or an empty one. Senders SHOULD omit empty Options.
E.g. a "CALL" message

```itmp
[CALL, Request:id, Procedure:uri|alias, Arguments, Options:dict]
```

where " Options == {}" SHOULD be avoided, and instead

```itmp
[CALL, Request:id, Procedure:uri|alias, Arguments]
```

SHOULD be sent.

### 6.8. Empty Arguments

Senders SHOULD omit an empty Arguments list when Options is empty, except in an ARGUMENTS stream. A sender MUST preserve an explicit empty list or dictionary in a data chunk. Only the three-element ARGUMENTS message ends the input stream.
The omission rule applies to the outer list. Both `[[]]` and `[null]` contain one positional value and must be transmitted in full.
E.g. a "CALL" message

```itmp
[CALL, Request:id, Procedure:uri|alias, Arguments]
```

where "Arguments == []" SHOULD be avoided, and instead

```itmp
[CALL, Request:id, Procedure:uri|alias]
```

SHOULD be sent.

## 7. Sessions

The message flow between Clients and Routers for opening and closing ITMP sessions involves the following messages:

1. "CONNECT"
2. "CONNECTED"
3. "DISCONNECT"

### 7.1. Session Establishment

#### 7.1.1. CONNECT

After the underlying transport has been established, the opening of a ITMP session is initiated by the Client sending a "CONNECT" message to the Router

```itmp
[CONNECT, Request:id, peer_identifier:string, Options:dict]
```

where

"Options" is a dictionary of opening parameters. `Options.realm` is an optional URI string selecting the Realm. Omitting it or sending the empty string selects the default Realm.
In session mode, CONNECT MUST be the first ITMP message the Client sends when opening each session. Only the preconfigured sessionless binding in Section 6.4.1 omits this exchange.
In the ITMP Basic Profile without session authentication the Router will reply with a "CONNECTED" or "ERROR" message.
A session opens when the Router sends CONNECTED and ends on transport loss or completion of the DISCONNECT exchange (Section 7.2).

It is a protocol error to receive a second "CONNECT" message during the lifetime of the session and the Peer must fail the session if that happens.

##### 7.1.1.1. Client: Role and Feature Announcement

ITMP uses _Role & Feature announcement_ instead of _protocol versioning_ to allow implementations only supporting subsets of functionality future extensibility
A Client can announce the roles it supports via "Connect.Options.roles:dict", with a key mapping to a "Connect.Options.roles.\<role\>:dict" where "\<role\>" can be:

* "publisher"
* "subscriber"
* "caller"
* "callee"

A Client can support any combination of the above roles but must support at least one role.
The "\<role\>:dict" is a dictionary describing features supported by the peer for that role.
This MUST be empty for ITMP Basic Profile implementations, and MUST be used by implementations implementing parts of the Advanced Profile to list the specific set of features they support.

_Example: A Client that implements the Publisher and Subscriber roles of the ITMP Basic Profile._

```json
[0, 1, "some", {"roles": {"publisher": {},"subscriber": {}}}]
```

#### 7.1.2. CONNECTED

A Router completes the opening of a ITMP session by sending a "CONNECTED" reply message to the Client.

```itmp
[CONNECTED, CONNECT.Request:id, peer_identifier:string, Options:dict]

```

where
"Options" is a dictionary that allows to provide additional information regarding the open session (see below).
In the Basic Profile without session authentication, the Router's first message MUST be CONNECTED on success or ERROR on refusal, echoing the CONNECT request ID. Extensions in the Advanced Profile MAY include intermediate steps for authentication.
A Router MAY create a requested Realm. If the Realm is unavailable, the Router returns ERROR 404 and the session does not open.

##### 7.1.2.1. Router: Role and Feature Announcement

Similar to a Client announcing Roles and Features supported in the "CONNECT" message, a Router announces its supported Roles and Features in the "CONNECTED" message.
A Router MUST announce the roles it supports via "Connected.Options.roles:dict", with a key mapping to a "Connected.Options.roles.\<role\>:dict" where "\<role\>" can be:

* "broker"
* "dealer"
* "publisher"
* "subscriber"
* "caller"
* "callee"

A Router must support at least one role, and MAY support all roles.
The "\<role\>:dict" is a dictionary describing features supported by the peer for that role. With ITMP Basic Profile implementations, this MUST be empty, but MUST be used by implementations implementing parts of the Advanced Profile to list the specific set of features they support

_Example: A Router implementing the Broker role of the ITMP Basic Profile._

```json
[1, 1, "server", {"roles": {"broker": {}}}]
```

### 7.2. Session Closing

A ITMP session starts its lifetime with the Router sending a "CONNECTED" message to the Client and ends when the underlying transport disappears or when the ITMP session is closed explicitly by a "DISCONNECT" message sent by one Peer and a "DISCONNECT" message sent from the other Peer in response.

```itmp
[DISCONNECT, Code:integer, Reason:string, Options:dict]
```

where

"Code" is an integer closing reason from Section 11.

"Options" MUST be a dictionary that allows to provide additional, optional closing information (see below).

_Example_. One Peer initiates closing

```json
[4, 513, "The host is shutting down now."]
```

and the other peer replies

```json
[4, 202, "connection closed"]
```

_Example_. One Peer initiates closing

```json
[4, 514, "close realm"]
```

and the other peer replies

```json
[4, 202, "connection closed"]
```

## 8. Agent Identification

When a software agent operates in a network protocol, it often identifies itself, its application type, operating system, software vendor, or software revision, by submitting a characteristic identification string to its operating peer.
Similar to what browsers do with the "User-Agent" HTTP header, both the "CONNECT" and the "CONNECTED" message MAY disclose the ITMP implementation in use to its peer:

CONNECT.Options.agent:string

and

CONNECTED.Options.agent:string

_Example: A Client "CONNECT" message._

```json
[0, 1, "some", {
  "agent": "itmpJS-0.1.14",
  "roles": {"subscriber": {},"publisher": {}}
}]
```

_Example: A Router "CONNECTED" message._

```json
[1, 1, "server", {
  "agent": "itmp.io-0.1.11",
  "roles": {"broker": {}}
}]
```

### 8.1 Node description

A successful DESCRIBE carries the following list in DESCRIPTION (7) or RESULT (9).

| Target | Contents of the list |
| --- | --- |
| Root (`""`) | The node descriptor with its interfaces, followed by its immediate children. |
| Branch | Only its immediate children. A branch with no visible children returns `[]`. |
| Leaf (procedure or event) | One full descriptor with its canonical URI, even when requested by alias. |

At the root and at every branch, the responder MUST list each visible immediate child exactly once, in catalogue order. Every intermediate path leading to a visible member appears as a branch of its parent. The responder returns ERROR 404 for an unknown URI or alias.

Each child entry names one URI component relative to its parent. The `.` marker identifies a branch, `&` a procedure and `!` an event. At the root, `motor.` identifies the URI `motor`. Under `motor`, `limits.` identifies `motor.limits`. A client can request any known path directly using its canonical URI (without the marker) or its advertised integer alias. If a branch also exposes a procedure or an event, put `.` before its operation marker in the same entry, as in `status.!`.

In this example the client accepts DESCRIPTION (7). It opens `motor` by name and `motor.limits` by alias. The full entry for `voltage` describes that branch. The client requests `motor.limits.voltage` to discover `max`.

```text
->[6, 31, ""]
<-[7, 31, ["drive:Node", "motor."]]
->[6, 32, "motor", {"aliases":true}]
<-[7, 32, ["rpm!", "limits@12.", "spare."]]
->[6, 33, 12, {"full":true,"lang":"en"}]
<-[7, 33, ["voltage`Voltage limits`.", "reset`Restore defaults`&()"], {"lang":"en"}]
->[6, 34, "motor.limits.voltage"]
<-[7, 34, ["max!"]]
->[6, 35, "motor.spare"]
<-[7, 35, []]
```

```itmp
<field description> ::= <name> [<description>] <interface>
                      | <member name> [<description>] ( <func> | <event> | '.' [ <func> | <event> ] )
<short entry> ::= <member name> ( '&' | '!' | '.' [ '&' | '!' ] )
<member name> ::= <uri> [ '@' <decimal alias> ]
<decimal alias> ::= <digit> { <digit> }
<digit> ::= '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9'
<name> ::= ? string excluding '`' ?
<interface> ::= ':' [ <interface name> { ',' <interface name> } ]
<interface name> ::= ? nonempty name excluding ',' and '`', with surrounding whitespace trimmed ?
<func> ::= '&' [<description>] '(' [<argument type>] ')' [ [':'] <return type> ]
<event> ::= '!' [<description>] ( <type> | '[]' )
<return type> ::= <type>
<argument type> ::= <type>
<type> ::= <type name> <suffixes> [<description>] | <compound type> <suffixes>
<suffixes> ::= [ '?' ] { '[]' [ '?' ] }
<compound type> ::= '[' <type list> ']' | '<' <packed field> { ',' <packed field> } '>' | '{' <dictionary fields> '}'
<dictionary fields> ::= <named field> { ',' <named field> }
                      | { <named field> ',' } '*' ':' <type> { ',' <named field> }
<named field> ::= <field name> [ '?' ] ':' <type>
<field name> ::= ? name before the field colon, excluding the optional-key marker and the reserved name '*' ?
<type list> ::= <type> { ',' <type> }
<packed field> ::= <fixed-width type> [<description>]
<description> ::= '`' [<text>] [<version>] [<UniqueId>] [<units>] [<variants>] [<manufacturer>] '`'
<text> ::= ? human-readable text up to the first metadata field or the closing '`' ?
<version> ::= '%' string
<UniqueId> ::= '#' string
<units> ::= '$' <unit text>
<unit text> ::= ? text up to '<', '[', '@' or the closing '`' ?
<variants> ::= '<' <value> { ',' <value> } '>' | '[' <minimum> '..' <maximum> ']'
<manufacturer> ::= '@' string
<type name> ::= 'n' | 'num' | 'number' | 'i' | 'int' | 'integer' | 's' | 'str' | 'string' | 'url' | 'image' | 'b' | 'bool' | 'f' | 'float' | 'any' | <fixed-width type>
<fixed-width type> ::= 'i8' | 'i16' | 'i32' | 'i64' | 'u8' | 'u16' | 'u32' | 'u64' | 'f32' | 'd64'
```

A DESCRIBE description (also called a comment) MUST begin and end with `` ` ``. Node, interface, branch, procedure, event and field names MUST NOT contain `` ` ``. In a DESCRIBE member name, `<uri>` is a single URI component for a child entry or the canonical URI for a direct leaf lookup (Section 5.1.1). An `@` followed by decimal digits introduces the optional alias before the description or kind marker. Inside a description, the manufacturer field starts with `@` and the unique ID field starts with `#`.

In a signature, whitespace may surround operation markers, parentheses, field separators and the result colon. Keep a type name or closing delimiter together with its suffixes. Within a dictionary declaration, the colon separates the field name from its type, and a final `?` on the name marks the key as optional.

```itmp
velocity`Measured at the wheel`!f`speed$m/s`
```

Here `Measured at the wheel` describes the event. The payload description gives the label `speed` and the unit `m/s`. Slashes are literal characters in description text and units.

Append `?` to a type to allow an explicit JSON or CBOR `null` wherever a value of that type is expected. On a scalar, put the suffix before its description, as in `` f?`speed$m/s` ``. On a compound type, put it after the closing delimiter. In a dictionary, `{label:s?}` requires the key and permits a null value, `{label?:s}` permits omission and requires a string when present, and `{label?:s?}` permits both. In `<i16,u8>?` the whole packed value is nullable. Each field inside the packed bytes still has its declared width and requires a numeric value.

Append `[]` to any type `T` to declare an array of zero or more values of type `T`. Read consecutive suffixes from left to right. A type starting with a type name can carry a trailing description after all its suffixes, as in `` s[]?`Tags` ``. A compound type can describe its fields individually, as in ``{id:i`Item ID`}[]``. The descriptor supplies the element type even when the JSON or CBOR array is empty.

| Declared type | Example application values |
| --- | --- |
| `s[]` | `[]`, `["red","blue"]` |
| `s?[]` | `[]`, `["red",null]` |
| `s[]?` | `null`, `[]`, `["red"]` |
| `s[][]` | `[[],["red","blue"]]` |
| `{items:{id:i}[]}` | `{"items":[]}`, `{"items":[{"id":7}]}` |

In a dictionary descriptor, `*:T` gives the type of every value whose key has no named declaration at that level. Zero or more such keys may occur. Each dictionary may declare `*:T` once, in any position. A named field always uses its own type and keeps its required or optional status. To allow null for an additional key, write `*:T?`. The spelling `*?:T` is invalid.

| DESCRIBE entry | Valid application values | Meaning |
| --- | --- | --- |
| `labels!{version:i,*:s}` | `{"version":2}`, `{"version":2,"color":"green"}` | `version` is required. Each additional key holds a string. |
| `motors!{*:{rpm:i,temp?:f?}}` | `{}`, `{"left":{"rpm":900},"rear":{"rpm":750,"temp":null}}` | Motor names may appear over time. Each motor requires an integer `rpm`. |
| `fleet!{*:{online:b,channels:{*:f[]}}}` | `{"robot7":{"online":true,"channels":{"voltage":[24.1,24.0],"current":[]}}}` | The outer wildcard matches robot names. The inner wildcard matches channel names within each robot. |

For `labels`, `{}` omits the required `version`, and `{"version":2,"color":7}` gives an additional field the wrong type. In the descriptor, the single-character field name `*` is reserved for this rule. Older parsers may interpret it as a literal field name.

A branch may also expose its wildcard keys as catalogue children. See the [removable disk example](#removal-of-a-wildcard-member) for how subscribers learn that one of those children has disappeared.

For worked examples of extracting these fields in Python and JavaScript, see [Parsing DESCRIBE entries](#813-parsing-describe-entries).

The following names describe application values in JSON and CBOR.

* n,num,number - float or integer number
* i,int,integer - an integer, positive, negative or zero
* f,float - floating point number
* s,str,string - UTF-8 string
* url - an absolute application URL including its scheme, such as `https://example.org/display/guide`. Encode it as a JSON string or a CBOR text string. A top-level `url` uses the same one-element positional list as `s`.
* image - an image value carried as a JSON string or a CBOR text string. To send an image inline, use `data:image/<subtype>;base64,<data>` with the image's media subtype and the complete Base64 encoding of its bytes. [Data URL syntax (RFC 2397)](https://www.rfc-editor.org/rfc/rfc2397.html#section-2)
* b, bool - boolean value
* any - one application value supported by the negotiated serialization, including `null`, an array or a dictionary. The suffix in `any?` is redundant. A top-level `any` always uses one positional slot, so a dictionary value such as `{"id":7}` is carried as `[{"id":7}]`.

Angle brackets (`<...>`) denote a sequence of fixed-width values packed in declaration order, with no padding. Multi-byte values use little-endian byte order. Signed integers use two's complement and floating-point values use the IEEE 754 formats listed below.

* u8 - 8-bit unsigned integer (byte)
* i8 - 8-bit signed integer
* i16 - 16-bit signed integer
* u16 - 16-bit unsigned integer
* i32 - 32-bit signed integer
* u32 - 32-bit unsigned integer
* i64 - 64-bit signed integer
* u64 - 64-bit unsigned integer
* f32 - single-precision floating point (IEEE 754)
* d64 - double-precision floating point (IEEE 754)

Outside angle brackets, a fixed-width type describes a numeric value with the declared range or precision. For example, `u16` accepts integers from 0 to 65535, and `u16[]` is an array of such numbers. Inside angle brackets, CBOR carries the packed bytes in a byte string and JSON carries them in a standard padded Base64 string.

For example, top-level `u16` sends the number 1 as JSON Arguments `[1]`. The packed type `<u16>` encodes 1 as the two little-endian bytes `01 00` (hex). **`AQA=` is the Base64 encoding of those two bytes.** The final `=` is Base64 padding. JSON carries the string as one positional argument, `["AQA="]`.

_Example_

```itmp
go & `set pwm for wheels drivers`( <i16`left pwm[-1280..1280]`,i16`right pwm[-1280..1280]`>) : <i32`left position`, i32`right position`, i32`time stamp$us`, i16`echolocator distance$mm`>

to & `set target position` (<i32`left target pos$ticks`, i32`right target pos$ticks`, i32`max speed$ticks per sec`,i32`acceleration$ticks per sec per sec`>) <i32`left position`,i32`right position`,i32`time stamp$us`,i32`echolocator distance$mm`>

sp &`set moving speed` (<i32`left speed$ticks per sec`,i32`right speed$ticks per sec`, i32`acceleration$ticks per sec per sec`>) : <i32`left position`,i32`right position`,i32`time stamp$us`, i32`echolocator distance$mm`>

set &`set servos position` (<u16`srvo1$us[1000..2000]`,u16`servo2$us[1000..2000]`>)

stat & () <u16`supplyvoltage`,u8`global status`>
```

#### 8.1.1. Branch, procedure and event descriptors

For example, a root entry `some_event@4!` can be looked up by the URI `"some_event"` or the integer `4`. The signatures below omit optional aliases and descriptions.

| Member | Signature | What the client learns |
| --- | --- | --- |
| Branch | `name.` | DESCRIBE the branch URI to list its immediate children. |
| Procedure | `uri&(input)output` | The type inside the parentheses describes CALL.Arguments. The type after them describes the application payload in the final RESULT. Empty parentheses mean no input. An omitted output type means success with no result values. |
| Event | `topic!payload` | The resolved topic URI can be used in SUBSCRIBE. The type after `!` describes the value carried in the `Arguments` of an ordinary EVENT. |

The optional description before the marker, as in ``reset`Restore defaults`&()``, explains what a branch contains, what a method does or when the source publishes an event. A field description can give a label, unit, range or allowed values. The outermost input, output or event type determines the payload shape. An unsuffixed positional list or dictionary goes directly in Arguments. Every other top-level type occupies one positional slot. Inside a list or dictionary, each value uses its declared shape directly. PUBLISH carries the same Arguments as the corresponding ordinary EVENT.

| Declared application type | `Arguments` in a CALL, its RESULT or an ordinary EVENT |
| --- | --- |
| `f` | The application value is one floating-point number, for example `21.5`. The list `[21.5]` carries it as the only positional argument or result. |
| `image` | A single positional result carries the image string in a one-element list. An `image` field in a dictionary holds the string directly. |
| `[s,f]` | A fixed-length positional list in declaration order, for example `["room",21.5]`. Likewise, `[s]` declares exactly one string. |
| `s[]` | One positional slot holds the entire array in CALL, RESULT or ordinary EVENT. Arguments `[[]]` carries an empty array. |
| `{channel:s,value:f,quality?:s}` | A dictionary with the declared keys. The sender may omit `quality`. For example, `{"channel":"room","value":21.5}` is valid. |
| `<u16>` | One positional element containing the packed bytes. For the value 1, JSON carries `["AQA="]` and CBOR carries an array containing the byte string `01 00`. |

A top-level nullable type occupies one positional slot in CALL, RESULT or ordinary EVENT. For `set_label&(s?)`, send `[8, 41, "set_label", [null]]` to pass an explicit null. Bare `null` in the CALL Arguments slot selects streamed input (Section 10.2). The same one-slot rule applies to a nullable container: for `[s?]?`, Arguments `[null]` carries a null container, while `[[null]]` carries a present list whose only element is null. Inside a dictionary or positional list, encode the nullable value directly in its existing slot.

For `set_tags&(s[])`, both calls below pass one array argument. An event declared as `tags!s[]` uses the same Arguments shape.

```text
->[8, 42, "set_tags", [[]]]
->[8, 43, "set_tags", [["red","blue"]]]
```

A camera can advertise `snapshot&()image` and return a JPEG in RESULT. The `...` below abbreviates the remaining Base64 data for display. The sender transmits the complete string.

```text
->[6, 36, "snapshot"]
<-[9, 36, ["snapshot&()image"]]
->[8, 37, "snapshot"]
<-[9, 37, ["data:image/jpeg;base64,/9j//gAQTGF2YzYxLjMxLjEw..."]]
```

For an event with no payload, use `topic![]` as the full descriptor. For example, `[13,44,"ready"]` conforms to `ready![]`, while `[13,45,"tags",[[]]]` reports an empty array for `tags!s[]`. If Options follow an empty positional payload, keep `[]` in the payload slot (Section 6.8).

For an ordinary wildcard subscription, the client selects the descriptor using the concrete topic URI in each EVENT. For a subtree subscription, the client resolves `EVENT.Topic` to the root URI and appends each relative path in `Arguments` to identify the corresponding leaf (Section 9.3.3). Delivery controls such as `min_interval_ms` belong in SUBSCRIBE.Options. The successful SUBSCRIBE reply returns the subscription ID and echoes the controls the receiver accepted.

In this example the client uses an open session to a thermometer that handles both calls and subscriptions. It first reads a value, then subscribes to future measurements.

```text
->[6, 0, ""]
<-[9, 0, ["thermometer:Node", "sensor."]]
->[6, 1, "sensor"]
<-[9, 1, ["read&", "temperature!"]]
->[6, 2, "sensor.read"]
<-[9, 2, ["sensor.read`Read the latest temperature for a channel`&({channel:s})f`Temperature$degC`"]]
->[8, 3, "sensor.read", {"channel":"room"}]
<-[9, 3, [21.5]]
->[6, 4, "sensor.temperature"]
<-[9, 4, ["sensor.temperature`Emitted after each measurement`!{channel:s,value:f`Temperature$degC`,quality?:s}"]]
->[16, 5, "sensor.temperature", {"min_interval_ms":1000}]
<-[9, 5, 5233, {"min_interval_ms":1000}]
<-[13, 80, "sensor.temperature", {"channel":"room","value":21.7}]
```

#### 8.1.2. DESCRIBE options

`Options.full` and `Options.aliases` are independent booleans. Both default to `false` on each DESCRIBE request. Root and branch lookups list short child entries by default. With `"full": true`, each child entry expands in place with its descriptions and any type signature. Its name stays relative to the parent. Both modes list the same immediate children in the same order. To read a branch's own description or operation signature, request its parent with `"full": true`.

On root, branch and leaf lookups, the responder MUST include the `@<integer>` suffix for each returned member with an assigned alias when `aliases` is `true`. If `aliases` is omitted or `false`, the responder MUST omit all alias suffixes from that reply, including when `full` is `true` or the lookup uses an integer. Members without an assigned alias always omit the suffix. Previously advertised mappings remain valid for that peer until the session or binding ends (Section 5.1.3).

For example, the client subscribes by URI, then requests aliases. The node advertises method `get_guide` as 1 and topic `some_event` as 4. The client can now look up the event descriptor by number. Its existing subscription still receives `"some_event"` in EVENT.

```text
->[6, 16, ""]
<-[9, 16, ["display:Node", "get_guide&", "some_event!", "notice!"]]
->[16, 17, "some_event"]
<-[9, 17, 700]
<-[13, 79, "some_event", {"channel":"room"}]
->[6, 18, "", {"aliases": true}]
<-[9, 18, ["display:Node", "get_guide@1&", "some_event@4!", "notice!"]]
<-[13, 80, "some_event", {"channel":"hall"}]
->[6, 19, 4]
<-[9, 19, ["some_event`Emitted whenever a reading is ready`!{channel:s,quality?:s}"]]
```

On a higher-bandwidth link, the client can request all three full descriptors and their available aliases in a single exchange. In this example the node knows the client accepts DESCRIPTION (7).

```json
[6, 20, "", {"full": true, "aliases": true}]
```

```json
[7, 20, [
  "display:Node",
  "get_guide@1`Return the user guide URL`&()url",
  "some_event@4`Emitted whenever a reading is ready`!{channel:s,quality?:s}",
  "notice`Emitted when a notice is posted`!s"
]]
```

An older node ignores options it does not recognize (Section 6.1). If it ignores `aliases`, the client uses the canonical URIs. If the node ignores `full` or returns ERROR 413 because the full reply would exceed the message size limit, the client can use a short listing and request individual leaf descriptors by URI.

The client calls method 1, ends its URI subscription and subscribes using the integer `4`. That subscription receives `4` in EVENT. The subsequent `+` subscription receives the concrete topic names `"some_event"` and `"notice"`.

```text
->[8, 21, 1]
<-[9, 21, ["https://example.org/display/guide"]]
->[18, 22, 700]
<-[9, 22]
->[16, 23, 4]
<-[9, 23, 701]
<-[13, 81, 4, {"channel":"room","quality":"good"}]
->[18, 24, 701]
<-[9, 24]
->[16, 25, "+"]
<-[9, 25, 702]
<-[13, 82, "some_event", {"channel":"hall"}]
<-[13, 83, "notice", ["Ready"]]
```

##### 8.1.2.1. Description language

`DESCRIBE.Options.lang` is an optional string containing one well-formed BCP 47 language tag. It applies to that request. Tags can specify a language (`ru`), region (`pt-BR`), script and region (`sr-Latn-RS`), or an orthographic variant (`de-CH-1901`). [BCP 47 language tag syntax](https://datatracker.ietf.org/doc/html/rfc5646#section-2.1)

Localize the human-readable text in descriptions of nodes, branches, procedures, events and the fields of CALL arguments, CALL results and EVENT payloads. Preserve identifiers, URIs, aliases, field keys, types, field order and optional markers across languages. Units, ranges and allowed values keep their wire representations. When `full` is `false`, only the root node descriptor and direct leaf descriptors can contain descriptive text. The `full` and `aliases` options work independently of `lang`.

A responder supporting `lang` uses case-insensitive RFC 4647 lookup among its available catalogue languages, trying the exact tag and then progressively less specific tags. If the request omits `lang` or no tag matches, use the node's default language. Use the default wording for any description whose translation is missing. [RFC 4647 lookup](https://datatracker.ietf.org/doc/html/rfc4647#section-3.4)

When `lang` was requested, a supporting node includes the selected catalogue's tag in the trailing `Options.lang` of a successful DESCRIPTION (7) or RESULT (9), including on fallback. A non-string `lang` returns ERROR 420. A malformed tag such as `ru_RU` returns ERROR 400. When the request omits `lang`, the reply omits it too. Older nodes ignore `lang` under Section 6.1 and return their usual descriptions.

This probe has Russian and English catalogues. A request for `ru-RU` selects `ru`. Both replies describe the same `value` field and its `degC` unit.

```text
->[6, 26, "", {"full":true,"aliases":true,"lang":"ru-RU"}]
<-[7, 26, ["probe:Node","reading@4!{value:f`Температура$degC`}"], {"lang":"ru"}]
->[6, 27, 4, {"aliases":true,"lang":"en"}]
<-[9, 27, ["reading@4!{value:f`Temperature$degC`}"], {"lang":"en"}]
```

#### 8.1.3. Parsing DESCRIBE entries

Decode the DESCRIPTION (7) or RESULT (9) message as JSON or CBOR, then match each string in its `description` list separately. Select the patterns using the target of the original request.

| Input | Patterns to use |
| --- | --- |
| Root reply | Use `node` for the first entry and the child patterns for every following entry. |
| Branch reply | Use the child patterns for every entry. Their names are relative to the branch. An empty list requires no matches. |
| Direct leaf reply | Use the leaf patterns for the one full descriptor. Its name is the canonical URI, even when the request used an alias. |
| Contents of a description | Pass the text between one pair of `` ` `` characters to `meta`. |

The request context matters with loose URIs. For example, `a:b!` can be a root header with name `a` and interface `b!`, or a child event named `a:b`.

| Input string | Pattern | Selected captures |
| --- | --- | --- |
| `drive:Node,Controller` | `node` | `name="drive"`, `interfaces="Node,Controller"` |
| `drive:Motor Controller,Sensor` | `node` | `name="drive"`, `interfaces="Motor Controller,Sensor"` |
| `limits@12.` | Child `branch` | `name="limits"`, `alias="12"`, `kind="."` |
| `status.!` | Child `short` | `name="status"`, `kind=".!"` |
| ``sensor.read&`Read a channel`(s):url`` | Leaf `call` | `name="sensor.read"`, `op_description="Read a channel"`, `args="s"`, `result="url"` |
| `snapshot&()image` | Leaf `call` | `name="snapshot"`, `result="image"` |
| `set_label&(s?)b` | Leaf `call` | `args="s?"`, `result="b"` |
| `tags&(s?[])s[]?` | Leaf `call` | `args="s?[]"`, `result="s[]?"` |
| `labels!{version:i,*:s}` | Child `event` | `name="labels"`, `payload="{version:i,*:s}"` |
| `` velocity`Measured at the wheel`!f`speed$m/s` `` | Child `event` | `description="Measured at the wheel"`, ``payload="f`speed$m/s`"`` |
| `speed$m/s` | `meta` | `text="speed"`, `unit="m/s"` |
| `speed$m/s[0..50]@ACME` | `meta` | `unit="m/s"`, `low="0"`, `high="50"`, `manufacturer="ACME"` |

The `description` group captures text before the kind marker. The `op_description` group captures text immediately after `&` or `!`. For a nonempty `interfaces` capture, split on commas and trim each name.

The `args`, `result` and `payload` groups extract type expressions, including field descriptions. Validate each expression against Section 8.1 before using it. For example, both patterns capture `{*:i,*:s}`, but the grammar rejects the second wildcard. In `{*:{*:s}}` each wildcard belongs to a different dictionary, so the type is valid. For a numeric alias, check that the request enabled `aliases` and that the captured digits represent an integer between 0 and 9007199254740992 inclusive (Section 5.1.3). Apply the topic naming rules in Section 9.1 to concrete event topics.

##### Python

Compile the child and leaf patterns once. Each call to `fullmatch` consumes one complete entry.

```python
import re

component = r"[^\s.#@`]+?"
quoted = r"`[^`]*`"
contents = r"(?:`[^`]*`|[^`])+"
scalar = (
    r"(?:n|num|number|i|int|integer|s|str|string|url|image|b|bool|f|float|any"
    r"|[iu](?:8|16|32|64)|f32|d64)"
)
compound = rf"(?:\[(?!\]){contents}\]|<{contents}>|\{{{contents}\}})"
suffixes = r"\??(?:\[\]\??)*"
type_expr = rf"(?:{scalar}{suffixes}(?:\s*{quoted})?|{compound}{suffixes})"


def description_group(name):
    return rf"(?:`(?P<{name}>[^`]*)`\s*)?"


node = re.compile(
    r"(?P<name>[^`]+?)\s*" + description_group("description")
    + r":\s*(?P<interfaces>(?:[^\s,`][^,`]*(?:,\s*[^\s,`][^,`]*)*)?)"
)
meta = re.compile(
    r"(?P<text>[^`%#$<\[@]*)(?:%(?P<version>[^`#$<\[@]*))?"
    r"(?:#(?P<uid>[^`$<\[@]*))?(?:\$(?P<unit>[^`<\[@]*))?"
    r"(?:<(?P<choices>[^`,>]+(?:,[^`,>]+)*)>|\[(?P<low>[^`\]]+?)\.\.(?P<high>[^`\]]+)\])?"
    r"(?:@(?P<manufacturer>[^`]*))?"
)


def members(leaf=False):
    name = rf"{component}(?:\.{component})*?" if leaf else component
    head = rf"(?P<name>{name})(?:@(?P<alias>[0-9]+))?\s*"
    full = head + description_group("description")
    dot = "" if leaf else r"\.?"
    op = description_group("op_description")
    rules = {
        "call": (
            full + rf"(?P<kind>{dot}&)\s*" + op
            + rf"\(\s*(?P<args>{type_expr})?\s*\)\s*(?:(?::\s*)?(?P<result>{type_expr}))?"
        ),
        "event": full + rf"(?P<kind>{dot}!)\s*" + op + rf"(?P<payload>{type_expr}|\[\])",
    }
    if not leaf:
        rules["branch"] = full + r"(?P<kind>\.)"
        rules["short"] = head + r"(?P<kind>\.?[!&])"
    return {form: re.compile(source, re.S) for form, source in rules.items()}


def parse_entry(entry, patterns):
    for form, pattern in patterns.items():
        match = pattern.fullmatch(entry)
        if match:
            return form, match.groupdict()
    raise ValueError(f"Unrecognized DESCRIBE entry {entry!r}")


children = members()
leaves = members(leaf=True)
# Two entries from the motor branch listing with aliases enabled.
for entry in ["rpm!", "limits@12."]:
    form, fields = parse_entry(entry, children)
    print(form, "motor." + fields["name"], fields["alias"] or "-")
# short motor.rpm -
# branch motor.limits 12

_, method = parse_entry("camera.preview&(s):image", leaves)
print(method["args"], method["result"])  # s image

_, reading = parse_entry("velocity`Measured at the wheel`!f`speed$m/s`", children)
for note in re.findall(quoted, reading["payload"]):
    fields = meta.fullmatch(note[1:-1])
    print(fields["text"], fields["unit"])  # speed m/s
```

##### JavaScript

The anchors in `whole` limit each match to one complete entry. `exec` returns the named captures in `groups`.

```javascript
const raw = String.raw;
const component = /[^\s.#@`]+?/.source;
const quoted = /`[^`]*`/.source;
const contents = /(?:`[^`]*`|[^`])+/.source;
const scalar = /(?:n|num|number|i|int|integer|s|str|string|url|image|b|bool|f|float|any|[iu](?:8|16|32|64)|f32|d64)/.source;
const compound = raw`(?:\[(?!\])${contents}\]|<${contents}>|\{${contents}\})`;
const suffixes = /\??(?:\[\]\??)*/.source;
const typeExpr = raw`(?:${scalar}${suffixes}(?:\s*${quoted})?|${compound}${suffixes})`;

const whole = source => new RegExp("^(?:" + source + ")$", "su");
const descriptionGroup = name => "(?:`(?<" + name + ">[^`]*)`\\s*)?";

const node = whole(
  /(?<name>[^`]+?)\s*/.source + descriptionGroup("description")
  + /:\s*(?<interfaces>(?:[^\s,`][^,`]*(?:,\s*[^\s,`][^,`]*)*)?)/.source
);
const meta = whole(
  /(?<text>[^`%#$<\[@]*)(?:%(?<version>[^`#$<\[@]*))?/.source
  + /(?:#(?<uid>[^`$<\[@]*))?(?:\$(?<unit>[^`<\[@]*))?/.source
  + /(?:<(?<choices>[^`,>]+(?:,[^`,>]+)*)>|\[(?<low>[^`\]]+?)\.\.(?<high>[^`\]]+)\])?/.source
  + /(?:@(?<manufacturer>[^`]*))?/.source
);

function members(leaf = false) {
  const name = leaf ? raw`${component}(?:\.${component})*?` : component;
  const head = raw`(?<name>${name})(?:@(?<alias>[0-9]+))?\s*`;
  const full = head + descriptionGroup("description");
  const dot = leaf ? "" : raw`\.?`;
  const op = descriptionGroup("op_description");
  const rules = {
    call: whole(full + raw`(?<kind>${dot}&)\s*` + op
      + raw`\(\s*(?<args>${typeExpr})?\s*\)\s*(?:(?::\s*)?(?<result>${typeExpr}))?`),
    event: whole(full + raw`(?<kind>${dot}!)\s*` + op + raw`(?<payload>${typeExpr}|\[\])`)
  };
  if (!leaf) {
    rules.branch = whole(full + raw`(?<kind>\.)`);
    rules.short = whole(head + raw`(?<kind>\.?[!&])`);
  }
  return rules;
}

function parseEntry(entry, patterns) {
  for (const [form, pattern] of Object.entries(patterns)) {
    const match = pattern.exec(entry);
    if (match) return [form, match.groups];
  }
  throw new SyntaxError("Unrecognized DESCRIBE entry " + entry);
}

const children = members();
const leaves = members(true);
// Two entries from the motor branch listing with aliases enabled.
for (const entry of ["rpm!", "limits@12."]) {
  const [form, fields] = parseEntry(entry, children);
  console.log(form, "motor." + fields.name, fields.alias ?? "-");
}
// short motor.rpm -
// branch motor.limits 12

const [, method] = parseEntry("camera.preview&(s):image", leaves);
console.log(method.args, method.result);  // s image

const [, reading] = parseEntry("velocity`Measured at the wheel`!f`speed$m/s`", children);
for (const [note] of reading.payload.matchAll(new RegExp(quoted, "gu"))) {
  const { text, unit } = meta.exec(note.slice(1, -1)).groups;
  console.log(text, unit);  // speed m/s
}
```

## 9. Publish and Subscribe

Publish & Subscribe operations are mandatory for the respective roles. Section 6.2.1 defines the allowed success replies. The delivery controls in Section 9.3.1 and the subtree selectors in Section 9.3.3 are optional.

### 9.1. Topics

A topic's canonical name is a nonempty, case-sensitive URI (Section 5.1.1) consisting of one or more nonempty levels separated by dots. A topic name MUST NOT contain whitespace, `` ` ``, `+`, `#`, `@` or `*`. Subtree filters use `*` to select leaves and may use a leading `@` to address the root by alias (Section 9.3.3). A concrete topic may also have an advertised numeric alias (Section 5.1.3).

For a subscription to the entire catalogue (`**`), the empty string in `EVENT.Topic` identifies the catalogue root. Concrete publication topics remain subject to the nonempty URI rule.

In comparison to a message queue a topic is very lightweight. There is no need for a client to create the desired topic before publishing or subscribing to it, because a broker accepts each valid topic without any prior initialization.

Here are a few example topics:

    myhome.groundfloor.livingroom.temperature
    USA.California.San_Francisco.Silicon_Valley
    5ff4a2ce-e485-40f4-826c-b1a5d81be9b6.status
    Germany.Bavaria.car.2382340923453.latitude

`myhome.temperature` and `MyHome.Temperature` are distinct topics.

### 9.2. Wildcards

An ordinary subscription filter is a nonempty, dot-separated string. Each level MUST be a literal topic level from Section 9.1, a single `+`, or a single `#` in the last position. A filter without wildcards selects the exact topic name. A filter containing `*` must match the subtree selector grammar in Section 9.3.3. The `+` and `#` filters deliver ordinary publications.

__Single Level: +__

As the name already suggests, a single level wildcard is a substitute for one topic level. The plus symbol represents a single level wildcard in the topic.

Any topic matches to a topic including the single level wildcard if it contains an arbitrary string instead of the wildcard. For example a subscription to myhome.groundfloor.+.temperature would match or not match the following topics:

```itmp
+  myhome.groundfloor.kitchen.temperature
+  myhome.groundfloor.livingroom.temperature
-  myhome.groundfloor.livingroom.brightness
-  myhome.firstfloor.kitchen.temperature
-  myhome.groundfloor.kitchen.fridge.temperature
```

__Multi-Level: #__

The final `#` matches zero or more levels. For example, `myhome.groundfloor.#` matches both `myhome.groundfloor` and its descendants. The filter `#` matches every topic in the Realm visible to the Subscriber.

`myhome.groundfloor.#`

```itmp
+  myhome.groundfloor.kitchen.temperature
+  myhome.groundfloor.livingroom.temperature
+  myhome.groundfloor.livingroom.brightness
+  myhome.groundfloor.kitchen.fridge.temperature
-  myhome.firstfloor.kitchen.temperature
```

For example, `level0.level1.+.level4.#` is a valid filter. An embedded wildcard such as `level+` or a non-final `#` makes a filter invalid.

The following table provides examples of topic strings, and shows whether these strings are valid for ITMP publish/subscribe.

Topic string 	| ITMP subscribe |	ITMP publish
-------------|-------------|---------------
\# |    Yes |    No
\+ |    Yes |    No
.# |	No |	No
.+ |	No |	No
`###` |	No |	No
++ |	No |	No
#.# |	No |	No
+.+ |	Yes |	No
topic# |	No |	No
topic+ |	No |	No
`topic@4` | No | No
`topic.*` | Yes | No
`topic.*(one,nested.two)` | Yes | No
`topic.**` | Yes | No
`@12.**` | Yes | No
`@12.*` | Yes | No
`@12.*(one,nested.two)` | Yes | No
`topic@12.*` | No | No
`topic.*()` | No | No
`topic.*.child` | No | No
`**` | Yes | No
`.**` | No | No
`**(one)` | No | No
`topic.**.child` | No | No
`topic.**(one)` | No | No
topic.# |	Yes |	No
topic.+ |	Yes |	No
topic## |	No |	No
topic++ |	No |	No
topic.## |	No |	No
topic.++ |	No |	No
topic#.# |	No |	No
topic+.+ |	No |	No
topic.#.# |	No |	No
topic.+.+ |	Yes |	No
#topic |	No |	No
+topic |	No |	No
#.topic |	No |	No
+.topic |	Yes |	No
.#topic |	No |	No
.+topic |	No |	No
. |	No |	No
topic.#.topic |	No |	No
top+ic |	No |	No

#### 9.2.1 Best practices

##### Keep the topic short and concise

Messages carry the topic URI whenever a shared alias is unavailable. Short names reduce the size of those messages.

##### Use only ASCII characters, avoid non printable characters

Using non-ASCII UTF-8 character makes it really hard to find typos or issues related to the character set, because often they cannot be displayed correctly. Unless it is really necessary we recommend avoid using non-ASCII character in a topic.

##### Embed a unique identifier or the ClientId into the topic

In some cases it is very helpful, when the topic contains a unique identifier of the client the publish is coming from. This helps identifying, who send the message. Another advantage is the enforcement of authorization, so that only a client with the same ClientId as contained in the topic is allowed to publish to that topic. So a client with the id client1 is allowed to publish to client1.status, but not permitted to publish to client2.status.

##### Don’t subscribe to \#

Sometimes it is necessary to subscribe to all messages, which are transferred over the broker, for example when persisting all of them into a database. This should not be done by using a ITMP client and subscribing to the multi level wildcard. The reason is that often the subscribing client is not able to process the load of messages that is coming its way. Especially if you have a massive throughput. Our recommended solution is to implement an extension in the ITMP broker.

##### Don’t forget extensibility

Topics are a flexible concept and there is no need to preallocate them in any kind of way, regardless both the publisher and subscriber need to be aware of the topic. So it is important to think about how they can be extended in case you are adding new features to your product. For example when your smart home solution is extended by some new sensors, it should be possible to add these to your topic tree without changing the whole topic hierarchy.

##### Use specific topics, instead of general ones

When naming topics it is important not to use them like a queue, for example using only one topic for all messages is a anti pattern. You should use as specific topics as possible. So if you have three sensors in your living room, you should use topics myhome.livingroom.temperature, myhome.livingroom.brightness and myhome.livingroom.humidity, instead of sending all values over myhome.livingroom. A client can poll each topic for its latest available value (Section 10.2.1).

### 9.3. Subscribing and Unsubscribing

The message flow between Clients implementing the role of Subscriber and Routers implementing the role of Broker for subscribing and unsubscribing involves the following messages:

1. "SUBSCRIBE"
2. "UNSUBSCRIBE"
3. "SUBSCRIBED" or "RESULT" for a successful subscription
4. "UNSUBSCRIBED" or "RESULT" for a successful unsubscription
5. "ERROR"

A Subscriber may subscribe to zero, one or more topics, and a Publisher publishes to topics without knowledge of subscribers.
After the Broker accepts SUBSCRIBE, the Subscriber receives matching future events asynchronously, subject to the accepted delivery options. A new subtree subscription starts with a snapshot of current values.
A subscription lasts for the duration of a session, unless a Subscriber opts out from a previously established subscription via the "UNSUBSCRIBE" message.
A Subscriber may attach several local handlers to one subscription.

#### 9.3.1. SUBSCRIBE

A Subscriber communicates its interest in a topic to a Broker by sending a "SUBSCRIBE" message:

```itmp
[SUBSCRIBE, Request:id, Topic:filter|alias, Options:dict]
```

where

"Request" is the Subscriber's request ID (Section 5.1.2).

"Options" is an optional dictionary. For an ordinary filter, omitting it or sending `{}` requests every matching event as it arrives.

"Topic" is a filter string (Section 9.2) or an advertised integer alias for one exact topic. A URI or ordinary wildcard filter selects delivery by name. An integer selects delivery by alias. A subtree selector is always a string and selects the address form with its root (Section 9.3.3). The Broker resolves aliases for matching and preserves the chosen form for every EVENT. An unknown or unadvertised alias returns ERROR 404. An exact alias subscription requires an event topic, and a subtree selector requires a branch. Using a known alias for an incompatible operation returns ERROR 405.

_Example_

```json
[16, 713845233, "com.myapp.mytopic1", {}]
```

The Broker returns SUBSCRIBED or RESULT on success, or ERROR on rejection.

```itmp
[SUBSCRIBED, SUBSCRIBE.Request:id, Subscription:id, Options:dict]
[RESULT, SUBSCRIBE.Request:id, Subscription:id, Options:dict]
```

where

"SUBSCRIBE.Request" MUST be the ID from the original request.

"Subscription" MUST be an ID chosen by the Broker for the subscription.

_Example_

```json
[9, 713845233, 5233]
```

Repeating an ordinary SUBSCRIBE on the same session with the same filter, address form and effective options MUST return the existing subscription ID and preserve its delivery state. A URI and its integer alias create separate subscriptions with distinct IDs, as do different filters or effective options. For subtree selectors, see Section 9.3.3. An ID may be shared across sessions. Each Subscriber has its own delivery state.

##### Optional delivery controls

| SUBSCRIBE option | Type and default | Delivery rule |
| --- | --- | --- |
| `min_interval_ms` | Non-negative integer, default `0` | Minimum time in milliseconds between EVENT sends, measured per concrete topic for ordinary subscriptions and across the whole subscription for subtree delivery. Zero allows immediate delivery. |
| `changes_only` | Boolean, default `false` | For ordinary subscriptions, send the first matching payload and subsequently send only changes from the last payload delivered for that topic. Subtree selectors always report changes after their initial snapshot. |

For ordinary subscriptions, the Broker, or the Publisher accepting SUBSCRIBE on a direct link, sends the first matching event for each concrete topic as soon as it arrives after the successful SUBSCRIBE reply. It measures the interval from its last send on a monotonic clock. An event arriving after the interval is eligible immediately. During the interval the sender keeps only the newest pending event for that topic. At expiry it sends the pending event unless `changes_only` suppresses it. An idle topic produces no events. A wildcard subscription keeps independent intervals for its matching topics.

When both options apply, compare the newest payload with the last delivered payload at send time. A suppressed event leaves the time of the last send unchanged. Compare decoded Arguments recursively by value and type, with numbers compared by value, lists in order and dictionaries independent of key order. Omitted Arguments are equivalent to an empty list. Event IDs and Options are excluded from the comparison.

The Broker MUST echo each requested delivery option it applies, with its exact value, in the trailing Options of SUBSCRIBED or RESULT. Unsupported options are ignored and omitted from the reply under Section 6.1. An absent echo gives the Subscriber no guarantee for that option. For a supported option the Broker returns ERROR 420 for a wrong type, 400 for a negative interval, or 406 if it cannot honor an otherwise valid value. On error it leaves existing subscriptions unchanged.

For an ordinary subscription with an interval of `N > 0` milliseconds the rate limit is `1000 / N` events per second per topic. In this example the Subscriber requests at most two temperature updates per second and suppresses unchanged readings.

```json
[16, 41, "sensor.temperature", {"min_interval_ms": 500, "changes_only": true}]
```

The Broker accepts both options and assigns subscription ID 5233.

```json
[9, 41, 5233, {"min_interval_ms": 500, "changes_only": true}]
```

If readings 20, 21 and 22 arrive at 0, 100 and 300 ms, the Broker sends 20 at 0 ms and 22 at 500 ms. A subsequent reading of 22 is suppressed.

When the request for subscription cannot be fulfilled by the Broker, the Broker sends back an "ERROR" message to the Subscriber

```itmp
[ERROR, SUBSCRIBE.Request:id, Code:integer, Description:string, Options:dict]
```

where

"SUBSCRIBE.Request" MUST be the ID from the original request.

"Code" MUST be an code that gives the error of why the request could not be fulfilled.

"Description" MUST be a string that gives the error of why the request could not be fulfilled.

_Example_

```json
[5, 713845233, 401, "not authorized"]
```

#### 9.3.2. UNSUBSCRIBE

When a Subscriber is no longer interested in receiving events for a subscription it sends an "UNSUBSCRIBE" message

```itmp
[UNSUBSCRIBE, Request:id, Subscription:id|filter, Options:dict]
```

where

"Request" is the Subscriber's request ID (Section 5.1.2).

"Subscription" is the ID returned by SUBSCRIBE or, for a subscription created with a filter string, that original string including its root address form. For an exact integer-alias subscription, use the returned subscription ID. An integer in UNSUBSCRIBE always selects a subscription ID. For example, `[18, 42, 5233]` removes the subscription in Section 9.3.1. The Broker looks only at the requesting session. A filter identifying multiple subscriptions returns ERROR 409 and removes none. An unknown ID or filter returns ERROR 404.

_Example_

```json
[18, 85346237, "com.myapp.mytopic1"]
```

On success, the Broker discards the subscription's pending events and delivery state before sending UNSUBSCRIBED or RESULT. It MUST NOT send further events for that subscription after the reply.

```itmp
[UNSUBSCRIBED, UNSUBSCRIBE.Request:id, Options:dict]
[RESULT, UNSUBSCRIBE.Request:id, Options:dict]
```

where

"UNSUBSCRIBE.Request" MUST be the ID from the original request.

_Example_

```json
[9, 85346237]
```

When the request fails, the Broker sends an "ERROR"

```itmp
[ERROR, UNSUBSCRIBE.Request:id, Code:integer, Description:string, Options:dict]
```

where

"UNSUBSCRIBE.Request" MUST be the ID from the original request.

"Code" MUST be an code that gives the error of why the request could not be fulfilled.

"Description" MUST be a string that gives the error of why the request could not be fulfilled.

_Example_

```json
[5, 85346237, 404, "No such subscription"]
```

#### 9.3.3. Subtree subscriptions (optional)

A Subscriber requests the current values of selected leaves and subsequent changes by sending a subtree selector as the `Topic` string of SUBSCRIBE (16). The table assumes the node supports subtree subscriptions and advertised the branch `subroot_path@12.` in response to DESCRIBE with `"aliases": true`. The `.` marker lets a client browse the branch on any node, including nodes that only support ordinary subscriptions.

| `SUBSCRIBE.Topic` (string) | Leaves delivered | `EVENT.Topic` |
| --- | --- | --- |
| `subroot_path.*` | All visible leaves exactly one level below `subroot_path`. | `"subroot_path"` |
| `@12.*` | All visible leaves exactly one level below `subroot_path`. | `12` |
| `subroot_path.**` | All visible, readable leaves at any depth below `subroot_path`. | `"subroot_path"` |
| `@12.**` | The same recursive selection using the root alias. | `12` |
| `**` | All visible, readable leaves in the responding peer's catalogue, including top-level leaves. | `""` |
| `subroot_path.*(element1,element2)` | Exactly the two named leaves. | `"subroot_path"` |
| `subroot_path.*(element1,motor.rpm)` | The direct leaf `element1` and the leaf `rpm` under `motor`. | `"subroot_path"` |
| `@12.*(element1,motor.rpm)` | The same two leaves, with the keys `"element1"` and `"motor.rpm"`. | `12` |

```itmp
<subtree filter> ::= '**' | <root> ( '.**' | '.*' [ '(' <path> { ',' <path> } ')' ] )
<root> ::= <level> { '.' <level> } | '@' <decimal alias>
<path> ::= <level> { '.' <level> }
```

Bare `**` starts at the same catalogue root as DESCRIBE with `""`. For this subscription the EVENT keys are full canonical leaf URIs, with no leading dot. The first snapshot is `{}` if the catalogue has no visible, readable leaves. Later updates include newly visible leaves. The ordinary `#` filter delivers individual publications on their concrete topics (Section 9.2).

```text
->[16, 63, "**"]
<-[17, 63, 715]
<-[13, 92, "", {"online":true,"storage.D.free_gib":12,"motor.rpm":900}]
<-[13, 93, "", {"motor.rpm":950}]
```

Identify the root branch by its literal topic path or by `@` followed by the decimal digits of its advertised alias (Section 5.1.3). The `@` prefix is valid only at the start of the selector. For example, `12.*` addresses the URI `"12"`, while `@12.*` addresses alias `12`. Each listed path is relative to the resolved root and consists of nonempty, case-sensitive literal topic levels (Section 9.1). Inside the list, `(`, `)` and `,` serve only as delimiters. Whitespace, wildcards within a path, empty items and nested lists are invalid. Path order and repetition do not affect the selection. For subtree delivery, a leaf is a terminal node with a readable application value.

##### Selecting the depth

`storage.*` selects leaves one catalogue level below `storage` and delivers each selected value in full. For example, if `storage.D` is a leaf with the value `{"free_gib":12,"health":{"wear":3}}`, its snapshot entry is `{"D":{"free_gib":12,"health":{"wear":3}}}`. The nested `wear` field travels with the disk value.

If the catalogue instead exposes `D` as a branch with leaves `storage.D.free_gib` and `storage.D.health.wear`, `storage.*` skips that branch. Use `storage.D.*` to receive its direct leaves, including `free_gib`. To select both leaves from the original root, use `storage.*(D.free_gib,D.health.wear)`. The EVENT topic is then `storage`, and its snapshot contains `{"D.free_gib":12,"D.health.wear":3}`.

Use `storage.**` to select all visible, readable leaves below `storage`, including leaves that appear after the initial snapshot. The root itself is excluded. Recursion follows catalogue branches and delivers each leaf value in full, including a dictionary-valued leaf. The recursive selector ends at `**`. Use `.*(path1,path2)` for an explicit list of paths.

For example, this catalogue exposes individual readings under disks C and D. The first EVENT contains the complete snapshot with dotted paths relative to `storage`. When D's wear reading changes, the next EVENT contains only that path.

```text
->[16, 60, "storage.**"]
<-[17, 60, 714]
<-[13, 90, "storage", {"C.free_gib":80,"D.free_gib":12,"D.health.wear":3}]
<-[13, 91, "storage", {"D.health.wear":4}]
```

##### Snapshot and updates

On accepting a subtree subscription, the sender MUST immediately follow SUBSCRIBED (17) or RESULT (9) with one complete snapshot. The snapshot and all updates use the standard EVENT (Section 9.4.1). `Request` is an event ID chosen by the sender. For every EVENT on this subscription, `Topic` MUST be the empty string for bare `**`, the root URI string for a named branch, or the bare integer for `@<decimal alias>`. `Arguments` is a JSON object or CBOR map keyed by relative path. Each entry holds the leaf's application value. Scalars are encoded directly, and a list or dictionary retains its declared shape. Keys always use names, including when a leaf has a numeric alias.

For example, `subroot_path` has three direct leaves and a branch named `motor`. Both peers here accept the request-specific replies in Section 6.2.1. The snapshot arrives even if all three values have been stable for hours. Changing `element1` from 34 to 35 then produces a one-key update.

```text
->[16, 50, "subroot_path.*"]
<-[17, 50, 710]
<-[13, 80, "subroot_path", {"element1":34,"element2":"some","element3":true}]
<-[13, 81, "subroot_path", {"element1":35}]
->[18, 51, 710]
<-[19, 51]
```

The next subscription addresses the same root by alias and selects two leaves at different depths. Both EVENTs carry the integer topic `12`. A change to `motor.rpm` appears under the same dotted key as in the snapshot.

```text
->[16, 52, "@12.*(element1,motor.rpm)"]
<-[9, 52, 711]
<-[13, 82, 12, {"element1":35,"motor.rpm":900}]
<-[13, 83, 12, {"motor.rpm":940}]
```

The sender establishes the snapshot and starts tracking changes at the same logical point. It queues later changes until the snapshot is sent. For an existing root, `root.*` yields `{}` if it selects no direct leaves, and `root.**` yields `{}` if it selects no descendant leaves. An explicitly named path must resolve to a readable leaf. A missing root or named leaf returns ERROR 404, and normal authorization errors apply. If the sender cannot provide a complete current snapshot, it rejects SUBSCRIBE before acknowledging it (ERROR 406, or 413 if the snapshot exceeds the message size limit).

Each update reports changes since the last delivery. Replace each supplied value and keep cached values for keys omitted from the update. For a statically named leaf such as `tags!s[]?`, `{"tags":[]}` sets its value to an empty array and `{"tags":null}` sets its value to null. For a disappearing child exposed through `*:T`, apply the removal rule below. A newly visible direct leaf under `root.*` appears under its own name with its first value. The sender suppresses unchanged values and empty updates. The Subscriber can refresh the entire view by unsubscribing and subscribing again.

For example, suppose `plant` has direct leaves `enabled!b` and `labels!{version:i,*:s}`, and a deeper leaf `plant.motor.rpm`. In DESCRIBE, `*:s` describes fields inside the value of `labels`. In SUBSCRIBE, `plant.*` selects the two direct leaves. When `color` changes, the update carries the entire new value of the `labels` leaf.

```text
->[16, 54, "plant.*"]
<-[17, 54, 712]
<-[13, 84, "plant", {"enabled":true,"labels":{"version":2,"color":"green"}}]
<-[13, 85, "plant", {"labels":{"version":2,"color":"blue"}}]
```

The selector `plant.*(enabled,motor.rpm)` can reach the deeper catalogue leaf by its dotted path. A dictionary key such as `color` does not create a child topic. In this catalogue, `plant.*(labels.color)` therefore returns ERROR 404.

`changes_only` applies to ordinary subscriptions. For subtree selectors, an accepted `min_interval_ms` applies only to updates and is measured across the subscription from the last send, including the snapshot. At each permitted send, compare each pending path's presence and, if present, its current value with the last delivered state (Section 9.3.1).

Each accepted subtree SUBSCRIBE creates a separate subscription with its own ID, even when selectors share a root or are identical. Delivery of changes that match multiple subscriptions is implementation-defined. UNSUBSCRIBE with the ID from the reply ends that subscription (Section 9.3.2).

##### Removal of a wildcard member

When a branch exposes the members of `{*:T}` as child topics, a null update for one of those children means that the named member has disappeared. Remove that member and its cached contents. A later value for the same name creates it again. A complete snapshot includes only members that currently exist.

For example, the branch descriptor `storage.!{*:{free_gib:i}}` describes a disk dictionary. This node also exposes each installed disk as a child topic. A subscriber to `storage.*` first sees disks C and D. Ejecting D removes only D. Reinserting it delivers its current value.

```text
->[16, 55, "storage.*"]
<-[17, 55, 713]
<-[13, 86, "storage", {"C":{"free_gib":80},"D":{"free_gib":12}}]
<-[13, 87, "storage", {"D":null}]
<-[13, 88, "storage", {"D":{"free_gib":16}}]
```

An ordinary subscriber to the concrete topic `storage.D` receives the ejection as `[13,89,"storage.D",[null]]`. The one-element Arguments list carries the removal marker even though a present disk has an object value. The subtree form above carries the marker under the relative key `D`.

The marker applies to updates for the wildcard child itself. In a complete dictionary of type `{*:T?}`, `{"D":null}` contains a present key and `{}` contains none. To report an unknown reading through child updates while a disk is still installed, use a nullable field such as `{"free_gib":null}` with the member type `{free_gib:i?}`.

##### Compatibility with older peers

Recursive delivery is optional even for a peer that supports `root.*`. The peer receiving SUBSCRIBE (a Broker or a Publisher on a direct link) MUST return ERROR 501 if it recognizes the requested selector but does not implement that delivery mode. It MUST return ERROR 400 for malformed syntax. Both errors echo the request ID and create no subscription. A peer using an earlier grammar may report ERROR 400 for `root.**` or bare `**`.

```text
->[16, 53, "subroot_path.*"]
<-[5, 53, 501, "Subtree subscriptions are not supported"]
->[16, 61, "storage.**"]
<-[5, 61, 501, "Recursive subtree subscriptions are not supported"]
->[16, 62, "storage.**(D.free_gib)"]
<-[5, 62, 400, "A recursive subtree selector cannot include a path list"]
```

If recursive delivery is unavailable but the peer supports `root.*`, the Subscriber can use DESCRIBE to discover branches and subscribe to their direct leaves separately. Earlier loose topic rules allowed a literal `*`, so some older nodes may acknowledge a name-based selector as an ordinary topic. The Subscriber initializes its view from the snapshot with the root address requested in SUBSCRIBE. If the snapshot never arrives, it can unsubscribe using the returned subscription ID after a local timeout.

### 9.4. Publishing and Events

The message flow between Publishers, a Broker and Subscribers for publishing to topics and dispatching events involves the following messages:

1. "EVENT"
2. "PUBLISH"
3. "PUBLISHED" or "RESULT" for an accepted PUBLISH
4. "ERROR"

#### 9.4.1. EVENT

A Publisher sends an EVENT to a Broker, and a Broker or directly connected Publisher can send an EVENT to a Subscriber.

```itmp
[EVENT, Request:id, Topic:uri|alias, Arguments, Options:dict]
```

`Request` is an ephemeral ID chosen by the sender. For delivery to a Subscriber, `Topic` MUST use the address form chosen in SUBSCRIBE for the lifetime of that subscription. An exact URI or an ordinary `+` or `#` filter yields the concrete topic URI. An exact integer alias yields that integer. A subtree selector yields the root URI for a named root, the integer for an `@`-prefixed root, or `""` for bare `**` (Section 9.3.3).

For an EVENT published to a Broker outside a subscription, the sender uses the canonical topic URI until it advertises that topic's alias to the Broker, then uses the integer on that session or binding (Section 5.1.3).

`Arguments` is the application's list or dictionary and may be empty. Subtree snapshots and updates always include a dictionary in `Arguments`, even when the initial snapshot is `{}`. The optional trailing `Options` dictionary can identify a matching subscription (Section 6.4.3.1). EVENT receives no reply.

A receiver MUST silently discard any EVENT it cannot accept, including one with an invalid topic. A Publisher that needs a reply uses PUBLISH.

_Example_

```json
[13, 239714735, "com.myapp.mytopic1"]
```

_Example_

```json
[13, 239714735, "com.myapp.mytopic1", ["Hello, world!"]]
```

_Example_

```json
[13, 239714735, "com.myapp.mytopic1", {"color": "orange", "sizes": [23, 42, 7]}]
```

##### Best Practice

Use Event when …

* You have a complete or almost stable connection between sender and receiver. A classic use case is when connecting a test client or a front-end application to a MQTT broker over a wired connection.
* You don’t care if one or more messages are lost once a while. That is sometimes the case if the data is not that important or will be send at short intervals, where it is okay that messages might get lost.
* You can tolerate losing events between sessions. EVENT provides no offline queue or replay.

#### 9.4.2. PUBLISH

When a Publisher requests to publish an event to some topic, it sends a "PUBLISH" message to a Broker:

```itmp
[PUBLISH, Request:id, Topic:uri|alias, Arguments, Options:dict]
```

where

"Request" is the Publisher's request ID (Section 5.1.2).

"Topic" identifies the concrete URI being published. A Publisher MAY use the integer alias it advertised for that URI to the receiving peer (Section 5.1.3).

"Arguments" is a list or dictionary of application-level event payload elements. The list or dictionary may be of zero length.

"Options" is a dictionary that allows to provide additional publication request details in an extensible way. This is described further below.

If the Broker accepts a publication, it routes the event to matching current subscriptions according to their delivery options and returns PUBLISHED or RESULT to the Publisher. If it rejects the publication, it returns ERROR.

_Example_

```json
[14, 239714735, "com.myapp.mytopic1"]
```

_Example_

```json
[14, 239714735, "com.myapp.mytopic1", ["Hello, world!"]]
```

_Example_

```json
[14, 239714735, "com.myapp.mytopic1", {"color": "orange", "sizes": [23, 42, 7]}]
```

##### Best Practice

Use PUBLISH when the Publisher needs confirmation that the Broker accepted the publication. Receipt by a Subscriber is unconfirmed. If the connection closes before the reply arrives, the outcome is unknown and retrying may deliver a duplicate. Applications requiring deduplication can carry a stable event ID in the payload and reuse it on retry.

The Broker acknowledges an accepted publication with one of these replies.

```itmp
[PUBLISHED, PUBLISH.Request:id, Publication:id, Options:dict]
[RESULT, PUBLISH.Request:id, Publication:id, Options:dict]
```

where

"PUBLISH.Request" is the ID from the original publication request.

"Publication" is an ID chosen by the Broker for the publication.

_Example_

```json
[9, 239714735, 4429313566]
```

#### 9.4.3. Publish ERROR

When the PUBLISH request for publication cannot be fulfilled by the Broker, the Broker sends back an "ERROR" message to the Publisher

```itmp
[ERROR, PUBLISH.Request:id, Code:integer, Description:string, Options:dict]
```

where

"PUBLISH.Request" is the ID from the original publication request.

"Code" is a non-negative integer identifying the publication error.

_Example_

```json
[5, 239714735, 401, " not authorized"]
```

## 10. Remote Procedure Calls

The Basic Profile requires CALL, RESULT and ERROR for the applicable RPC roles. Extended RPC adds ARGUMENTS, PROGRESS and CANCEL as one optional Advanced Profile feature. Each peer advertises `"rpc_extended": true` in its participating role dictionary (`caller`, `callee` or `dealer`) in CONNECT or CONNECTED (Section 7.1). A link uses Basic RPC unless both roles advertise support or both endpoints enable Extended RPC in a sessionless binding.

On an enabled link, the Caller selects Extended RPC for a call by sending null Arguments (streamed input) or setting `CALL.Options.rpc_extended` to `true` (for example, to request progress with ordinary input). Only calls selected this way may use ARGUMENTS, PROGRESS or CANCEL. A peer receiving an extended CALL on a Basic link MUST return ERROR 501 before forwarding or executing it. For an extended CALL, the Dealer MUST preserve the selection when forwarding to the Callee, or return ERROR 501 before forwarding if the Callee's link is Basic.

### 10.2. Calling

A Caller starts a call with CALL. The final reply is either RESULT or ERROR. An extended call may also carry streamed arguments, progress updates or a cancellation request before the final reply.

The execution of remote procedure calls is asynchronous, and there may be more than one call outstanding. A call is called outstanding (from the point of view of the Caller), when a (final) result or error has not yet been received by the Caller.

#### 10.2.1. CALL

When a Caller wishes to call a remote procedure, it sends a "CALL" message to a Dealer:

```itmp
[CALL, Request:id, Procedure:uri|alias, Arguments, Options:dict]
```

where

"Request" is the Caller's request ID (Section 5.1.2).

"Options" is a dictionary that allows to provide additional call request details in an extensible way. This is described further below.

"Procedure" is the URI to call or its numeric alias advertised by the receiving peer. Both forms select the same resource, including when polling an event topic.
A CALL to a known event topic polls its latest available event. It returns the event Arguments in RESULT, or ERROR 306 if no event is available. Polling does not consume the event or create a subscription. Retention is optional.

"Arguments" is a list of positional arguments or a dictionary of keyword arguments, and may be empty or omitted. An explicit `null` selects Extended RPC and signals that ARGUMENTS messages will supply the input.

_Example_

```json
[8, 7814135, "com.myapp.ping"]
```

_Example_

```json
[8, 7814135, "com.myapp.echo", ["Hello, world!"]]
```

_Example_

```json
[8, 7814135, "com.myapp.add2", [23, 7]]
```

_Example_

```json
[8, 7814135, "com.myapp.user.new", {"firstname": "John", "surname": "Doe"}]
```

#### 10.2.2. RESULT

If the Callee is able to successfully process and finish the execution of the call, it answers by sending a "RESULT" message to the Dealer:

```itmp
[RESULT, CALL.Request:id, Arguments, Options:dict]
```

where

"CALL.Request" is the ID from the original invocation request.

"Arguments" is a list of positional result elements (each of arbitrary type) or dictionary of keyword result elements (each of arbitrary type). The Arguments may be empty or even omitted.

"Options"is a dictionary that allows to provide additional options.

_Example_

```json
[9, 6131533]
```

_Example_

```json
[9, 6131533, ["Hello, world!"]]
```

_Example_

```json
[9, 6131533, [30]]
```

_Example_

```json
[9, 6131533, {"userid": 123, "karma": 10}]
```

#### 10.2.3. ARGUMENTS

To stream input, the Caller sends CALL with null Arguments followed by ARGUMENTS messages. Sequence numbers start at zero and increase by one for each chunk. An ARGUMENTS message containing only the request ID and next sequence number ends the input.

```itmp
[CALL, Request:id, Procedure:uri|alias, null, Options:dict]
[ARGUMENTS, CALL.Request:id, 0, Arguments, Options:dict]
[ARGUMENTS, CALL.Request:id, 1, Arguments, Options:dict]
[ARGUMENTS, CALL.Request:id, 2]
[RESULT, CALL.Request:id, Arguments, Options:dict]
```

where

"CALL.Request" is the ID from the original invocation request.

"Arguments" carries a list of positional input values or a dictionary of keyword input values. An explicit `[]` or `{}` consumes one sequence number and leaves the stream open. The three-element end marker has no Options field.

"Options" is an optional dictionary on a data chunk.

_Example_

```text
->[8, 6131533,"fill",null]
->[10, 6131533,0,[5]]
->[10, 6131533,1,[25]]
->[10, 6131533,2,[]]
->[10, 6131533,3,[65]]
->[10, 6131533,4]
<-[9, 6131533]
```

_Example_

```text
->[8, 6131533, "add_user", null]
->[10, 6131533, 0, {"userid": 123}]
->[10, 6131533, 1, {"karma": 10}]
->[10, 6131533, 2, {}]
->[10, 6131533, 3, {"level": 3}]
->[10, 6131533, 4]
<-[9, 6131533]
```

#### 10.2.4. PROGRESS

For an extended call, the Callee may send intermediate results in PROGRESS messages before the final RESULT or ERROR. PROGRESS has its own sequence starting at zero and increasing by one per message.

```itmp
[PROGRESS, CALL.Request:id, 0, Arguments, Options:dict]
[PROGRESS, CALL.Request:id, 1, Arguments, Options:dict]
[PROGRESS, CALL.Request:id, 2, Arguments, Options:dict]
[PROGRESS, CALL.Request:id, 3, Arguments, Options:dict]
[RESULT, CALL.Request:id, Arguments, Options:dict]
```

where

"CALL.Request" is the ID from the original invocation request.

"Arguments" is a list of positional result elements (each of arbitrary type) or dictionary of keyword result elements (each of arbitrary type). The Arguments may be empty or even omitted.

"Options" is a dictionary that allows to provide additional options.

_Example_

```text
->[8, 6131533, "com.myapp.report", [], {"rpc_extended": true}]
<-[11, 6131533,0,["5%"]]
<-[11, 6131533,1,["25%"]]
<-[11, 6131533,2,["65%"]]
<-[11, 6131533,3,["95%"]]
<-[9, 6131533]
```

_Example_

```text
<-[11, 6131533, 0, ["preparing for Hello, world!"]]
<-[9, 6131533, ["Hello, world!"]]
```

_Example_

```text
<-[11, 6131533, 0, [330]]
<-[11, 6131533, 1, [530]]
<-[11, 6131533, 2, [360]]
<-[9, 6131533, [30]]
```

_Example_

```text
<-[11, 6131533, 0, {"userid": 123}]
<-[11, 6131533, 1, {"karma": 10}]
<-[11, 6131533, 2, {"level": 3}]
<-[9, 6131533, {}]
```

#### 10.2.5. CANCEL

The Caller may request cancellation of an outstanding extended call by sending CANCEL to the Dealer. The call ends with its final RESULT or ERROR.

`[PROGRESS, CALL.Request:id, 0, Arguments, Options:dict]`

`[PROGRESS, CALL.Request:id, 1, Arguments, Options:dict]`

`[CANCEL, CALL.Request:id, Options:dict]`

`[RESULT, CALL.Request:id, Arguments, Options:dict]`

where

"CALL.Request" is the ID from the original invocation request.

"Arguments" is a list of positional result elements (each of arbitrary type) or dictionary of keyword result elements (each of arbitrary type). The Arguments may be empty or even omitted.

"Options" is a dictionary that allows to provide additional options.

_Example_

`[11, 6131533,0,["5%"]]`

`[11, 6131533,1,["25%"]]`

`[12, 6131533]`

`[9, 6131533]`

_Example_

`[11, 6131533, 0, [330]]`

`[12, 6131533]`

`[5, 6131533, 409, "Process aborted"]`

#### 10.2.6. ERROR

If the Callee is unable to process or finish the execution of the call, or the application code implementing the procedure raises an exception or otherwise runs into an error, the Callee sends an "ERROR" message to the Dealer:

`[ERROR, CALL.Request:id, Code:integer, Description:string, Options:dict]`

where

"CALL.Request" is the ID from the original "CALL" request previously sent by the Dealer to the Callee.

"Options" is a dictionary with additional error Options.

"Code" is an integer that identifies the error of why the request could not be fulfilled.

_Example_

`[5, 6131533, 504, "time out", {"severity": 3}]`

## 11. Error codes

ITMP pre-defines the following error codes. ITMP peers MUST use only the defined error messages. The rules for sending ERROR apply to requests that expect a reply. Rejected EVENT messages are discarded as specified in Section 9.4.

* 202 Session closure acknowledged
* 304 Not Modified
* 306 No Event (if CALL to event topic but no event this time)

* 400 Bad Request
* 401 Unauthorized
* 403 Forbidden
* 404 Not Found
* 405 Method Not Allowed
* 406 Not Acceptable
* 409 Conflict.
* 410 Gone.
* 413 Request Entity Too Large
* 414 Request-URI Too Large
* 418 I'm a teapot
* 419 Format error
* 420 Type error
* 429 Too Many Requests

* 500 Internal Server Error
* 501 Not Implemented
* 504 Timeout
* 507 Insufficient Storage
* 512 Bad Argument
* 513 Session Closing
* 514 Close Realm

### 11.1. 400 Bad request

If a request that expects a reply contains an invalid URI or topic filter, the receiver MUST return ERROR 400 with the original request ID. For example, a PUBLISH to `sensor.#` receives ERROR 400 because wildcards are only valid in subscription filters. An EVENT to that topic is silently discarded.

### 11.2. 401 Unauthorized

When a Peer needs authorization they MUST respond with an "ERROR" message and give the code 401 for any requests except CONNECT
A join, call, register, publish or subscribe failed, since the Peer is not authorized to perform the operation.

A Dealer or Broker could not determine if the Peer is authorized to perform a join, call, register, publish or subscribe, since the authorization operation _itself_ failed. E.g. a custom authorizer did run into an error.

### 11.3. 403 Forbidden

When a Peer restrict using some methods or arguments they MUST respond with an "ERROR" message and give the code 403 for any requests that violate restrictions

### 11.4. 404 Not Found

The requested Realm, resource or subscription could not be found.

### 11.5. 405 Method Not Allowed

The operation is undefined for this resource, for example PUBLISH to a URI identifying a procedure.

### 11.6. 406 Not Acceptable

The peer recognizes a valid request but cannot satisfy a requested option or supply the complete initial snapshot for a subtree selector (Section 9.3.3).

### 11.7. 413 Request Entity Too Large

A Node could not perform a call or other action, since message is too large.

### 11.8. 414 Request-URI Too Large

The requested URI exceeds the length the node accepts.

### 11.9. 418 I'm a teapot

A Node is teapot.

### 11.10. 429 Too Many Requests

A Node could not perform a call or other action, since message is coming to fast.

### 11.11. 419 Format error

A Node could not perform a call or other action, since message has bad format.

### 11.12. 420 Type error

A Node could not perform a call or other action, since message components has bad type.

### 11.13. 421 Reserved...

reserved code

### 11.14. 500 Internal Server Error

A Node could not perform a call or other action, since internal error.

### 11.15. 501 Not Implemented

The peer cannot implement the requested operation. Examples include an extended CALL on a Basic RPC link (Section 10) and a recognized subtree selector on a receiver without subtree delivery (Section 9.3.3).

### 11.16. 507 Insufficient Storage

A Node could not perform a call or other action, since no storage space.

### 11.17. 512 Bad Argument

A call failed since the given argument types or values are not acceptable to the called procedure. In this case the Callee may throw this error. Alternatively a Router may throw this error if it performed _payload validation_ of a call, call result or publish, and the payload did not conform to the requirements.

### 11.18. 513 Session Closing

The Peer is closing its session, for example during host shutdown.

### 11.19. 514 Close Realm

The Realm is closing. A Peer may use this code to initiate DISCONNECT.

### 11.20. 202 Session Closure Acknowledged

A Peer uses this code in its DISCONNECT reply.

## 12. Examples

The peers in these exchanges accept both success reply forms defined in Section 6.2.1.

### 12.1  Simple example

The session is already open and the Client has subscribed to StateChanged.

| Client Send | Server send |
| --- | --- |
| `[DESCRIBE, 0, ""]` | ```[DESCRIPTION, 0, ["FireGuard`Fire Alarm and automatic Destiguishing board%1.0.10.435#231268834874553@NSC Communication Siberia`:Node,Fireguard","getState&","StateChanged!"] ]``` |
| `[DESCRIBE, 1, "getState"]` | ```[RESULT, 1, ["getState`Get Area State`&(s`Area name`)s`Area state`"] ]``` |
| `[DESCRIBE, 2, "StateChanged"]` | ```[DESCRIPTION, 2, ["StateChanged`Inform about new state of area`![s`Area name`,s`Area state`]"] ]``` |
| `[CALL, 3, "getState", ["Area1"] ]` | ```[RESULT, 3, ["Norm"]]``` |
| `-` | `[EVENT, 0, "StateChanged", ["Area1","Alarm"]]` |
| `-` | `[PUBLISH, 1, "StateChanged", ["Area1","Norm"]]` |
| `[PUBLISHED, 1, 901]` | `-` |

### 12.2  Temperature sensor example

| Sensor Send | Server send |
| --- | --- |
| ```[CONNECT, 0, "TemperatureSensor`Smart Termometer%1.0#A2DF31CD@NSC Communication Siberia`:Sensor"]``` | `[CONNECTED, 0, "server", {"roles":{"subscriber":{}}}]` |
| `-` | `[SUBSCRIBE, 0, "Temp"]` |
| `[SUBSCRIBED, 0, 0]` | `-` |
| `[EVENT, 0, "Temp", ["A2DF31CD",24]]` | `-` |
| `[PUBLISH, 1, "Temp", ["A2DF31CD",23]]` | `[RESULT, 1, 902]` |
| `-` | `[UNSUBSCRIBE, 2, 0]` |
| `[UNSUBSCRIBED, 2]` | `-` |

## 13. Ordering Guarantees

All ITMP implementations, in particular Routers MUST support the following ordering guarantees.
A ITMP Advanced Profile may provide applications options to relax ordering guarantees, in particular with distributed calls.

### 13.1. Publish & Subscribe Ordering

Regarding *Publish & Subscribe*, the ordering guarantees are as follows:
With immediate delivery, ordinary events delivered from one Publisher to one Subscriber preserve publication order, including across topics. With a positive `min_interval_ms`, ordinary deliveries preserve order within each subscription and concrete topic. Within a subtree subscription, updates to each path preserve order. Keys within one map are unordered. A delayed event can arrive after events on other topics or subscriptions.
The Broker MUST send the successful SUBSCRIBE reply (SUBSCRIBED or RESULT) before the first EVENT for that subscription. For a subtree subscription, the first EVENT is the complete snapshot on the root topic, followed by updates on that topic.
There is no guarantee regarding the order of return for multiple subsequent subscribe requests. A subscribe request might require the _Broker_ to do a time-consuming lookup in some database, whereas another subscribe request second might be permissible immediately.

### 13.2. Remote Procedure Call Ordering

Regarding *Remote Procedure Calls*, the ordering guarantees are as follows:
If _Callee A_ has registered endpoints for both *Procedure 1* and *Procedure 2*, and _Caller B_ first issues a *Call 1* to *Procedure 1* and then a *Call 2* to *Procedure 2*, and both calls are routed to _Callee A_, then _Callee A_ will first receive an invocation corresponding to *Call 1* and then *Call 2*. This also holds if *Procedure 1* and *Procedure 2* are identical.
In other words, ITMP guarantees ordering of invocations between any given _pair_ of Caller and Callee.
There are no guarantees on the order of call results and errors in relation to _different_ calls, since the execution of calls upon different invocations of endpoints in Callees are running independently. A first call might require an expensive, long-running computation, whereas a second, subsequent call might finish immediately.

## 14. Security Model

The following discusses the security model for the Basic Profile. Any changes or extensions to this for the Advanced Profile are discussed further on as part of the Advanced Profile definition.

### 14.1. Transport Encryption and Integrity

ITMP transports may provide (optional) transport-level encryption and integrity verification. If so, encryption and integrity is point-to- point: between a Client and the Router it is connected to.
Transport-level encryption and integrity is solely at the transport- level and transparent to ITMP. ITMP itself deliberately does not specify any kind of transport-level encryption.
Implementations that offer TCP based transport such as ITMP-over- WebSocket or ITMP-over-RawSocket SHOULD implement Transport Layer Security (TLS).
ITMP deployments are encouraged to stick to a TLS-only policy with the TLS code and setup being hardened.
Further, when a Client connects to a Router over a local-only transport such as Unix domain sockets, the integrity of the data transmitted is implicit (the OS kernel is trusted), and the privacy of the data transmitted can be assured using file system permissions (no one can tap a Unix domain socket without appropriate permissions or being root).

### 14.2. Router Authentication

To authenticate Routers to Clients, deployments MUST run TLS and Clients MUST verify the Router server certificate presented. ITMP itself does not provide mechanisms to authenticate a Router (only a Client).
The verification of the Router server certificate can happen

1. against a certificate trust database that comes with the Clients operating system
2. against an issuing certificate/key hard-wired into the Client
3. by using new mechanisms like DNS-based Authentication of Named Entities (DNSSEC)/TLSA

Further, when a Client connects to a Router over a local-only transport such as Unix domain sockets, the file system permissions can be used to create implicit trust. E.g. if only the OS user under which the Router runs has the permission to create a Unix domain socket under a specific path, Clients connecting to that path can trust in the router authenticity.

### 14.3. Client Authentication

Authentication of a Client to a Router at the ITMP level is not part of the basic profile.
When running over TLS, a Router MAY authenticate a Client at the transport level by doing a _client certificate-based authentication_.

#### 14.3.1. Routers are trusted

Routers are _trusted_ by Clients.
In particular, Routers can read (and modify) any application payload transmitted in events, calls, call results and call errors.
Hence, Routers do not provide confidentiality with respect to application payload, and also do not provide authenticity or integrity of application payloads that could be verified by a receiving Client.
Routers need to read the application payloads in cases of automatic conversion between different serialization formats.
Further, Routers are trusted to *actually perform* routing as specified. E.g. a Client that publishes an event has to trust a Router that the event is actually dispatched to all (eligible) Subscribers by the Router.
A rogue Router might deny normal routing operation without a Client taking notice.
