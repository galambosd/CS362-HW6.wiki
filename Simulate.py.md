Our simulator now pretty much works. It takes in a FASTA file, a coverage variable, a read length and an error rate. It outputs a bunch of simulated reads into a file reads.txt.

A standard biological example might have a coverage in the hundreds, a read length of several thousand, and an error rate of 3-15%. We're usually using sub-1000 values, especially for error rate.