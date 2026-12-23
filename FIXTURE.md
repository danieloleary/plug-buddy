# The Plug Buddy demo fixture

Every number in the demo and the screenshots is invented for this fixture.
Nothing here comes from a real household, a real car, or a real charging
history. This file exists so that claim is checkable, not just asserted.

## The scenario

A fictional Model Y, charging at a fictional Home on a 120 V wall outlet
(12 A), on a fictional weekday schedule. Places: Home, Work (free),
Supercharger. All event times, distances, and state-of-charge changes were
made up for the demo and repeat on purpose: the same 22 mi Work round trip
appears several times because one invented commute is easier to verify than
five invented ones.

## Raw inputs (invented)

- Session: plugged in at Home at 41%, 17h 41m elapsed, constant 1.4 kW.
- Raw energy added: 1.4 kW x 17h 41m = 24.7567 kWh (displays as 24.8 kWh).
- Home rate: $0.28/kWh. Supercharger rate: $0.42/kWh. Work: free.
- Efficiency basis: 300 Wh/mi.
- Nominal outlet power: 120 V x 12 A = 1.44 kW (displays as 1.4 kW).

## Derived figures (computed once, rounded only for display)

- Session cost: 24.7567 x $0.28 = $6.93. Cost is computed from the unrounded
  energy, which is why 24.8 x $0.28 does not reproduce it to the cent.
- Cost per mile: 0.300 kWh/mi x $0.28 = 8.4c/mi at Home; x $0.42 = 12.6c/mi
  at a Supercharger; 0.0c/mi at Work (free).
- Charge rate: 1.4 kW / 0.300 kWh/mi = about 4.7, displayed as +5 mi/hr.
- ETA to 80%: the session gained 33 points (41% to 74%) for 24.7567 kWh,
  implying about 75 kWh usable. Six more points is about 4.5 kWh, about
  3h 13m at 1.4 kW.
- Range: 229 mi at 74% is the car's indicated (rated) range, about 310 mi
  at 100%. It is deliberately not derived from the 300 Wh/mi driving
  efficiency; rated range and recent efficiency are different bases, and
  the real app labels which one it is showing.

## Activity events (all invented)

State of charge chains across the week with no gaps: 84, 72, 63, 54, 45,
50 (after the free Work charge of 3.8 kWh), 41, then the live session to
74. Drives: 31 mi Supercharger to Home (12 points), and the 22 mi Home to
Work round trip (9 points each way) on the days shown.

## Rule for anyone regenerating the demo

Change the raw inputs here first, recompute every derived figure from them,
and regenerate the screenshots from the result. Never tune a displayed
number directly, and never copy a figure from a real installation.
