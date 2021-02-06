more info here:  https://github.com/freeserf/freeserf/issues/490

Some resources are directly routed to buildings that consume them (ex.  Lumberjack->Sawmill), some resources are used by Castle/Stock (weapons, tools, goldbars), but some resources just pile up in the Castle/Stocks for some future use.  

I made a change so that any resource that is destined to pile up in a stock (excluding things USED at the stock such as tools/weapons/goldbars) is de-prioritized as far as transporter serfs choosing what resource to pick up at a flag.

I didn't really test it extensively but it is stable and does get triggered regularly.  I don't know if it actually helps fix the overall issue with resource transporting or not, though.