# SS04. Design Uber or Ride-Sharing (Geospatial Indexing, Quadtree, H3)

**Interview Answer (Simple):**
Uber's core challenge is matching a rider with nearby drivers in real time while millions of drivers update their `(lat, lng)` every 3–5 seconds.
1. **Location Ingestion:** Drivers stream GPS coordinates over **WebSockets / gRPC** to a Location Service, which updates **Redis Geo (`GEOADD`)** or an in-memory **H3 Hexagonal Grid / Quadtree / Geohash** index (not disk-heavy SQL on every 3-second ping!).
2. **Matching:** When a rider requests a ride, query the rider's H3 cell + neighboring cells (e.g., 3km radius) to get nearby available drivers, filter by vehicle type/ETA, and dispatch the request one-by-one (with a 15s accept timeout + distributed lock so two riders don't get the same driver).

**Key Points:**
- **Why H3 / Geohash / Redis Geo?** Standard SQL `WHERE lat BETWEEN ... AND lng BETWEEN ...` is too slow for millions of moving points; **H3** converts `(lat, lng)` into a single hexagonal cell ID (`O(1)` lookup).
- **Write-Heavy Location Updates:** Keep live driver locations in **Redis** (in-memory, TTL 30s) and batch-flush trip breadcrumbs to Cassandra/S3 for analytics/billing.

**Example:**
```text
Driver GPS (every 4s) -> WebSocket -> Redis GEOADD drivers:mumbai lng lat driverId
Rider requests Ride   -> GEORADIUS / H3 Neighbors (3km) -> Lock Driver -> Send Offer
```

**Hindi Summary:**
Uber mein har 4 second aane wale driver GPS updates ko SQL mein nahi, balki **Redis Geo / H3 Hexagonal Grid / Geohash** mein store karte hain. Ride request aane par nearby cells ke drivers nikal kar distributed lock ke saath offer bhejte hain.
