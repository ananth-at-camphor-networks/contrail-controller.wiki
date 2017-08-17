## Nikhil

o Complete ProcessMvpnItem() code and associated tests (using mock agent)

      o Set source as nexthop
      o Mark flags to ResolvePath

o Move "index" allocation from RoutingInstanceMgr into BgpIfmapInstanceConfig

      o Feasibility, design and implementation details
      o Add this index + bgp_identifier as additional import route target

o MVPN AFI exchange in BGP capability

o Unit tests for RouteReplicate() methods in MvpnTable

## Ananth
     
o Update design spec with all the changes discussed so far
     
    o [Design Spec](https://github.com/rombie/contrail-controller/blob/mvpn_spec/specs/bgp_mvpn.md)

o Make sure the code is compilable so that Nikhil can pull
     
o Discuss MVPN features and design in detail with Nikhil
     
o Submit at least the header file bgp_mvpn.h for code review to CI
     
o Add unit tests to all code in bgp_mvpn.cc 

## Unassigned

o Cleanup using Lifetime manager

o Configuration (MVPN enable/disable globally and/or per VN basis)

o Integration testing

o Interop testing

o Stress testing

o Introspect

o Debugs

o Traces

o Counters

etc. etc.