## RIZOS FIXES

TO RUN WE NEED TO HAVE 2 DIFFERENT NETWORK interfaces in the same nic. since we are using same host 
so we create 2 net inter
```
sudo ip link add macv-du link enp132s0 type macvlan mode bridge
sudo ip link add macv-ru link enp132s0 type macvlan mode bridge
sudo ip link set macv-du address 50:7c:6f:45:f3:06
sudo ip link set macv-ru address 50:7c:6f:45:f3:07
sudo ip link set macv-du up
sudo ip link set macv-ru up
sudo ip link set enp132s0 mtu 9000

or better

sudo ip link set enp132s0 mtu 9000
sudo ip link add veth-du type veth peer name veth-ru
sudo ip link set dev veth-du address 50:7c:6f:45:f3:06
sudo ip link set dev veth-ru address 50:7c:6f:45:f3:07
sudo ip link set dev veth-du mtu 9000
sudo ip link set dev veth-ru mtu 9000

Bring up
sudo ip link set veth-du up
sudo ip link set veth-ru up

try
sudo ip link set veth-ru promisc on
ip -d link show veth-du



```

and for ru  netwrok inter is macv-ru
and for du macv-du 

## Also commands to run
### FOR ru
cd /Desktop/ProtO-RU/build/apps/examples/ofh

sudo taskset -c 12-23 ./ru_emulator   -c /home/george-r/Desktop/ProtO-RU/proto-ru/conf-files/protoru-srsRAN-B210-FDD-n3-10MHz-1x1-15kHz.yml

### For du
cd /Desktop/srsRAN-50MHZ

sudo taskset -c 0-11 /home/george-r/Desktop/srsRAN-50MHZ/srsRAN_Project/build/apps/gnb/gnb   -c /home/george-r/Desktop/srsRAN-50MHZ/srsRAN_Project/configs/gnb-srsRAN-B210-FDD-n3-10MHz-1x1-15khz.yml

### For ue

sudo nice -20 srsRAN_4G/build/srsue/src/srsue Configs/ue_1_72.conf

## to check traffic
ip -s link show veth-du



## Notes
AS far as I can tell du and ru are communicating with each other via ethernet.
The mac adreses and veth use, are correct and running.
There is no need for ptp since its the same machine.

Bands-gains-ports and similar things have been tested and dont help on the error.

The problem (for me), rests at short/long preamle which short is what is supported in proto and long is the only thing supported in ue srsran

Trying to fix ue's side is way too complicated , while proto seems to be easier, and an attempt was made, but nothing really changed/got fixed.

For now the idea is to run ue from oai and connect this way, since oai ue supports short preamble.
