about relay_board, what it does
- up to 12 stations
- uses cheap relay boards, or anything else that can be switched by the RasPi 3.3V IO

relay boards
- examples of boards known to work
- things to look for: 5V relays, protection for RasPi (i.e. optosiolators), protection diodes,
- SSR?

wiring
- connect relay board(s) to RasPi
- connect relay board to sprinkler valves, power (24VAC)

Tips
- LEDs on some relay boards (SainSmart) degrade and prevent relay from activating. Fix is to either replace the LED or solder a wire jumper over it.
- 