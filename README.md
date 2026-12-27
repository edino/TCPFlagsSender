# TCPFlagsSender

Sends TCP packets with the flags you choose, for testing firewalls and networks. `TCPFlagsSender.py` asks for:

1. source and destination IP address
2. source and destination port
3. the flags, by number and separated by commas: 1 URG, 2 ACK, 3 PSH, 4 RST, 5 SYN, 6 FIN
4. how many packets to send

Then it can run again with the same addresses and ports.

## Use

Needs Python 3, [Scapy](https://scapy.net), and administrator rights to send the packets.

```bash
sudo apt install python3-scapy
curl -sLo /tmp/TCPFlagsSender.py https://raw.githubusercontent.com/edino/TCPFlagsSender/main/TCPFlagsSender.py
sudo python3 /tmp/TCPFlagsSender.py
```

Use it only on systems you are allowed to test.

## License

GPL-3.0, see [LICENSE](LICENSE).
