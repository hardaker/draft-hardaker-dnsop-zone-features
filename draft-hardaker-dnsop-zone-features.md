---
###
title: "Signaling of Required Zone Features"
abbrev: "Required Zone Features"
category: std
docname: draft-hardaker-dnsop-zone-features
submissiontype: IETF
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - DNS
 - DNSSEC
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "https://github.com/hardaker/draft-hardaker-dnsop-nothing-new"

author:
  -
    fullname: Wes Hardaker
    organization: Google, Inc.
    email: ietf@hardakers.net

normative:
  RFC1035:
  RFC6891: # EDNS0

informative:
  BCP237:  # DNSSEC
  RFC8767: # serve stale

--- abstract

DNS authoritative servers need to understand certain records within
the zone file they intend to use serve.  This includes both primary
servers and secondary servers and is independent of how they are
receiving and loading the zone data.  To ensure that an authoritative
server has the sufficient features implemented to serve the full
contents of the zone to be ingested, this document defines a new
RRTYPE containing key or key=value pairs indicating features within
the zone data that are required for an authoritative server to
support.  This specification serves as the mechanism for other
specifications to require that features be implemented and provides
guidance for what those specifications should state happens when a
feature implementation is not available.

--- middle

# Introduction

## Background

## Technique Overview

# Conventions and Definitions {#definitions}

{::boilerplate bcp14-tagged}

# The ZONEFEATURES RR Type

# Security Considerations {#security}

# IANA Considerations

TBD

--- back

# Acknowledgments
{:numbered="false"}

TBD
