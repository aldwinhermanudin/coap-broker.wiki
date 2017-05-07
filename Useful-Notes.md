### Capturing data in tshark without details

    tshark -i lowpan0 -f ip6

+ -i, indicates the target interface.
+ -f, indicates the filter. Here it says that it only showing IPv6 packet

### Capturing data in tshark, with output in .pcap

    tshark -i lowpan0 -f ip6 -w outlog.pcap

+ -w, indicates the output file name.

### Capturing data in tshark, with output in .pcap and print to screen

    tshark -P -i lowpan0 -f ip6 -w outlog.pcap

+ -w, indicates the output file name

### Executing command with interval
    
    watch -n1 mosquitto_pub -h fe80::1:2%lowpan0 -t test/test2 -m "lalali"

will execute mosquitto_pub with it's parameter every one second

### Notes on installing libcoap
    
after installing libcoap. When trying to execute example binary, there is a possibility you will occur error at loading shared libraries,
    
    coap-client: error while loading shared libraries: libcoap-1.so.0: cannot open shared object file: No such file or directory

fix this by adding library path to the linux environment by executing

    export LD_LIBRARY_PATH=/usr/local/lib

To make it permanent, you can edit the ldconfig files. First, create a new file such as:

    sudo vi /etc/ld.so.conf.d/libcoap.conf

Second, add the path in the created file

    /usr/local/lib

Finally, run ldconfig to update the cache.

    sudo ldconfig