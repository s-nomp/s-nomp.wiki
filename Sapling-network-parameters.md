The following shows the relationship between network parameters and the node code.

https://github.com/s-nomp/s-nomp/pull/98/files#diff-fcc879b938b1d1bae3c83929321d6dfdR40 converts to hex and compares to https://github.com/zerocurrencycoin/Zero/blob/master/src/chainparams.cpp#L280

i.e. 70617039 -> 43587CF -> {0x04,0x35,0x87,0xCF}

https://github.com/s-nomp/s-nomp/pull/98/files#diff-fcc879b938b1d1bae3c83929321d6dfdR46 can be found in https://github.com/zerocurrencycoin/Zero/blob/master/src/consensus/upgrades.cpp#L23

You can use a site such as https://www.binaryhexconverter.com/hex-to-decimal-converter to convert hex <-> dec.