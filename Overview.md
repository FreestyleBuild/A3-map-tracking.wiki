## # Welcome to the A3-map-tracking wiki!

## An easy to use map tracker Script.


This script enables you to track your movement across the map using markers. To show yur movements on the map use the action menu and select "Show Tracking Data", use "Hide Tracking Data" to hide the markers from the map again.


# Features:

- A new tracking point is automatically generated after 6 seconds or 200m of movement
- Color of the Marker corrospodents with movement speed
- every 10 markers day time is displayed
- when 20m above the ground elevation is also displayed


# Color code:

- White: No movement
- Black: less then 5 km/h
- Grey: between 5 km/h and 15 km/h
- Khaki: between 15 km/h and 50 km/h
- Green: between 50 km/h and 100 km/h
- Yellow: between 100 km/h and 200 km/h
- Orange: between 200 km/h and 500 km/h
- Red: between 500 km/h and 700 km/h
- Pink: between 700 km/h and 1000 km/h
- Purple: above 1000 km/h


# Usage and Set-up:

Copy the "tracking" folder into your Arma 3 mission folder. Then add `nul = [this] execVM "tracking\trackingInit.sqf";` into the Init field of the units which shoudl be able to track themselves.

This work is licensed under the Arma Public License Share Alike
for more info visit:
https://www.bohemia.net/community/licenses/arma-public-license-share-alike
