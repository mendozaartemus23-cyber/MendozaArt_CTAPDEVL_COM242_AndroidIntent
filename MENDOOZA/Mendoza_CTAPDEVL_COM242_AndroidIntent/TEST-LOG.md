# TODO 12 · Test Log and Reflection

Name: Mendoza, Artemus John  Section: COM242  Date: DECEMBER 10, 2026

Device or emulator used (name and API level): Medium Phone API 34
Does it have a map app? (yes / no / tested both): yes

## Self-check result

LabSelfCheckTest: 8 / 8 passed. If any failed, write the test name and what you think caused it:
All 8 tests passed.

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila | Details screen displayed Campus Tech Expo, Seats: 40, and National University Manila | Yes |
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 | Details screen displayed Seats: 0 correctly | Yes |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form | Showed error "Enter an event title" and stayed on main screen | Yes |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form | Showed error "Enter a whole number of 0 or more" and stayed on main screen | Yes |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form | Showed error "Enter a whole number of 0 or more" and stayed on main screen | Yes |
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled | Details screen displayed "Seats unavailable", "Venue unavailable", and map button was disabled | Yes |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open | External Google Maps app opened showing National University Manila location | Yes |

Screenshots attached (file names): valid_input.png, zero_seats.png, missing_extras.png, map_handoff.png

## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?
3. How does the receiver tell **0 seats** apart from **missing** seat data?

> Opening Event Details uses an explicit Intent because `EventDetailsActivity` is a specific component inside our own app package, so we can target it directly by class name. Opening the venue location uses an implicit Intent because we want to delegate viewing the `geo:` coordinates to any external map app installed on the user's device. The receiver tells 0 seats apart from missing seat data by specifying `-1` as the default value in `getIntExtra()`. When 0 is sent, `getIntExtra()` returns 0 (which is valid), whereas if the extra was not included at all, `getIntExtra()` returns `-1`, letting the receiver know the seat count is unavailable.

