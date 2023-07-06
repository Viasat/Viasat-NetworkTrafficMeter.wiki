# Current Backend

The application's backend consists of a packet analyzer (also known as a _packet sniffer_) where the network traffic data is collected and an API responsible for collecting this data and providing it in a useful way to be displayed in the frontend. Currently, both the packet analyzer and the API are bundled together in a single Python script.

The packet analyzer tool used in the backend is [Scapy](https://scapy.net/), a powerful packet manipulation tool written in Python, which can be used as is (as a [REPL](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop)) or as a library. Notable features used in the backend are the Asynchronous Packet Sniffer with [BPF support](https://en.wikipedia.org/wiki/Berkeley_Packet_Filter), which runs on the main thread, and packet filtering by TCP/IP model layers using a dictionary-like structure.

Since Scapy is built for Python, working with packet analysis and processing is incredibly easy given Python's data structures. It can also process and expose the data in the same script, without having to communicate with another tool via HTTPS or socket communication.


# Problems with Scapy
The major drawback with Scapy is packet loss. The faster packets are being sent or received, the more likely it is for the sniffer to lose some of the packets. This is a [known limitation](https://github.com/secdev/scapy/issues/1789); to quote the first reply from this post:
> Scapy is not able to cope with a high volume of network traffic and, unfortunately, will never be.

Since this application relies on continuous network data processing, packet loss is preferably kept to a minimum, but unfortunately, too much information is lost when using Scapy. Below is a test result of downloading an .iso file for Ubuntu 22.04.2 Desktop LTS with a size of 4.6GB.

### Mid-way through (notice the speed difference):

![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/a409ac24-df53-4aa1-aba9-2b1beabd8480)

![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/5de24341-1e8a-4649-92a1-1e9e9f24fc41)

### After completing the download:

![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/f8dce80a-41bb-42a1-8d4c-8a0716244d28)

![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/79a5bf98-50e2-4d52-9351-679b4d2d8d1b)

Considering that the application should be reporting 4.6GB, the amount of packet lost for downloading this file at around 8.6MB/s was **90.22%**.

The same test was performed using Scapy's REPL, where for each new packet, the only action performed upon it would be to sum its size to a global variable (so barely any processing at all). The results were basically the same.

In conclusion, Scapy should be replaced for another packet sniffing tool, one that can communicate with the API, has minimal packet loss and have equal or better performance than Scapy.

# Possible alternatives for a packet sniffing tool
When researching the possible alternatives for replacing Scapy, a few tools were noticeable:


| Tool  | Description | Pros | Cons |
| ----- | ----------- | ---- | ---- |
| [PktMon](https://learn.microsoft.com/en-us/windows-server/networking/technologies/pktmon/pktmon)  | A Windows 10 packet analyzer that comes out of the box upon installing the OS. It's able to capture packets in a variety of different scenarios, as well as saving logs for further analysis. Its .etl log format can be converted to a .pcap file, which can be analysed in programs such as Wireshark. | Native solution for Windows 10; easy to use; plenty of configuration options. | Non-portable solution for other operational systems; always saves an .etl file even when `log-mode` is set to `real-time`, which shouldn't save any log files; information is a bit difficult to interpret, which is especially true when viewing a converted .pcap file in Wireshark (most packets only show information up to the Ethernet Frame, nothing else); does not expose an API for integration with Python. |
| [TCPDUMP](https://www.tcpdump.org/) | A powerful command-line packet analyzer for Linux, Mac OS, Windows and other platforms. It can capture network data from different interfaces, apply filters and save logs in .pcap format. Requires [libpcap](https://github.com/the-tcpdump-group/libpcap) to work | Open-source; portable for multiple operating systems; highly configurable; plenty of options for visualizing data | It's supposed to be compatible with the Windows platform [according to the README file](https://github.com/the-tcpdump-group/tcpdump/blob/master/README.md), but all mentions of TCPDUMP for Windows on the internet points to another program, [WinDump](https://www.winpcap.org/windump/).; for Windows, it requires [Npcap](https://npcap.com/), which requires licensing; does not expose an API for integration with Python, though there is a Python wrapper for it called [Network-Capture](https://github.com/agnosticdev/Network-Capture), which seems to be outdated. |
| [Tshark](https://www.wireshark.org/docs/man-pages/tshark.html) | Has all the functionality of [Wireshark](https://www.wireshark.org/) as a command-line application. | Capable of doing pretty everything that TCPDUMP does and more; compatible with multiple operational systems; has a Python wrapper called [PyShark](https://github.com/KimiNewt/pyshark/).| TShark is not available as a stand alone application, it has to be installed with Wireshark. |

Taking into consideration the complexity of using each tool with the intent of capturing packets and sending them to the API, as well as the addition of dependencies into the application, so far, **TCPDUMP** seems to be the best replacement, although more tests are necessary to determine if it can run on Windows.

# Implementation with Go
As per suggested in the meetings, the packet sniffing solution and API are being refactored in Go. Initially, for the packet sniffer, a Go wrapper would have to be created for [libpcap](https://github.com/the-tcpdump-group/libpcap), where the bulk of the work would be handled by the C code.

Before doing so, an already existing solution in Go called [GoPacket](https://github.com/google/gopacket) was initially used. Performing the same test as performed in Python results in roughly the same packet loss, which indicates that either the underlying code (libpcap) has a problem with capturing high volumes of network traffic or the current Go code has inefficiencies (such as constant use of `stdout` for testing purposes) that bottlenecks the performance, which is more likely.

[This thread](https://groups.google.com/g/golang-nuts/c/MOUEqi-b1S0?pli=1) suggests a couple of changes to improve performance, as well as comparing the performance using only the C code in order to verify if the problem is not in the machine running the code.



