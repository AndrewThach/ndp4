Phase 4 Go-Back-N Python Code
==============================

Files
-----
- client_gbn_phase4.py
- server_gbn_phase4.py
- rdt_utils_phase4.py

What this code supports
-----------------------
This matches the Phase 4 requirement to implement Go-Back-N with:
- pipelined sending
- fixed sender window size N
- cumulative ACKs
- single timer for the oldest unacknowledged packet
- timeout-based Go-Back-N retransmission
- checksum-based corruption detection
- all 5 required options

Options
-------
1. No loss / no bit errors
2. ACK packet bit-error at the sender
3. DATA packet bit-error at the receiver
4. ACK packet loss at the sender
5. DATA packet loss at the receiver

Packet format
-------------
Header = 10 bytes
- type: 1 byte
- seq_num: 4 bytes
- payload_len: 2 bytes
- checksum: 2 bytes
- flags: 1 byte

Max packet size = 1024 bytes
Max payload size = 1014 bytes

How to run
----------
Open two terminals.

Terminal 1:
python server_gbn_phase4.py <port> <option> <probability> <output_file>

Terminal 2:
python client_gbn_phase4.py <server_ip> <port> <option> <probability> <window_size> <timeout_sec> <input_file>

Examples
--------
Option 1:
python server_gbn_phase4.py 12000 1 0.0 received.bin
python client_gbn_phase4.py 127.0.0.1 12000 1 0.0 5 0.25 send.bin

Option 2:
python server_gbn_phase4.py 12000 2 0.2 received.bin
python client_gbn_phase4.py 127.0.0.1 12000 2 0.2 5 0.25 send.bin

Option 3:
python server_gbn_phase4.py 12000 3 0.2 received.bin
python client_gbn_phase4.py 127.0.0.1 12000 3 0.2 5 0.25 send.bin

Option 4:
python server_gbn_phase4.py 12000 4 0.2 received.bin
python client_gbn_phase4.py 127.0.0.1 12000 4 0.2 5 0.25 send.bin

Option 5:
python server_gbn_phase4.py 12000 5 0.2 received.bin
python client_gbn_phase4.py 127.0.0.1 12000 5 0.2 5 0.25 send.bin

Notes
-----
- Option 2 and Option 4 are injected on the sender/client side because the assignment says the ACK is changed or dropped at the sender.
- Option 3 and Option 5 are injected on the receiver/server side because the assignment says the DATA is changed or dropped at the receiver.
- A timeout causes retransmission of every packet currently outstanding from base through next_seq_num - 1, which is standard Go-Back-N.
- The last DATA packet sets EOF in the flags field.
