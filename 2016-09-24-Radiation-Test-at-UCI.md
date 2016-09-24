# Test Procedure
## Overview
We expose the Avionics stack for 30 minutes to 662 keV gamma rays from a Cesium source, preferably while remotely monitoring latch-up status via cable-connected PC outside the test cell.

After the exposure, the radiation source is deactivated, and the cell is opened to inspect the Avionics, verifying latch-up status.  Then we wait until the watchdog timer resets the board, which can be seen from the PC.  If an hour and 8 minutes pass, for example, and no reset occurs, test failed. If a human has to physically/manually resets the board, test failed (because you cannot do that from orbit).  If the board avoids latch-up or resets itself afterwards, test passed!
