We'll use document based db + SQL DB.<br>
When we need the schemaless paradiagm will depends on documents, and when needs for ACID and its common concepts will depends on SQL

# Documents

## ProfileLevel
- id ObjectID
- name String
- benefits Array[String]

## ProfileType
- id ObjectID
- name String

## Country
- id ObjectID
- name String
- mobileCode String

## CarType
- id ObjectID
- name String

## CarMake
- id ObjectID
- name String

## Users
- id ObjectID
- name String
- mobile String
- mobileCountry Country
- password String
- profileType ProfileType
- isActive bBoolean

## PassengerProfile
- id ObjectID
- user User
- pictureUrl String
- level ProfileLevel

## DriverProfile
- id ObjectID
- user User
- pictureUrl String
- level ProfileLevel
- availableForRides Boolean
- carMake CarMake
- carManufacturerYear Number
- carType CarType

## RideType
- id ObjectID
- name String
- pictureUrl String
- milePrice Number
- waitingMinutesIncluded Number
- extraWaitingMinutePrice Number, should calculated once the driver in pickup point + the `waitingMinutesIncluded` passed and the passenger didn't picked in.
- cancellationPassengerFees Number, added to next trip
- cancellationDriverFees Number, deducted from his next trip

## Point
- lat String
- lng String

## Ride
- id ObjectID
- rideType RideType
- rideTypeSnapshot Json
- passenger PassengerProfile
- driver DriverProfile
- pickupPoint Point
- dropoffPoint Point
- distanceMile Number
- extraWaitingMinute Number
- acceptedPrice Number, the driver's offer accepted by the passenger (must be >= `milePrice` x `distanceMile`), used in the invoice
- rateCar Number, nullable, 1..5 set by passenger after completion
- rateDriver Number, nullable, 1..5 set by passenger after completion
- status ENUM [Created, Pending, WaitingDriver, DriverArrived, Ongoing, Arrived, Completed, Cancelled, Rated]

## Admin
- id ObjectID
- name String
- username String
- password String
- role ENUM [Accountant, Content, Manager]

---

# Tables

## Invoice
- id ULID
- rideId String
- total Number, vat excluded
- vat Number
- discount Number, vat excluded
- grandTotal Number, = (total - discount) + vat
- status ENUM [Draft (Ride before arrived), Pending, Paid]
- paymentMethod ENUM [cash, online]
- paymentTransaction PaymentTransaction, nullable at default

## PaymentTransaction
- id ULID
- amount Number
- userId String
- gatewayReference String
- status ENUM [Pending, Paid, Rejected, Refunded]
