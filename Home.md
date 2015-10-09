# **Instructions on running back-to-back replays** #

* * *

[TOC]

* * *
# Goal #
Run a single replay between the client and server. Steps are:

1. Record traffic
2. Parse the recorded trace
3. Run the server
4. Run the client

This doc covers steps 3 and 4.

**IMPORTANT NOTES:** 

1. Always stay up to date and use the latest commit in **master** branch from **arash-traffic-differentiation** repository.

2. Report issues to [arash@ccs.neu.edu](mailto:arash@ccs.neu.edu). ***Always include both client and server logs with your issue reports.***

* * *

# Server-side #
Before running any replays, you should make sure your replay and analyzer servers are up and running.

## Replay server ##

```
#!shell

sudo python replay_server.py --ConfigFile=configs.cfg
```

(note that you MUST run with ***sudo***)

### Arguments ###
Arguments are passed to the script as **--key=value**. These arguments could be passed directly, or using a config file (--ConfigFile) where each line is **key=value**. The repository includes a **configs_local.cfg** file which includes the set of arguments that have to be pass to the servers when running on our Amazon EC2 instances. It is highly recommended to use this file as the value for **--ConfigFile**.

Next, we describe mandatory and optional arguments.

#### Mandatory  arguments:####
* **--NoVPNint**: this is the interface which tcpdump runs on for replays in the clear (it's usually something like eth0).
* **--VPNint**: [NOTE: if you're note using a VPN, the value for this doesn't matter, but you still have to provide it.] this is the interface which tcpdump runs on for replays over vpn (it's the interface of the tun device. It's usually something like tun0). If replay server is NOT running on the same machine as the meddle server, then use the same interface as you've used for NoVPNint (i.e. eth0 in above example).
* **--pcap_folder**: This is either the path to the folder containing parsed objects, or a text file where each line is path to a folder containing parsed objects (loading multiple folders).
```
#!shell

/Users/arash/myPcapFolders/youtube_144p/
/Users/arash/myPcapFolders/youtube_144p_random/
/Users/arash/myPcapFolders/skype_audio_10secs/
/Users/arash/myPcapFolders/skype_audio_10secs_random/
```

The config file (config.cfg) already point to a file with correct format and loads objects for ALL apps.

#### Optional arguments ####
* **--mainPath**: path to the directory where results, logs, ... are stored (default: /data/RecordReplay/)
* **--resultsPath**: path to the directory (relative to mainPath) where results are stored (default: ReplayDumps)
* **--logsPath**: path to the directory (relative to mainPath) where logs are stored (default: logs)
* **--replayLog**: name of the replay file.
* **--errorsLog**: name of the error log file.
* **--serverLog**: name of the server log file.
* **--original_ports**: if True, preserves original server ports. (Default: True)
* **--original_ips**: if True, preserves original server IPs. Only set True in the testbed. (Default: False)
* **--multipleInterface**: set to True if your device has multiple active network interfaces and you want to use an interface other than your system's default interface. (Default: False)
* **--publicIP**: Public IP address of the server. Only required if --multipleInterface=True
* **--iperf**: if True, it runs an iperf server. (Default: True)
* **--iperf_port**: port which iperf runs on. (Default: 5555)
* **--serialize**: parser serialized client/server objects using both pickle and JSON. This tells the client which one to use. Apparently for the android app we need to use JSON. (Default: pickle)
* **--sidechannel_port**: the port that servers side channel is running on (Default: 55555).

* * *

# Client-side #
## Usage ##

```
#!shell

python replay_client.py --serverInstance=[] --pcap_folder=[] --extraString=[]
```
## Arguments ##

### Mandatory  arguments:###
* **--serverInstance**: this is the name of the machine that's running replay server script. **It should be added to Instance() class in python_lib.py**.
* **--extraString**: this string will be appended to all logs and pcaps on the server-side. Use something indicative. For example the name of the network you're running replays on (Tmobile, ATT, ...)
* **--pcap_folder**: this is the path for a pcap_folder which you want to replay. pcap_folder is the folder containing client's parsed object. 

### Optional arguments ###
* **--rounds**: number of rounds you want to run the replays. (Default: 1)
* **--tries**: number of tries before giving up. (Default: 1)
* **--doTCPDUMP**: set to True if you want to run tcpdump on client side for your replays. (Default: False)
* **--tcpdump_int**: this is the interface which tcpdump runs on. Mandatory if doTCPDUMP=True
* **--multipleInterface**: set to True if your device has multiple active network interfaces and you want to use an interface other than your system's default interface. (Default: False) ***read known issues below regarding this argument***
* **--publicIP**: mandatory if --multipleInterface=True. This is the public IP of the interface which you want to use.
* **--iperf**: if True, runs an iperf test before replay. (Default: False)
* **--result**: if True, receives results from server at the end of replay. Currently replay server produces no real time results, so if True, server just send a dummy file. (Default: False)
* **--jitter**: if True, sends jitter info to server once replay is done. (Default: True)
* **--serialize**: parser serialized client/server objects using both pickle and JSON. This tells the client which one to use. Apparently for the android app we need to use JSON. (Default: pickle)
* **--resultsFolder**: the folder where all tcpdump and jitter files are stored in. (Default: Results)
* **--jitterFolder**: the folder made *inside* **resultsFolder** to store jitter files. (Default: jitterResults)
* **--tcpdumpFolder**: the folder made *inside* **resultsFolder** to store tcpdump files. (Default: tcpdumpsResults)
* **sidechannel_port**: the port that servers side channel is running on. ONLY change this if you've changed it on the server side as well. Otherwise client won't be able to contact the server. (Default: 55555)
* **--timing**: if True, client preserves inner packet timing when sending out packets to server. Server uses gevent, meaning overwhelming the server can cause bad behavior. (Default: True)

* * *