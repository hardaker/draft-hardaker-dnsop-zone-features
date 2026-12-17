---
###
title: "Signaling of Required Zone Features"
abbrev: "Required Zone Features"
category: std
docname: draft-hardaker-dnsop-zone-features-latest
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
  draft-ietf-deleg:
    title: Extensible Delegation for DNS
    target: https://datatracker.ietf.org/doc/draft-ietf-deleg/

--- abstract

DNS authoritative servers need to understand certain records within
the zone file they intend to use serve.  This includes both primary
servers and secondary servers and is independent of how they are
receiving and loading the zone data.  To ensure that an authoritative
server has the sufficient features implemented to serve the full
contents of the zone before serving its contents, this document
defines a new RRTYPE containing key or key=value pairs indicating
features within the zone data that are required for an authoritative
server to support.  This specification serves as a mechanism for
future specifications to require that certain features must be
implemented before a zone can be safely served. It also provides
guidance for what those specifications should state happens when a
feature implementation is not available.

--- middle

# Introduction

(FYI, at the moment this is a copy of the abstract)

DNS authoritative servers need to understand certain records within
the zone file they intend to use serve.  This includes both primary
servers and secondary servers and is independent of how they are
receiving and loading the zone data.  To ensure that an authoritative
server has the sufficient features implemented to serve the full
contents of the zone before serving its contents, this document
defines a new RRTYPE containing key or key=value pairs indicating
features within the zone data that are required for an authoritative
server to support.  This specification serves as a mechanism for
future specifications to require that certain features must be
implemented before a zone can be safely served. It also provides
guidance for what those specifications should state happens when a
feature implementation is not available.

## Background

DNS camel implementations come in many states of dress.  Some are very
hairy.  Some less so.  Operators need to ensure that a particular
flavor of camel supports the right amount of hair before it can be
safely ridden.

Occasionally, changes to the DNS affect authoritative servers in ways
that require software updates before they can be safely served.
Sometimes operators are aware of the software versions that have been
deployed, but in other instances they may not be -- in particular when
outsourcing zone service to a secondary service that does not
advertise its capabilities.

This document defines a ZONEFEATURES resource record that contains
what information within a zone must be implemented before it can be
safely served or used by software.  Examples of this include DNSSEC
{{BCP237}} and DELEG {{draft-ietf-deleg}}.

## Requirements imposed by this document

Authoritative DNS server implementations supporting the ZONEFEATURES
RRTYPE MUST NOT serve a zone that contains any feature descriptions or
feature version numbers it does not understand or support.  For
ZONEFEATURES types that additionally specify a version number, if an
authoritative server does understand the feature but where the version
number is numerically greater than the version it understands, the
authoritative server MUST NOT serve the zone.

For servers that cannot serve a zone because of these requirements,
they SHOULD return SERVFAIL with an Extended DNS Error (EDE) code of
Invalid Data (24).  \[TBD: we should probably define a new EDE code.\]

Recursive resolvers servers that may be mirroring authoritative data
containing a ZONEFEATURES RRTYPE it does not fully understand, it
SHOULD fall back to using regular DNS queries to the authoritative
servers instead but MAY also return a SERVFAIL if unable to do so.

## Use by other specifications

When other specifications need to ensure an authoritative server
implementation properly supports a feature within a zone file which
modifies the expected behavior by the authoritative server, it SHOULD
list include this sentence:

   Implementation of this specification MUST support the ZONEFEATURES
   RRTYPE. Additionally, this document defines a new NEW_FEATURE_NAME
   type that can be listed in the ZONEFEATURES RRSET.

      or
   
   Implementation of this specification MUST support the ZONEFEATURES
   RRTYPE along with a NEW_FEATURE_NAME version equal to or greater
   than N. Additionally, this document defines a new NEW_FEATURE_NAME
   type and initial value of N that can be listed in the ZONEFEATURES
   RRSET.

New specifications making use of the ZONEFEATURES RRTYPE needs to
additionally define the NEW_FEATURE_NAME flag and optionally its
initial value.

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
