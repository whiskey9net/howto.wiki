#### iperf
```
apt-get install iperf

iperf -s                         # on server
iperf -c 10.100.0.4 -i1 -t 10    # on client
```