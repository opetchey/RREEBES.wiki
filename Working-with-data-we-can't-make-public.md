While it isn't an aim of RREEBES to make datasets publicly available, this is a side effect of any datasets that are put on the repository as part of a reproduction. For data that is not already publicly available, we must therefore have explicit permission from the owner of the data, before putting the data on the repository (i.e., before making it publicly available).

Some authors do not give permission for us to make their data public. In this case, if we still want to make a reproduction, we should follow these rules:
- Owen will put the data on his group server, access to which is controlled by University of Zurich administrative systems (not by Owen directly).
- Do not make a copy of the data. Absolutely. Do. Not.
- From within R, read the data from the group server. This will require you to be connected to it. If you're off site, you will need to VPN in.
- Do not perform any save() or write() operations in R. (We may amend this if analyses are intensive and we need to save intermediate steps. However, these should be stored on the server, and not on local machines.)

These rules are designed to minimise the chance of us leaking the data.

This is obviously a bit of hassle compared to if we could make the data public, but we cannot, so must adhere to this practice.
