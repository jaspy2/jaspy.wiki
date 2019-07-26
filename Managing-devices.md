### Automatic discovery via LLDP and CDP

Jaspy supports automatic discovery via LLDP & CDP. All you need to do is to run the discovery python script. The example execution is performed using `yourCommunity` community, `event.fi` search domain and starts at `event-gw1.event.fi`. Execute `jaspy-discover -h` for help. 

```
~# jaspy-discover -c yourCommunity -r event-gw1.event.fi -d event.fi
2019-07-26 19:43:57,274 INFO     discover     discovery in progress for: ['event-gw1.event.fi']
2019-07-26 19:43:58,275 INFO     discover     discovery in progress for: ['event-gw1.event.fi']
2019-07-26 19:43:58,481 INFO     [event-gw1.event.fi] empty result for LLDP-MIB::lldpRemTable
2019-07-26 19:43:58,540 INFO     discover     failed to resolve fqdn tunkki-gw.event.fi
2019-07-26 19:43:58,712 INFO     [event-wlc.event.fi] empty result for LLDP-MIB::lldpLocPortTable
2019-07-26 19:43:58,729 INFO     [event-wlc.event.fi] empty result for LLDP-MIB::lldpRemTable
2019-07-26 19:43:59,277 INFO     discover     discovery in progress for: ['rkh51-sw1.event.fi', 'event-gw2.event.fi']
2019-07-26 19:43:59,592 INFO     [event-gw2.event.fi] empty result for LLDP-MIB::lldpRemTable
2019-07-26 19:43:59,636 INFO     discover     failed to resolve event-wlc-Standby using any search domain
2019-07-26 19:43:59,636 INFO     discover     failed to resolve event-wlc-Standby using any search domain
2019-07-26 19:44:00,278 INFO     discover     discovery in progress for: ['rkh51-sw1.event.fi']
2019-07-26 19:44:01,279 INFO     discover     discovery in progress for: ['rkh51-sw1.event.fi']
2019-07-26 19:44:02,281 INFO     discover     discovery in progress for: ['rkh51-sw1.event.fi']
2019-07-26 19:44:03,282 INFO     discover     discovery in progress for: ['rkh51-sw1.event.fi']
2019-07-26 19:44:04,283 INFO     discover     discovery in progress for: ['rkh51-sw1.event.fi']
2019-07-26 19:44:04,348 INFO     [rkh51-sw1.event.fi] empty result for LLDP-MIB::lldpRemTable
2019-07-26 19:44:05,285 INFO     discover     discovery in progress for: []
2019-07-26 19:44:06,286 INFO     discover     LINK event-gw1.event.fi:Te1/5 -> rkh51-sw1.event.fi:Te1/4
2019-07-26 19:44:06,286 INFO     discover     LINK event-gw1.event.fi:Te3/1 -> event-gw2.event.fi:Te3/1
2019-07-26 19:44:06,286 INFO     discover     LINK event-gw1.event.fi:Te3/7 -> event-wlc.event.fi:GigabitEthernet0/0/1
2019-07-26 19:44:06,287 INFO     discover     LINK event-gw1.event.fi:Te5/1 -> event-gw2.event.fi:Te5/1
2019-07-26 19:44:06,287 INFO     discover     LINK event-gw1.event.fi:Te5/7 -> event-wlc.event.fi:GigabitEthernet0/0/2
2019-07-26 19:44:06,287 INFO     discover     failed to resolve fqdn tunkki-gw.event.fi
2019-07-26 19:44:06,287 INFO     discover     LINK event-wlc.event.fi:GigabitEthernet0/0/1 -> event-gw1.event.fi:Te3/7
2019-07-26 19:44:06,287 INFO     discover     LINK event-wlc.event.fi:GigabitEthernet0/0/2 -> event-gw1.event.fi:Te5/7
2019-07-26 19:44:06,288 INFO     discover     LINK event-gw2.event.fi:Te3/1 -> event-gw1.event.fi:Te3/1
2019-07-26 19:44:06,288 INFO     discover     failed to resolve event-wlc-Standby using any search domain
2019-07-26 19:44:06,288 INFO     discover     LINK event-gw2.event.fi:Te5/1 -> event-gw1.event.fi:Te5/1
2019-07-26 19:44:06,288 INFO     discover     failed to resolve event-wlc-Standby using any search domain
2019-07-26 19:44:06,288 INFO     discover     LINK rkh51-sw1.event.fi:Te1/4 -> event-gw1.event.fi:Te1/5
```

The automatic discovery finds devices `event-gw1`, `event-gw2`, `rkh51-sw1`, `event-wlc` successfully. Some devices do not have LLDP-MIB tables or CDP-MIB tables and those errors are usually safe to ignore.

It is recommended to run `jaspy-discover` with `-S` parameter after the network is in a "stable" state and no alterations are supposed to happen. **Without the `-S` parameter the discovery process will clear ANY previously discovered links it does not discover during the run!**

You can run `jaspy-discover` continously or at intervals, whichever suits you best.

### Manually listing/adding/removing devices

See `jaspy-devices` command