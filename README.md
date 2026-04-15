# Static Routing using SDN Controller

## Objective

The objective of this project is to implement static routing using an SDN controller in Mininet. The controller installs flow rules in switches to define routing paths and manage packet forwarding.

## Topology

h1 ---- s1 ---- s2 ---- h2

Packets travel from h1 to h2 through switches s1 and s2.

## Tools Used

- Mininet
- POX Controller
- OpenFlow
- iperf

## Steps to Run

1. Start controller

python3 pox.py controller

2. Start Mininet

sudo mn --custom topology.py --topo staticrouting --controller remote

3. Test connectivity

pingall

4. Check flow rules

sudo ovs-ofctl dump-flows s1

5. Performance test

h2 iperf -s &
h1 iperf -c 10.0.0.2

## Test Scenarios

Normal routing:

pingall  
Result: 0% dropped

Failure scenario:

Flow rule blocking traffic  
Result: 100% dropped

Regression test:

After deleting flows  
Result: Routing restored

## Expected Output

- Flow rules installed in switches
- Successful packet delivery
- Network performance measurement
- Recovery after rule deletion
