# Test Procedure
## Overview
We expose the Avionics stack for 30 minutes to 662 keV gamma rays from a Cesium source, preferably while remotely monitoring latch-up status via cable-connected PC outside the test cell.

After the exposure, the radiation source is deactivated, and the cell is opened to inspect the Avionics, verifying latch-up status.  Then we wait until the watchdog timer resets the board, which can be seen from the PC.  If an hour and 8 minutes pass, for example, and no reset occurs, test failed. If a human has to physically/manually resets the board, test failed (because you cannot do that from orbit).  If the board avoids latch-up or resets itself afterwards, test passed!

## Hardware Configuration
* Tyvak Intrepid Board
* UHF Board
* Umbilical Board with Power, ethernet, usb
* R118 resistor shorted for 68 min Watchdog Timer duration
* Dell Pentium 4 Tower PC

### Cable connections
* Connect ethernet cable from PC (lower, ethernet interface card) to Umbilical Board 
* Connect ethernet cable from PC (upper, built-in ethernet port) to internet for remote monitoring.
* Connect serial cable from BC to Umbilical Board
* Connect power adapter to Umbilical Board
* Connect Umbilical cables to Intrepid Board

## Test Preparation
On the gateway, /home/avionics/scripts has two scripts:
* `monitor.sh` - copy to the Intrepid Board /data/scripts directory. 
```
$ ssh root@192.168.0.100 mkdir -p /data/scripts
$ scp ~avionics/scripts/monitor.sh /data/scripts
```
* `beaconMonitor.sh` - run this during the test on the host pc to receive beacon packets.

## Software Test Procedure
### Prior to starting the test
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
5. In *Terminal Window #2*, launch monitorBeacon.sh to monitor beacon packets received by the
   gateway computer
  ``` 
  ~avionics/scripts/beaconMonitor.sh
  ```

If needed, the serial console may be used in step 2 above:
```
sudo minicom
```

### Test Execution
1. Expose the Avionics stack for 30 minutes to 662 keV gamma rays from a Cesium source
2. Wait 68 min for watchdog reset
3. After the test stop the monitor.sh program using `control-c` in Terminal Window #1
4. Record test results:
   * Hardware WatchDog resets the board during the test
   * Board is accessible via Ethernet or Serial connection

Monitoring logs are located in /data/monitor.  Each log is time stamped with the start date/time.