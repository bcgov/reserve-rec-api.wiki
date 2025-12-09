# ENUMs
#### Schema ENUMs
```
protectedArea
geozone
facility
activity
product
asset
policy
permit
calendar
userInfo
userBookings
```
#### Timezone ENUMs
See [timezones](#timezones).
```
America/Vancouver
America/Edmonton
America/Fort_Nelson
America/Creston
```

#### FacilityType ENUMs
```
campground
structure
trail
accessPoint
naturalFeature
dayUse
```

#### FacilitySubType ENUMs
```
// structures
parkingLot
boatLaunch
yurt
building
cabin

// natural features
lake
summit
pointOfInterest
bay
river
beach
```

#### ActivityType ENUMs
```
frontcountryCamp
backcountryCamp
groupCamp
dayuse
boating
cabinStay
canoe
```

#### SubActivityType ENUMs
```
// frontcountryCamp
campsite
walkin
rv

// backcountryCamp
reservation
passport

// groupCamp
*N/A*

// dayuse
vehicleParking
trailUse
shelterUse
saniUse
showerUse
elecUse

// boating
dockMooring
buoyMooring

// cabin
frontcountry
backcountry

// canoe
portionCircuit
fullCircuit
```
#### Season ENUMs
```
regular
offSeason
summer
winter
fall
spring
```
#### Inventory AllocationTypes ENUMs
```
flex
fixed
```
#### Facility Status ENUMs
```
open
closed
```

#### AssetType ENUMS
```
// likely important for reservations
campsite
rvSite
trailCapacityUnit
parkingStall
parkingStallTrailer
bunk
picnicShelter

// less important but still may be used in the future
gatehouse
picnicTable
fireRing
toilet
outhouse
potableWaterSource
foodCache
```
#### PolicyType ENUMs
```
booking
fee
change
party
```
#### Reservation Window Type ENUMs
```
rolling
fixed
```
#### User Role ENUMs
```
superadmin
public
```