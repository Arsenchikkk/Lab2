# Lab 2 — Logical Clocks and Replication Consistency (3 Nodes)

This project implements a **3-node distributed key-value store** with **Lamport logical clocks** and **Last-Writer-Wins (LWW)** conflict resolution. It demonstrates causal ordering, eventual consistency, and replication behavior in a simple distributed system.

## Nodes

- **Node A** — client node (port 8000)
- **Node B** — server node (port 8001)
- **Node C** — server node (port 8002)

Each node maintains its own Lamport clock and replicates updates to peers over HTTP.

## Features

- Lamport logical clocks to track causal ordering.
- Replication between nodes via HTTP message passing.
- Last-Writer-Wins (LWW) conflict resolution based on Lamport timestamps.
- Support for PUT, GET, and STATUS operations.
- Simulation scenarios:
  - Artificial delay / message reordering
  - Concurrent writes to the same key
  - Temporary node outages and recovery

## Setup & Run

### 1. Upload code to each EC2 instance

```bash
scp node.py client.py ubuntu@<NODE-IP>:~/
2. Install Python 3
bash
Copy code
sudo apt update && sudo apt install -y python3
3. Run each node
bash
Copy code
# Node A
python3 node.py --id A --port 8000 --peers http://<PRIVATE-IP-B>:8001,http://<PRIVATE-IP-C>:8002

# Node B
python3 node.py --id B --port 8001 --peers http://<PRIVATE-IP-A>:8000,http://<PRIVATE-IP-C>:8002

# Node C
python3 node.py --id C --port 8002 --peers http://<PRIVATE-IP-A>:8000,http://<PRIVATE-IP-B>:8001
Use private IPs to ensure connectivity inside the VPC.

4. Test connectivity
bash
Copy code
nc -vz <PRIVATE-IP-B> 8001
nc -vz <PRIVATE-IP-C> 8002
5. Use the client
bash
Copy code
# PUT key-value
python3 client.py --node http://<NODE-A-IP>:8000 put x 1

# GET value
python3 client.py --node http://<NODE-B-IP>:8001 get x

# Check node status
python3 client.py --node http://<NODE-C-IP>:8002 status
Experiment Scenarios
Delay / Reorder — Node A delays replication to Node C by 2 seconds.

Concurrent Writes — Simultaneous PUT to Node A and Node B for the same key; observe LWW convergence.

Temporary Outage — Stop a node, update others, restart node, and observe eventual convergence.

Deliverables
Demo / report showing 3 nodes running, PUT/GET operations, timestamps, and results of the three causality scenarios.

Code repository including node.py, client.py, and this README.

Conclusion
Lamport clocks maintain causal ordering of events. Replication ensures eventual consistency using Last-Writer-Wins. Artificial delays demonstrate reordering, concurrent writes converge deterministically, and temporary node outages recover correctly.