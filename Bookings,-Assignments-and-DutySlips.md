A [[Booking]] is a record of a service request from a customer. A customer can be an instance of [[Customer]] or a booking can be marked as "retail", i.e. a standalone booking with no associated customer ID. 

[[Assignment]]s are collections of one or more bookings grouped together for assignment of [[Vehicle]]s/[[Driver]]s

[[DutySlip]]s record assignment execution. DutySlips are issued by the dispatcher and can be created and deleted but not updated.

A DutySlip can not be deleted once the open time has been set by the driver, i.e. after execution on an assignment has begun.
