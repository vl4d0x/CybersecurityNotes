We are going straight to the point.

### Get difference from CIDR
Basically: 32 - CIDR
We'll call this: *group size*.

For now, do not do this
Then, we subtract: 256 - 2^groupsize
We'll call this: _Last decimal mask_

we have to create a row in our head:
Adding the _group size_

Example with groupsize=32
```
.0
.32
.64
.96
.128
.160
```
And find out, between which of this numbers is the _last octet_.

We locate two things here:
*Network ID ->*  Inferior limit
*Next Subnet ->* Top limit
