# Context
As suggested in the meeting, we have conducted some sanity tests to check if our Go backend was dropping packets, and if not, where could we observe the bytes that were being exchanged. The tests we have conducted consisted of exchanging compressed (.zip) files between an FTP server and a client.  
For this test, it was suggested to compare the results of the Go backend against Wireshark and the OpenNetMeter. However, it was discovered during testing that (at least for the specific setup used) OpenNetMeter couldn't capture FTP traffic in the loopback traffic capture interface. Therefore, only Wireshark was used.

# Setup
## FTP Server and Client
* The server we used was the [Filezilla Server for Windows](https://filezilla-project.org/download.php?platform=win64&type=server).
* The client we used was the [Filezilla Client for Windows](https://filezilla-project.org/download.php?platform=win64&type=client).
* They were both connected in the same local network, in the same machine. 
* The server used no encryption, only plain FTP.
* Only one user was allowed access to the test files folder, with authentication via password disabled.

## Test files
* All files were located in the same folder, shared by the FTP Server
* They were created using [fsutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil). Among its many functions, fsutil can create files of a given size in bytes.
* There were created 5 files of different sizes: 1MB, 5MB, 10MB, 50MB, 100MB.
* All these files were then compressed to individual .zip files, using [WinRAR](https://www.win-rar.com/start.html?&L=0).

# Execution
Below are the results of the individual .zip file exchanges between FTP Server and Client.  

|File Name|Size (in bytes)|Wireshark Capture|Go Backend Capture|
|----|--------------------|-----------------|------------------|
|1mb.zip|1,178|![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/84f8bd89-6f05-4ee4-bca2-95cfa287de82)|![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/20b91975-c7b7-4a8a-b4a2-a32f80e6e248)|
|5mb.zip|5,322|![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/1093f7b1-1340-402a-897a-1790022488a7)|![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/2be3b498-3364-4882-b9cb-6eda272630b5)|
|10mb.zip|10,504|![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/68854582-489f-4dd7-adef-1113f252805b)|![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/79efa497-b808-43a4-bf47-7524d7196b4e)|
|50mb.zip|51,944|![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/ea31c9d0-79f7-4112-8904-3f291691e65f)|![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/95bc4640-7bd2-4e09-9704-b51aec4b6172)|
|100mb.zip|103,746|![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/7baf9a84-a8af-45bf-9fb2-18cd55cfe5fe)|![image](https://github.com/Viasat/Viasat-NetworkTrafficMeter/assets/35864822/8752eb73-5460-4d96-a77c-eb637ee3bf42)|

# Results and conclusion
It's possible to conclude that, given the provided setup (a setting with compressed data and no encryption), our Go backend is capable of retrieving the correct data payload length via the Transport Layer.

# Additional Notes
After concluding the tests, the backend was modified to capture the full length of the packet (headers included) for each captured packet, but this time, no BP filters (such as "tcp") were used.  
Conducting our previous experiments of downloading various files from the internet, it was discovered that the backend was outputting the correct data payload length compared to the browser. However, this was inconsistent when using Streaming services (such as Netflix), especially when compared to OpenNetMeter.
 
