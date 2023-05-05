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
## example of one minimal configuration
_each tag represents one dword (32 bits)_
* DEVICE_ID
* BLOCK_06 | BLOCK_LEN | BLOCK_CRC | DATA | DATA | DATA_CRC
* BLOCK_07 | BLOCK_LEN | BLOCK_CRC | DATA | DATA | DATA_CRC
* BLOCK_08 | BLOCK_LEN | BLOCK_CRC | DATA | DATA | DATA_CRC
* BLOCK_09 | BLOCK_LEN | BLOCK_CRC | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA_CRC
* BLOCK_0E | BLOCK_LEN | BLOCK_CRC | DATA | DATA | DATA | DATA_CRC
* BLOCK_11 | BLOCK_LEN | BLOCK_CRC | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA | DATA_CRC
* BLOCK_08 | BLOCK_LEN | BLOCK_CRC | DATA | DATA_CRC
* BLOCK_08 | BLOCK_LEN | TOTAL_CRC
# links
[vladimiroltean](https://github.com/vladimiroltean/sja1105-tool)
, [nxp-archive](https://github.com/nxp-archive/openil_sja1105-tool)
, [codeAurora repositories have migrated to GitHub](https://www.nxp.com/design/software/embedded-software/nxp-github:NXP-GITHUB)
, [kernel.org](https://www.kernel.org/doc/html/latest/networking/dsa/sja1105.html)
, [software package for evalboard SJA1105TJPABP (requires registration)](https://www.nxp.com/webapp/Download?colCode=SJA1105TJPABP&appType=license)
# experiences
I unsuccessfully tried to get sja1005-tool running on WSL. The package for SJA1105TJPABP contains scripts for configuration via SPI, which is probably what I'm looking for.