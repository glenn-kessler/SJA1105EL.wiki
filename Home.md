Welcome to the SJA1105EL wiki!

# SPI
# read
# write
## mandatory blocks to be loaded
* table|block|bits|entries
* ___4.|__06h|__64|___45 (requires at least one entry)
* ___5.|__07h|__64|_4096 (mandatory but Table 5. indicates, this can be left free)
* ___6.|__08h|__64|___45 (entries assumed to be the same count as table 4.)
* ___7.|__09h|__64|__224
* ___9.|__0Eh|__96|___54 (entries assumed to be the same count as table 4.)
* __11.|__11h|_320|__224
* __11.|__11h|__32|____1
