# Mobi-Genesis

**Campus ride sharing · Creative Cadres · Yugmora Hackathon · Mobility Tech · YGMT015**

Mobi-Genesis helps students find a ride to campus that fits their route, schedule and budget. It also helps them finish the journey if a driver cancels midway. Passengers can review a replacement pickup and the revised total fare before they agree to switch.

## Can two minutes make room for two more students?

In our Monday simulation, 76 passengers need rides and 24 potential drivers have seats to offer. The matching engine first considers drivers willing to share if their conditions are met. It then tests whether small changes to departure times could help more students reach campus on time.

| Step | Passengers matched | Change |
| --- | ---: | ---: |
| Start with posted rides | 29 | — |
| Include eligible drivers with conditional offers | 36 | +7 |
| Move one driver's departure two minutes later | 38 | +2 |

The last change lets some passengers switch cars, freeing seats for others. We call this the **Mobility Butterfly Effect**. The figures come from one repeatable simulation with synthetic data. Results depend on the starting assignments.

## How a ride works

1. **Offer a ride.** A driver posts a route, date, departure time, available seats and fare.
2. **Find a match.** The system checks route overlap, pickup and drop-off order, walking distance, timing, vehicle type, seat availability and budget.
3. **Confirm a seat.** The passenger requests a ride and the driver confirms the booking.
4. **Recover from a cancellation.** If the trip ends early, the passenger can search for an onward ride from the interruption point and review the new cost before accepting.

### What happens to the fare?

Suppose a passenger agrees to ₹100 for a trip. The completed part costs ₹50, and a replacement driver quotes ₹80 for the rest. Mobi-Genesis shows the **₹130 total and ₹30 increase** before the passenger decides. The simulator can also show how a proposed rescue fund would reduce that increase.

## Project status

| Component | Scope |
| --- | --- |
| Booking pilot | Single-date ride offers, passenger requests, driver confirmation, onward ride search and payment acknowledgements |
| Browser simulator | Weekly commute planning, schedule adjustments, cancellation scenarios and fare comparisons using sample trips |
| Proposed extensions | Negotiated fare splits, a rescue fund for interrupted journeys and a Gnani voice assistant |

The pilot records payment reports and acknowledgements. It does not automatically charge passengers or verify bank transfers.

## Technology

| Layer | Tools |
| --- | --- |
| Web interface | HTML, CSS, JavaScript |
| Backend | Dart and Serverpod |
| Database | PostgreSQL |
| Routing | Optional OSRM integration with straight-line estimates as a fallback |

## Explore the demo

The source code is in the separate project package. These steps require an extracted copy of that package.

1. Open `mobi_genesis_server/web/mobi/index.html` in Chrome or Edge.
2. Select **Founder**, choose **Fill PIN**, and sign in.
3. Select **Reset**, choose **Monday**, and run **Genesis**.
4. Open **Butterfly effect** and apply Nikhil's two-minute departure change to reproduce the 38 matches.
5. In **Rescue centre**, simulate Aarav's cancellation and review the suggested alternatives. Open **Fare continuity** to compare costs with and without rescue funding.

The browser demo runs locally with sample data and makes no payments.
