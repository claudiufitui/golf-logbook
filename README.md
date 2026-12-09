# Golfozaur 3000

Live engine data and trip logging for a 2008 VW Golf 5 1.9 TDI (BLS), through a Bluetooth OBD-II adapter (Vgate iCar Pro 2S), in Chrome on Android.

- Home: a START/STOP button, as in a car. START connects to the adapter and follows the start step by step (battery at rest, key halfway, start); STOP ends the trip and lets the adapter go. Below it, the latest trip.
- Drive: an instrument cluster with the revs (their limit rises as the coolant warms), speed and gear, coolant, boost and consumption.
- VW mode: reads the engine computer directly in VW's own protocol (TP 2.0 over CAN), read-only. Rpm and boost come first; injector corrections, torque limits and the DPF's regeneration data are kept with each trip for the engine's long-term picture, and shown on each trip's page.
- Trips: every trip is stored on the phone (IndexedDB), with what its fuel cost at the diesel price of its day (from the fill-ups logged, or a price typed in). Trips can be exported as CSV and sent to a GitHub repository.
- Car: VIN, readiness monitors, fault codes (read-only, never cleared), supported sensors, adapter log.

Built with Claude.

Golfozaur's skull is "T-rex skull" by Delapouite, from [game-icons.net](https://game-icons.net), under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), recoloured and with its lower jaw cut free to move.
