* * *
# Goal #
**vpn_no_vpn.py** is a wrapper for **replay_client.py** to run back2back NoVPN, RANDOM, and VPN replays. It automatically turns the vpn on and off (refer to Configuring your VPN section for details on setting up the vpn on your machine). If you need to run one single replay, simply replace **vpn_no_vpn.py** with **replay_client.py** and run it with the same set of arguments.

**IMPORTANT NOTES:** 

1. Only use this script for running back-to-back (i.e. NoVPN, RANDOM, VPN sequentially) replays. It is important that replays are ran in turn and back2back to account for network variations. Running all NoVPNs and then all VPNs defeats the purpose and results in WRONG conclusions.

2. Always stay up to date and use the latest commit in **master** branch from **arash-traffic-differentiation** repository.

3. Report issues to [arash@ccs.neu.edu](mailto:arash@ccs.neu.edu). ***Always include both client and server logs with your issue reports.***

# Client-side #
## Usage ##

```
#!shell

python vpn_no_vpn.py --serverInstance=[] --pcapsFile=[] --extraString=[] --sameInstance=[]
```
## Arguments ##

### Mandatory  arguments:###
* **--serverInstance**: this is the name of the machine that's running replay server script. It should be added to Instance() class in python_lib.py.
* **--extraString**: this string will be appended to all logs and pcaps on the server-side. Use something indicative. For example the name of the network you're running replays on (Tmobile, ATT, ...)
* **--pcapsFile**: each line of this file should be the path for a pcap_folder which you want to replay. pcap_folder is the folder containing client's parsed object. 
* **--sameInstance**: set to True if replay server is running on the same machine as the meddle server. Set to False otherwise. (If --sameInstance is set to True, when doing replays over vpn, the --serverInstance is automatically changed to VPN (with ip address = 10.101.101.101 -- see Instance() object in python_lib). This is changed back to user's defined serverInstance after the replay over vpn).

Assume you want to play back2back (NoVPN, RANDOM, and VPM) replays for two parsed pcap folders, YouTube and Skype. 
You should do the following:

1. Make sure you have parsed folders for both YouTube and Skype, non-random AND random, in the same parent directory. So you should have the following directory:
     * /MyDir/youtube_144p/
     * /MyDir/youtube_144p_random/
     * /MyDir/skype_audio_10secs/
     * /MyDir/skype_audio_10secs_random/

2. Create a text file that looks like below and pass it to --pcapsFile
```
#!shell

/MyDir/youtube_144p/
/MyDir/skype_audio_10secs/
```

**NOTE:** /MyDir/youtube_144p_random/ and /MyDir/skype_audio_10secs_random/ are NOT included in --pcapsFile.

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
    
### Do not change ###
* **--timing**: if True, client preserves inner packet timing when sending out packets to server. Server uses gevent, meaning overwhelming the server can cause bad behavior. Need more testing to see if it's ok to set timing to False. (Default: True)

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
Arguments are passed to the script as **--key=value**. These arguments could be passed directly, or using a config file (--ConfigFile) where each line is **key=value**. The repository includes a **configs.cfg** file which includes the set of arguments that have to be pass to the servers when running on our Amazon EC2 instances. It is highly recommended to use this file as the value for **--ConfigFile**.

Next, we describe mandatory and optional arguments.

#### Mandatory  arguments:####
* **--NoVPNint**: this is the interface which tcpdump runs on for replays over vpn (it's usually something like eth0).
* **--VPNint**: this is the interface which tcpdump runs on for replays over vpn (it's the interface of the tun device. It's usually something like tun0). If replay server is NOT running on the same machine as the meddle server, then use the same interface as you've used for NoVPNint (i.e. eth0 in above example)
* **--pcap_folder**: This is either the path to the folder containing parsed objects, or a text file where each line is path to a folder containing parsed objects (loading multiple folders). ***IMPORTANT: if you're running vpn_no_vpn.py on the client-side, you MUST load non-random and random parsed folders for each app you want to replay. So you should feed a text file to this argument which looks like this:***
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
* **sidechannel_port**: the port that servers side channel is running on (Default: 55555).

## Analyzer server ##
Every time the client finishes a set of back-to-back replays, it send a request to analyzer server asking it to analyze for results (this is done in **vpn_no_vpn.py** at the end of each replay set). Client can also send requests to this server to receive results for previously analyzed replays.

```
#!shell

sudo python replay_analyzerServer.py --ConfigFile=configs.cfg
```

Just like the replay server, you can run the replay analyzer with the same config file which includes the following required arguments.

###Arguments###
* **--areaThreshold**: threshold for area test (Default: 0.2)
* **--ks2Threshold**: threshold for KS-2 test (Default: 0.95)
* **--alpha**: alpha for KS-2 test (Default: 0.95)
* **--xputInterval**: interval for tshark xput calculations (Default: 0.25)
* **--analyzerPort**: analyzer server port (Default: 56565)

# Configuring your VPN #
The current script responsible for turning on/off the vpn only works on Mac OS X. It assumes you already have your vpn configured and named the service **meddle**.

To configure your vpn on Mac OS X, follow these steps:

1. System Preferences -> Network 
2. Click on + on the bottom left
3. Select VPN as the interface 
4. Select Cisco IPSec as VPN type
5. Set Service Name to **meddle** (IMPORTANT! Do not use other names)
5. Click Create
7. Select your newly created meddle service from the left panel
6. Set Server address to the ip of the meddle machine you're intending to use
7. Insert your Account Name and Password (if you don’t have one, ask [choffnes@ccs.neu.edu](choffnes@ccs.neu.edu)) 
8. Click on Authentication setting 
9. Set **PreSharedKey** as the Shared Secret.
10. Click OK
11. Click Apply


# Known limitations and issues #
1. Current script for turning on/off the vpn only works on Mac OS X.
2. **--multipleInterface** should always be set to **False** when doing tests over VPN, otherwise it goes 
    around the VPN (this is at least the case in Mac OS X). So if for example you're tethering a phone to run replays, make sure all other interfaces are disconnected/inactive and set **--multipleInterface=False**.
