###Capturing data in tshark without details

    tshark -i lowpan0 -f ip6

+ -i, indicates the target interface.
+ -f, indicates the filter. Here it says that it only showing IPv6 packet

###Capturing data in tshark, with output in .pcap

    tshark -i lowpan0 -f ip6 -w outlog.pcap

+ -w, indicates the output file name.
