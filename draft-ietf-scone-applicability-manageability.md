---
title: "Manageability and Operational Considerations for SCONE"
abbrev: "SCONE Manageability and Operations"
docname: draft-ietf-scone-applicability-manageability-latest
category: info
submissionType: IETF

ipr: trust200902
area: "Web and Internet Transport"
workgroup: "Standard Communication with Network Elements"
keyword: [SCONE, access networks, bitrate, throughput advice, manageability]

stand_alone: yes
smart_quotes: no
pi: [toc, sortrefs, symrefs]

author:
  -
    ins: S. Mishra
    name: Sanjay Mishra
    organization: Verizon
    email: sanjay.mishra@verizon.com
  -
    ins: Z. Sarker
    name: Zaheduzzaman Sarker
    organization: Nokia
    email: zaheduzzaman.sarker@nokia.com
  -
    ins: A. Tomar
    name: Anoop Tomar
    organization: Meta
    email: anooptomar@meta.com
  -
    ins: K. Abbas
    name: Khurram Abbas
    organization: Verizon
    email: khurram.abbas@verizonwireless.com

normative:
  SCONE: I-D.ietf-scone-protocol
  QUIC: RFC9000


informative:
  4G-Arch:
    target: https://portal.3gpp.org/desktopmodules/Specifications/SpecificationDetails.aspx?specificationId=24300
    title: System Architecture for the Evolved Packet Core (EPC)
    author:
      - name: 3GPP
    date: 2020-06-01
  5G-Arch:
    target: https://portal.3gpp.org/desktopmodules/Specifications/SpecificationDetails.aspx?specificationId=3144
    title: System Architecture for the 5G System (5GS)
    author:
      - name: 3GPP
    date: 2025-01-07
  RFC3168: RFC3168
  RFC9330: RFC9330


--- abstract
This document describes the manageability and operational considerations for network operators
for providing throughput advice to
application endpoints. This guidance is specifically addressed within the context of
communication networks utilizing the Standard Communication with Network Elements (SCONE) protocol {{SCONE}}.

--- middle

# Introduction

The SCONE protocol {{SCONE}} provides a signaling mechanism that enables on-path, SCONE-capable network elements to communicate "throughput advice", the advisory maximum sustainable throughput, to application endpoints via SCONE packets in the communication networks.

Network elements that are aware of a rate limit can send notifications of the advisory maximum sustainable throughput in each direction of the observed traffic. This allows applications, particularly those using Adaptive bitrate (ABR)
mechanisms, to proactively align their transmission rates with network policies. This document addresses the
manageability and operational considerations for deploying the SCONE protocol within communication networks.
The SCONE core protocol specification provides guidance for network deployment,
specifically details on how to apply throughput advice signals in the SCONE header,
on protocol requirements on flow monitoring and considerations for flows that exceed
throughput advice (see {{Section 7 of SCONE}}). This document complements this guidance
by discussing various deployment options and providing additional manageability and
operational considerations for network operators.

## SCONE Protocol Overview and Network Element Function {#scone-overview}

Deploying SCONE in a communication network involves the application
endpoints and any SCONE-capable network elements along the path of a
flow of QUIC {{QUIC}} UDP datagrams. SCONE is used on a QUIC flow only when its application endpoints
support it. SCONE packets are QUIC long header packets carrying a
SCONE-specific version number, coalesced into the same UDP datagram
as the QUIC packets they accompany.
This ensures that network elements that forward QUIC packets also forward
the SCONE packets.
Any network element can
implement the SCONE network element function that sets
the throughput advice.

To participate in SCONE, a network element is assumed to have the
functional capability to identify and track SCONE-capable QUIC
flows, recognize and process SCONE packets within those flows, and
map network policies into throughput advice to be inserted into the
SCONE packets (see also {{network-integration}}).

By providing a standardized mechanism, SCONE allows network operators to provide
throughput advice information to QUIC endpoints without custom APIs or per-network integrations. Applications can
self-adapt to the throughput advice rather than relying on network rate limiters such as policers
or shapers, and the network can update the throughput advice for an active flow, including to
support tiered subscriber data plans (see {{Section 3.2 of SCONE}}).

When on-path network elements are present between the server and the client
application end-points, their specific configuration and role will influence the advice they
generate. Different network architectures handle flow visibility and policy enforcement at
different points. In mobile networks, for example, the User Plane Function (UPF) in 5G {{5G-Arch}}
and the Packet Data Network Gateway (P-GW) in 4G network {{4G-Arch}} can generate throughput
advice to guide ABR applications on a per-flow basis. In contrast, other environments,
such as wireline broadband or Wi-Fi, may apply policies at centralized aggregation points
or gateways such as the Broadband Network Gateway serving multiple devices.


# Terms and Definitions

This document uses terms and definitions described in {{SCONE}}.

# Manageability and Operational Considerations

Encompassing deployment of network elements in a wide range of networks, this document
is limited to discussing the core manageability and operational considerations for
the SCONE protocol to support its effective use across these varied network types.


## Flow Awareness and Per-Flow Signaling
As defined in the core SCONE protocol specification {{SCONE}},
throughput advice is associated with the flow of QUIC UDP datagrams sharing the
same address tuple (IP version, source and destination IP addresses, and UDP ports).

Because throughput advice applies strictly to this specific flow, SCONE network elements
need to unambiguously associate their policy limits with the correct QUIC flows. However,
the act of applying SCONE throughput advice is inherently stateless. To provide advice, a
network element simply identifies a traversing SCONE packet and updates its value based on
the configured policy for that flow or network scope, without needing to maintain active
per-flow state.

While the signaling itself is stateless, some functions for managing the operational lifecycle of a SCONE
deployment require establishing and maintaining per-flow context. Specifically, to execute
the monitoring, logging, and flow measurement functions detailed later in this document
(see {{monitoring-flows}}),
the network element has to track the flow's throughput over multiple monitoring periods. This
per-flow context serves as the operational foundation for validating whether an application is
adhering to the advised rate and for applying any potentially necessary policy enforcement.

## Deriving Throughput Advice

The specific algorithms used to calculate throughput advice are highly
dependent on a combination of network policies,
real-time conditions where applicable, and any other business logic
the operator applies. The inputs below are illustrative and will likely
vary by operator, and they are not exhaustive.

A SCONE-capable network
element may derive its throughput advice from one or more of the
following:

- Subscriber Policies and Data Plans: The throughput advice may be based
on the subscriber's data plan. However, that does not mean that the rate limit is
static but could be updated e.g. when a
subscriber reaches a data plan threshold or usage cap. Similarly different
limits may apply to different access technologies and a network or mobility
event that implies a change of access technology then leads to an updated
throughput advice signal.

- Capacity and Load Management: The throughput advice signal may be updated as network
conditions change, e.g. during periods of unusually high usage,
sustained overuse, or temporary equipment faults. In this case, the network element
may temporarily lower its throughput advice to manage shared capacity
and guide application usage. A mobility event that moves the flow to a
different cell with a different load profile, even without a change in
access technology, can similarly trigger an updated throughput advice
signal based on operator policy.

## Considerations of Processing Complexity {#processing-complexity}
As specified in {{Section 6.1 of SCONE}}, SCONE-aware endpoints add SCONE indication bytes
as the last two bytes of the payload of each UDP datagram that starts a new flow, to support the
identification of a SCONE-capable flow without any need for compute-intensive flow
classification. Additionally, SCONE-capable endpoints, through rate self-adaptation, remove
the need for complex rate-limiting functions in the network element. Support for SCONE
indication and rate self-adaptation reduces complexity and CPU processing load in the network
element. Similarly, as explained in {{Section 7.1 of SCONE}}, detection and modification of a
SCONE packet to update the rate signal field is also a lightweight operation for a network
element.

## Managing Processing Load

The act of updating a SCONE packet is inherently stateless, since a network
element simply modifies a traversing packet based on its current policy,
without needing to remember anything about the flow.
Only if the network element decides to update at a lower rate or only a
selected set of SCONE-enabled flows, it might need to hold a minimum amount
of per-flow state to ensure that each active flow
receives the rate signal at least once within a monitoring period.
Where a network element already maintains per-flow state for other functions,
such as rate limiting a selected set of flows, this additional state and processing effort is minimal.
Alternatively, network elements that do not already maintain per-flow state, can
manage load instead by simply limiting the overall SCONE update rate,
as SCONE is designed such that not every datagram that carries a SCONE packet
needs to be updated.
Only if no rate signal is received within a monitoring period,
the rate signal is considered expired (at least for the next monitoring period)
({{Section 5.4 of SCONE}}).

If a network element maintains throughput advice for only a selected set of flows,
at least every flow in that set receives updates persistently within each monitoring period.
Updating all flows at partial intervals instead can cause endpoints to alternate
between operating with SCONE throughput
advice and operating without it. Which flows continue to receive
updates and how that selection changes over time are operator
policy decisions. Network element implementations can provide the
configuration options through which operators define and adjust
that policy.

## Reliability of Throughput Advice Delivery
The frequency at which SCONE packets arrive at a network element is set by the
application endpoint, not the network, and varies by application type and
traffic pattern ({{Section 8.1 of SCONE}}). A network element cannot expect a predictable or
uniform signaling cadence from the traffic itself, and instead decides its own
update interval within that flexibility.

Applications are incentivized to keep the sending frequency low to
avoid high overhead, but still need to manage a sending rate that
enables adaptation to throughput advice changes in a reasonable time.
Even a high frequency is expected to be on the order of multiple
seconds, since most applications can only apply a change at discrete
intervals, such as an ABR application's next video segment. Sending at
a much higher frequency than that would only waste resources for both
the network and the endpoints without additional benefit.

A SCONE-enabled network element updates advice in SCONE packets at least twice
per the 67-second monitoring period ({{Section 7.1.2 of SCONE}},
approximately every 20 to 30 seconds). This baseline ensures advice reliably
reaches the endpoint and does not expire across the monitoring period, since
SCONE packets are not delivered reliably for a variety of reasons. Operators
may choose to update more frequently than this baseline, at the cost of
additional network element CPU load, in exchange for a lower chance that
advice goes unheard during any single window. A network enforcing fixed,
subscription-based policies can typically rely on this baseline, since the
applicable policy for a flow does not usually change once established. In
practice, the network element can only update advice when a SCONE packet
is available to modify. When the interval has
elapsed, the network element waits for the next SCONE packet, and that arrival is
what sets the real interval between updates.

## Sending Updates for Dynamic Target Throughput Changes
Target throughput advice can change while a flow is active, for example when a
subscriber reaches a data threshold or when the radio access technology changes
or when the bandwidth allocated to the subscriber or the bearer changes
while the flow is already established. When this happens,
the network element updates the next SCONE packet it observes,
rather than waiting for its update interval to elapse, to minimize the
application's reaction time to the new limit (see {{Section 7.1.1 of SCONE}}).
How soon the application sees the change depends on when the endpoint next sends a SCONE packet,
since the network element cannot originate one.
Updating early mainly helps when throughput advice decreases. The advice in effect is the lowest
throughput advice received during the previous monitoring period ({{Section 5.4 of SCONE}}).
An increase in throughput advice therefore does not take effect until no lower advice has been
received for a full monitoring period.

## Presence of Multiple SCONE Network Elements On the Data Path

When multiple SCONE-capable network elements are present on the same data path, they operate
independently, with no synchronization or control-plane coordination required between them.
A network element might receive a packet that already includes a rate signal
set to a valid value (not unknown). The network element replaces the rate signal
if it wishes to signal a lower value for throughput advice; otherwise,
the original values are retained, preserving any lower advice already set by
another element on the path. This way the endpoint applies the most restrictive advice along the
path (see {{Section 7.1 of SCONE}}). This lets operators deploy and manage
SCONE network elements independently, without building integration between them.


## Change of Network Element

If the network path changes, for example during QUIC connection migration, the flow
can be routed through a different SCONE network element. Because SCONE signaling is
stateless, this transition requires no explicit teardown or state transfer between
the old and new network elements.

As defined in {{Section 6.3 of SCONE}}, the endpoint sends
SCONE packets early on the new path, so the new network element can detect the flow and provide
its own advice. Because this is not a new flow, the new network element does not observe the
flow-start indication described in {{Section 6.1 of SCONE}}. It detects the flow directly from
the SCONE packet itself.

If no SCONE-capable element is present on the new path, the previous advice
expires after a monitoring period ({{Section 5.4 of SCONE}}) and the
application operates without SCONE-advised limits. The same applies on any path when no updated advice is
received for a monitoring period, for example because a SCONE-capable network element no longer
has the policy information for the flow, or because the SCONE packets carrying advice were lost.

## Monitoring and Logging {#monitoring-and-logging}

SCONE signaling can be integrated into existing operational and
management frameworks to enable monitoring, troubleshooting, and fault
isolation. Operators benefit from collecting and logging the following
flow-level information:

- Signaling Events: the timestamps of SCONE packet updates on a given
flow (same UDP address tuple), along with the throughput advice values
communicated.
- Per-Flow Throughput: the observed throughput of SCONE-enabled flows
over time, such as across successive monitoring periods.

A network element cannot directly detect whether a SCONE packet was
successfully delivered to or acted on by the endpoint, since SCONE
provides no feedback channel from the endpoint (see {{Section 8.2 of
SCONE}}). This distinction does not change how a network element's
own flow monitoring function responds
({{monitoring-flows}}), which applies uniformly regardless
of cause or location.

When a flow's observed throughput does not appear to reflect the
throughput advice provided, comparing the timestamps of issued updates
against the flow's subsequent throughput can help narrow this down,
consistent with the monitoring guidance in {{Section 7.2 of SCONE}}. If
updates continued but throughput did not change accordingly, the issue
lies after the network element, indicating either that the updated
packets were dropped before reaching the endpoint, or that the endpoint
received them but did not act on the advice. If a flow that is still
generating throughput stops producing new SCONE update timestamps, the
issue lies before the network element, suggesting either a delivery
failure on the path to it, or that the sender is no longer sending
SCONE packets on that flow.

## Monitoring Flows Against Throughput Advice {#monitoring-flows}

Networks that choose to provide SCONE throughput advice can implement mechanisms to
monitor QUIC flows and measure flows against the throughput advice, either per flow of
packets on the same UDP address tuple, or in aggregate across multiple QUIC flows if they
contribute to a shared policy limit (such as a device or network subscription level). This
will allow operators to validate whether applications are following the throughput advice.

While it is expected that operators will implement monitoring at the SCONE Network Element
providing the advice, it could also be performed elsewhere in the network. However, network
elements lack the capability to validate the legitimacy of SCONE packets coalesced with other
QUIC packets. Therefore, operators need to ensure a network element monitors flows only
against the throughput advice that it set itself, rather than enforcing limits based on advice
set by other downstream network elements.

When monitoring flows, network operators will need to account for the time required for
SCONE packets to be updated, received by endpoints, and acted upon by the application.
Operators can accommodate this by utilizing a sliding window approach. Operators should
evaluate QUIC flows against the highest throughput limit advised over the preceding two
monitoring periods (a span of 134 seconds). If a network element cannot update the
throughput advice in every traversing SCONE packet, operators might configure an even
longer sliding window ({{Section 5.2 of SCONE}}) to account for the possibility of packet loss.

{{Section 7.2 of SCONE}} explains that the second monitoring period in this
window compensates for SCONE packets not being delivered reliably.
{{Section 7.2 of SCONE}} presents the two-period baseline as illustrative, not mandatory, but cautions
that monitoring more strictly than that baseline risks incorrectly classifying an
application as not following advice, while a longer window carries
no such risk. Waiting the full two periods is therefore the safe and simpler choice
after a signaling update. A network element that can actively restart the monitoring
window and track closely how many SCONE packets it has updated since a change in advice may be able
to shorten this window. If it has updated at least two SCONE packets with the new advice for reliability,
it can restart the monitoring period for one more 67-second interval
and reach a decision after that period, rather than waiting a full two
periods from the original change.

Operators that do not track
updates this closely should simply
wait for the full two periods, which remains the safe and simpler choice.
Operators should only shorten the window when they can
track updates this reliably, weighing the added tracking
complexity and how a missed update is treated against the benefit of a
faster measurement cycle.

Because some applications will not support SCONE, and others either will not or cannot follow
the provided throughput advice, operators have flexibility in how they handle flows that exceed the limits that are set in their policies.
Before applying rate-limiting (throttling) mechanisms on SCONE-capable flows, operators can use flow monitoring and/or the diagnostic approach described in
{{monitoring-and-logging}} to check that the flow requires intervention
in order to maintain target rates per {{Section 7.2.2 of SCONE}}.
If flow monitoring detects that an application is not following the
signaled throughput advice, the network can employ traditional rate-limiting mechanisms, such as dropping or delaying packets, to ensure
the QUIC flow does not exceed the throughput limits set by network policy. Alternatively, operators
can deploy SCONE purely as an advisory signal without any rate-limiting mechanism fallback, prioritizing
cooperative application optimization over strict enforcement. These
deployment options are further explained in the next section.


## Deployment Options

SCONE provides explicit signaling of throughput advice. SCONE is an alternative to using in-network rate limiting for load management or enforcement of subscription policies, providing better quality of experience
for application users. Note that the use of SCONE throughput advice signaling can also
provide these benefits to networks that are not applying rate limiting. This leads to three
different deployment options for operators:

SCONE Signaling-only mode:
: Operators that do not enforce any rate limits might provide SCONE throughput advice to
  support the application with a choice of a stable rate below the capacity limit
  leading to a more smooth user experience. Operators can also use SCONE throughput advice to enforce different rates as per subscriber data plans. This operation mode does not require
  the deployment of rate limits or any flow monitoring.

Monitoring-based rate enforcement mode:
: Operators that use rate limits might disable rate enforcement for SCONE flows and only
  enable it dynamically if a SCONE flow is detected not to follow the throughput advice.
  This mode saves network processing and buffer resources for flows that follow the advice but requires
  flow monitoring as described in {{monitoring-flows}}.

Unconditional rate enforcement mode:
: While SCONE is designed independent of any enforcement mechanism and it is therefore possible to statically enforce rate limits
  even when SCONE is used, this deployment is not recommended as it can risk worse performance.
  Enforcing a static rate limit in addition to SCONE throughput advice reduces the benefits that SCONE provides,
  both for end-user QoE and for network simplification. This is because SCONE lets the application adapt its bitrate to the characteristics of its own traffic,
  whereas an in-network rate limiter enforces a limit on all traffic without regard to those characteristics.
  Therefore, if unconditional rate enforcement is used, the enforced rate needs to be set well above the throughput advice,
  so that applications that follow the advice are not penalized by short-term rate variations such as bursts.
  This mode does not require flow monitoring but may realize less network savings and may risk unwanted application impairments.


## Network Integration of SCONE In-Band Signaling {#network-integration}
Because SCONE packets are always coalesced with ordinary QUIC packets, SCONE signaling
operates entirely in-band. SCONE signaling
inherently traverses the already established network path, such as the existing
connection between a user device and a network gateway, associated with the QUIC flow
for which the network element intends to send throughput advice. As such,
SCONE seamlessly integrates into existing network architectures without requiring
new data paths, e.g. using tunnels, nor introducing any additional routing overhead.
Similarly, operators are not required to deploy any additional out-of-band signaling interfaces.


## Tunnels and Encapsulation

Tunnels and other encapsulation are common in networks, for example for VPNs or
traffic engineering. A SCONE-capable network element can only provide throughput
advice to a flow if it can identify that flow's SCONE packets.

If a tunnel encrypts the traffic it carries, network elements between the tunnel
endpoints cannot see the inner SCONE packets, and the inner flow receives no
throughput advice from them. A tunnel endpoint that implements the SCONE network
element function can still provide throughput advice to the inner flow. If the
encapsulation is not encrypted, only a network element configured to parse the
encapsulation headers can identify the inner SCONE packets. In either case,
receiving no throughput advice does not mean that no limits apply on the path
({{Section 5.4 of SCONE}}).

SCONE is negotiated by QUIC endpoints, so a tunnel can use SCONE only if the
tunnel is itself a QUIC connection, such as one using MASQUE
{{?I-D.schinazi-masque-proxy}}. QUIC flows that the tunnel carries can also use
SCONE. When such a tunnel carries one SCONE-capable flow, a SCONE-capable network
element on the path of the tunnel can provide throughput advice only to the
tunnel, which is the outermost flow ({{Section 3.3 of SCONE}}).
As for any tunnel, a tunnel endpoint can provide throughput advice to the inner
flows. This document does not specify how it takes the tunnel's throughput advice
into account.

When a tunnel carries multiple flows, throughput advice on the tunnel applies to
the tunnel as a whole. Throughput advice that a tunnel endpoint provides to an
inner flow applies to that flow only. Which inner flows receive throughput advice
is a matter of local policy at the tunnel endpoint. If a tunnel endpoint is also
the application endpoint, a QUIC flow tunneled in QUIC might therefore have
multiple, independent pieces of throughput advice.

If only some of the traffic in the tunnel follows throughput advice, for example
because the tunnel also carries traffic that does not use SCONE, the tunnel's
throughput can exceed the throughput advice provided for the tunnel
({{Section 3.5 of SCONE}}).

SCONE on a QUIC-based tunnel can also enable throughput advice for tunneled non-QUIC
traffic, but only if there is an interface or mechanism at the tunnel endpoint
that provides the throughput advice to the application.

## Interworking with Other Congestion Management Mechanisms

As stated in {{Section 3.1 of SCONE}},
SCONE throughput advice is not a substitute for congestion control
utilizing congestion signals such as packet loss based on transport acknowledgments, delay, or
Explicit Congestion Notification (ECN) {{RFC3168}} as also used by Low Latency, Low Loss, and Scalable
Throughput (L4S) {{RFC9330}}. Rather, they are complementary.

Congestion control applies a throughput limit different from the signaled throughput advice.
Congestion control manages the immediate dynamics of the bottleneck
link, while SCONE informs the application of the maximum rate allowed by network policy.
Congestion signals provide real-time
information on transient congestion for a network path, typically operating
on the time scale of a round-trip time (RTT), whereas  SCONE throughput advice operates
over a much longer period.

When the throughput advice is below the
congestion limit and the application adheres to it, congestion control remains
application-limited and does not act. However, in cases of high load, congestion control would
limit the throughput below the provided advice, as the throughput advice is only an upper limit. As such,
congestion control or a similar mechanism to react to congestion, such as a circuit breaker, is always
needed in addition to SCONE.

Operators can use SCONE to communicate static or dynamically adapted advice based on available
policy information, e.g. based on subscriber data, or load management policies.
Operators set this advice independent of
instantaneous link congestion and do not need to coordinate throughput advice policies with
congestion control. It is then up to the applications, such as ABR video
clients or bulk downloads, to utilize this advice according to their specific use cases.

Network operators can deploy SCONE alongside L4S or standard ECN as two
independent network functions.
Throughput advice is carried within the QUIC payload, which does not interact
with or modify ECN markings of the IP-layer ECN field.
Real-time congestion feedback mechanisms remain outside the SCONE domain.


# Security Considerations
This document does not add any additional security considerations. The core security and
privacy considerations for the SCONE protocol are comprehensively defined in
{{Sections 9 and 10 of SCONE}}.

# IANA Considerations
This document has no IANA actions.

--- back

# Acknowledgments
{:numbered="false"}

The authors thank Marcus Ihlar, Martin Thomson, Christian Huitema, Joe Clarke, Qin Wu,
Brian Trammell, and Gorry Fairhurst for their detailed reviews, and especially
Mirja Kühlewind for her reviews and extensive text contributions.

The authors also thank Lucas Pardue, Tina Tsou, Tianji Jiang, Kevin Smith, Thomas Fossati,
Lars Eggert, Magnus Westerlund, Wesley Eddy, and Renjie Tang for their helpful comments,
and the members of the SCONE Working Group for their support.
