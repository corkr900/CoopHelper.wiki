This is possible, but I have not taken the time to write this page yet since it's fairly complex and the need hasn't arisen.

If you want to do this, message me on Discord. Co-op Helper has a ModInterop API, but I haven't settled on a permanent design for it so message me before using it or it might break in the future.

Notably, all synced entity types must have a globally unique header value. If you are adding co-op capable entities, talk to me (corkr900) to get a header value range reserved.

# Reserved Entity Type Headers

```
Negative numbers and zero: DO NOT USE. These may be infrastructural status indicators.
    1 ~  9999 - Reserved for Co-op Helper
10000 ~ 10099 - Reserved for A Friendly Climb
10100 ~ inf   - Unreserved. DO NOT USE without first getting a reservation.
```