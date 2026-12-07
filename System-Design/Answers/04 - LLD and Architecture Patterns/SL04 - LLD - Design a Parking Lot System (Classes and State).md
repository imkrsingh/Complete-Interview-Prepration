# SL04. LLD - Design a Parking Lot System (Classes and State)

**Interview Answer (Simple):**
**Parking Lot** is the #1 classic LLD interview question. Start by identifying core entities, relationships, and extensibility:
- **Entities:** `ParkingLot` (Singleton/root) -> has multiple `ParkingFloor`s -> each has `ParkingSpot`s (`COMPACT`, `LARGE`, `BIKE`, `EV`).
- **Vehicles & Tickets:** `Vehicle` (`CAR`, `BIKE`, `TRUCK`), `ParkingTicket` (links `vehicle`, `spot`, `entryTime`, `status`).
- **Extensibility (Patterns):** Use **Strategy Pattern** for `PricingStrategy` (hourly, flat, weekend) and `SpotAllocationStrategy` (nearest to entrance), and **Factory Pattern** for creating Vehicles/Tickets.

**Key Points:**
- **Concurrency at Entry Gates:** Multiple entry gates can request a spot simultaneously—protect spot assignment (`spot.assign(vehicle)`) with a lock or atomic check.
- **Keep Classes Focused:** Don't put payment calculation inside `ParkingSpot`; delegate to `PricingStrategy`.

**Example:**
```ts
enum VehicleType { BIKE, CAR, TRUCK }
interface PricingStrategy { calculate(hours: number, type: VehicleType): number; }

class ParkingTicket {
  constructor(
    public id: string,
    public spotId: string,
    public entryTime: Date
  ) {}
}
```

**Hindi Summary:**
Parking Lot LLD mein `ParkingLot -> ParkingFloor -> ParkingSpot` hierarchy banate hain. Spot allocation aur hourly pricing ke liye **Strategy Pattern** use karte hain, aur multiple entry gates ke liye spot assignment par lock lagate hain.
