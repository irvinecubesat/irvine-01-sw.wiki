
# Overview
We expose the Avionics stack for 30 minutes to 662 keV gamma rays from a Cesium source, while remotely monitoring latch-up status via an ethernet-connected PC outside the test cell.

After the exposure, the radiation source is deactivated, and the cell is opened to inspect the Avionics, verifying latch-up status.  Then we wait until the watchdog timer resets the board, which can be seen from the PC.  If an hour and 8 minutes pass, for example, and no reset occurs, test failed. If a human has to physically/manually resets the board, test failed (because you cannot do that from orbit).  If the board avoids latch-up or resets itself afterwards due to the hardware watchdog, test passed!

# Hardware Configuration
* Tyvak Intrepid Board
* UHF Board
* Interface Board with Power, ethernet, usb
* R118 resistor shorted for 68 min Watchdog Timer duration
* Dell Pentium 4 Tower PC
## Cable connections
* Connect ethernet cable from PC (lower, ethernet interface card) to Interface Board 
* ~~Connect ethernet cable from PC (upper, built-in ethernet port) to internet for remote monitoring.~~
* ~~Connect serial cable from BC to Umbilical Board~~
* Connect power adapter to Interface Board
* Connect Umbilical cables to Intrepid Board

No internet connection was available at the UCI testing site and serial connection was deemed unnecessary during the test as the ethernet connection was sufficient.

# Software
Software on the board is version 00.00.04 of irvine-01 sw and cfg.
Gateway PC is running Ubuntu 14.04.5

# Test Preparation
On the gateway, /home/avionics/scripts has two scripts:
* `monitor.sh` - copy to the Intrepid Board /data/scripts directory. 
```
$ ssh root@192.168.0.100 mkdir -p /data/scripts
$ scp ~avionics/scripts/monitor.sh /data/scripts
```
* `beaconMonitor.sh` - run this during the test on the host pc to receive beacon packets.

# Test Procedure
## Prior to starting the test
1. Create two terminal windows for monitoring
2. In *Terminal Window #1*, ssh to 192.168.0.100:
  ```
  $ ssh root@192.168.0.100
  ```
3. Set the current date and time (no curly braces) if board has been rebooted.
  ```
  $ date -s YYMMDDhhmmss
  ```
  Example:
  ```
  $ date -s 201609240706
  ```
4.  Run the monitor.sh script
  ```
  $ /data/scripts/monitor.sh
  ```
5. In *Terminal Window #2*, launch beaconMonitor.sh to monitor beacon packets received by the
   gateway computer
  ``` 
  ~avionics/scripts/beaconMonitor.sh
  ```

## Test Execution
1. Expose the Avionics stack for 30 minutes to 662 keV gamma rays from a Cesium source
2. Wait 68 min for watchdog reset
3. After the test stop the monitor.sh program using `control-c` in Terminal Window #1
4. Record test results:
   * Hardware WatchDog resets the board during the test
   * Board is accessible via Ethernet or Serial connection

Intrepid monitoring logs are located in /data/monitor on the intrepid.  Each log is time stamped with the start date/time.
Beacon monitoring logs are located in ~avionics/logs/beaconMonitor.log on CubeSat Gateway.  These logs will be archived after the test for analysis.

# Test Scripts
The following test scripts are used for monitoring the system during the test.
## monitor.sh
[monitor.sh](https://github.com/irvinecubesat/irvine-01-sw/blob/00.00.04/scripts/monitor.sh) is executed on the Intrepid board and prints out information about the board every 30 seconds by default.  If a different monitoring interval is desired, you can set the interval in seconds using the first argument to the script.  Logging is written to the /data/monitor directory with a timestamp in the file name.

Example output from monitor.sh:
```
# ./monitor.sh 
####
# Test Start:  Sat Sep 24 07:06:19 UTC 2016 (monitor interval 30)
# Logging every 30 seconds to /data/monitor/monitor_20160924_070618.log
####
daughter_aTmpSensor  temp:       24.500000 C
daughter_bTmpSensor  temp:       24.750000 C
threeV_plTmpSensor   temp:       24.250000 C
rf_ampTmpSensor      temp:      -273.000000 C
atmelPwrSensor       volt:        4.023987 V
atmelPwrSensor       current:     0.025574 A
threeVPwrSensor      volt:        3.299988 V
threeVPwrSensor      current:     0.018127 A
threeV_plPwrSensor   volt:        3.275986 V
threeV_plPwrSensor   current:     0.003189 A
fiveV_plPwrSensor    volt:        0.007996 V
fiveV_plPwrSensor    current:    -0.002701 A
daughter_aPwrSensor  volt:        0.003998 V
daughter_aPwrSensor  current:    -0.000885 A
daughter_bPwrSensor  volt:        0.007996 V
daughter_bPwrSensor  current:    -0.003601 A
fuelGaugeOne         volt:        4.040588 V
fuelGaugeOne         current:     0.000000 A
fuelGaugeOne         currentAccum:    0.000000 A
fuelGaugeTwo         volt:        0.000000 V
fuelGaugeTwo         current:     0.000000 A
fuelGaugeTwo         currentAccum:    0.000000 A
processes=8635
procs_running=3
procs_blocked=0
memFree=101972
LDC: 117
Critical Process Events:
50002|3|1970-01-01 01:15:54|beacon 1|1
50002|3|1970-01-01 01:16:54|beacon 2|1
50002|3|1970-01-01 16:19:24|beacon 3|1
####
^C####
# Test end: Sat Sep 24 07:06:27 UTC 2016
####
```
## beaconMonitor.sh
  [beaconMonitor.sh](https://github.com/irvinecubesat/irvine-01-sw/blob/00.00.04/scripts/beaconMonitor.sh) runs on the CubeSat Gateway PC and listens for the message produced by the irvine-01 [beacon process](https://github.com/irvinecubesat/irvine-01-sw/blob/00.00.04/beacon/beacon.c) running on the Intrepid board.  beacon sends out the message "IRVINE-01" every 17 seconds.

  Sample Output:
  ```
avionics@cubesatgateway:~/scripts$ ./beaconMonitor.sh 
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on eth1, link-type EN10MB (Ethernet), capture size 65535 bytes
07:14:46.702364 IP 192.168.0.100.50000 > 192.168.0.1.50000: UDP, length 10
	0x0000:  4500 0026 0000 4000 4011 b911 c0a8 0064  E..&..@.@......d
	0x0010:  c0a8 0001 c350 c350 0012 e526 0149 5256  .....P.P...&.IRV
	0x0020:  494e 452d 3031 0000 0000 0000 0000       INE-01........
```

# Result
Test PASSED!

The Intrepid and UHF card were connected to both umbilicals to the interface board, which used both USB and DC adapter, plus an Ethernet cable to connect to a PC, but no RS232 cable was connected.

Gamma-ray exposure commenced at approximately 10:15 am and lasted 30 minutes, at a dose of 2 kilogrey of 662 keV photons.  No latch-up was encountered.  About 6 minutes after that exposure ended, the watchdog timer reset the system, as planned.

No Z-Card was attached for this test.  No battery cables were available (or attached) either, so all power came from the DC adapter and USB cable.