# Where to store the UMI:
UMI-Reducer’s ability to process reads depends on how the UMI is stored because it needs to be stored in a readable format. Here are two formats that are used by UMI-Reducer and UMI-tools respectively.

## UMI-Reducer:
UMI-Reducer understands a format in which the UMI is stored together with the read name. Within the read name, the 7-character UMI is stored following the third “_” symbol. If the UMI is understood to be the characters between the third and fourth “_” symbol, then specific UMI length is not a constraint on UMI-Reducers ability to process reads.

Here is an example of a read that can be processed by UMI-Reducer:
6027776_h_0_ACCGCTG_GATC
In this example the read name is broken up by “_” symbols. This is how UMI-Reducer understands the location of the UMI.

## UMI-tools:
UMI-tools is designed to access UMIs in a different format than UMI-Reducer. This tool expects the UMI to be located after the first “_” symbol in the read name.

For example, here is the name of a read from a BAM file that can be processed by UMI-tools:
SRR2057595.941596_ACCGGTTTA
In this example the 9-character UMI is stored at the end of the read name following the first “_” symbol.
