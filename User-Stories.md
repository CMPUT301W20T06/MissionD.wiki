# User stories detailing the rationale below.

### Requests
[US 01.01.01](#111)\
[US 01.02.01](#121)\
[US 01.03.01](#131)\
[US 01.04.01](#141)\
[US 01.05.01](#151)\
[US 01.06.01](#161)\
[US 01.07.01](#171)\
[US 01.08.01](#181)\
[US 1.10.01](#11001)\
[US 1.11.01](#11101)
### Status
[US 02.01.01](#211)
### User profile
[US 03.01.01](#311)\
[US 03.02.01](#321)\
[US 03.03.01](#331)
### Searching
[US 04.01.01](#411)
### Accepting
[US 05.01.01](#511)\
[US 05.02.01](#521)\
[US 05.03.01](#531)
### Offline behavior
[US 06.01.01](#611)\
[US 06.01.02](#612)
### Location
[US 07.01.01](#711)\
[US 07.01.02](#712)
### Payment
[US 08.01.01](#811)\
[US 08.01.02](#712)
## Requests
<a id="111"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 01.01.01 |
| Description | As a rider, I want to request rides between two locations: our app can allow a rider inputs 2 Locations in different blanks one is Startpoint, and another is Endpoint, which is storing in String format.|
| Risk Level | Low |
| Size | Couple of hours |

<a id="121"/></a>
| Type | Description |
| -- | -- | 
| User Story ID | US 01.02.01 |
| Description | As a rider, I want to see the current request I have open: After making a request, riders can see the estimated cost, start-position, end-position, and route in this request.|
| Risk Level | High |
| Size | One or two days |

<a id="131"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 01.03.01 |
| Description | As a rider, I want to be notified if my request is accepted: if a driver accepts a request. The rider who makes this request should get a notification that her or his request has been accepted. And now, they are able to see the driver information added in this request, as well as riders.|
| Risk Level | Medium |
| Size | One day |

<a id="141"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 01.04.01 |
| Description | As a rider, I want to cancel requests: there are two cases about canceling. #1 rider cancels before pick up. #2 rider cancels before a driver accepted. if riders cancel a request, all information about this request should be discarded.|
| Risk Level | Medium |
| Size | One day |

<a id="151"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 01.05.01 |
| Description |As a rider, I want to be able to phone or email the driver who accepted a request: if driver information is already in the request(done in 01.03.01), users can click drivers then the email, and phone number should pop up.|
| Risk Level | Low |
| Size | Couple of hours |

<a id="161"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 01.06.01 |
| Description |As a rider, I want an estimate of a fair fare to offer to drivers, and I should be able to offer more: there should be estimated money in a request according to distance(as described in US 01.02.01). And riders have an optional choice that adds some more money to find a driver quicker.|
| Risk Level | High |
| Size | Couple of days |

<a id="171"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 01.07.01 |
| Description |As a rider, I want to confirm the completion of a request and enable payment: If riders decide to add more money to find a driver quicker, there should be confirmation and let riders pay.|
| Risk Level | High |
| Size | One day |

<a id="181"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 01.08.01 |
| Description |As a rider, I want to cancel a ride before the rider picks me up: riders can still cancel orders until they are picked up.|
| Risk Level | Low |
| Size | Couple of hours |

<a id="11001"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 1.10.01 |
| Description |As a rider, I want to see the driver's profile and ratings: if drivers accept requests, riders are able to see the ratings and profile of drivers.|
| Risk Level | Low |
| Size | Couple of hours |

<a id="11101"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 1.11.01 |
| Description |As a rider, I want to rate a driver for his/her service thumbs up or thumbs down: after an order has been completed, riders can rate his or her drive by clicking the thumbs up button or thumbs down button.|
| Risk Level | Low |
| Size | Couple of hours |


## Status
<a id="211"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 02.01.01 |
| Description |As a rider or driver, I want to see the status of a request that I am involved in the User profile: six status in Riders:  online, a request pending, the request has been accepted, the driver has arrived, the riding started.  Five status in Drivers:  online, accept a request, waiting for passengers, passengers picked up(the riding started).|
| Risk Level | Medium |
| Size | One day |

## User profile
<a id="311"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 03.01.01 |
| Description |As a user, I want a profile with a unique username and my contact information: users name is unique, there is no repeated username in DB. Contact should correspond to the unique key user_name(in firebase hashmap).|
| Risk Level | Medium |
| Size | One day |

<a id="321"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 03.02.01 |
| Description |As a user, I want to edit the contact information in my profile: contact information in DB can be changed.|
| Risk Level | Low |
| Size | Couple of hours |

<a id="331"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 03.03.01 |
| Description |As a user, I want to, when a username is presented for a thing, retrieve and show its contact information: once username has been clicked, the window pops up. And the contact information about this user will show on this window.|
| Risk Level | Low |
| Size | One day |

## Searching
<a id="411"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 04.01.01 |
| Description |As a driver, I want to browse and search for open requests by geo-location: When drivers click browse, then we make drivers' current position be the origin and search valid requests within XX km(developers can set it in the back-end).|
| Risk Level | High |
| Size | Couple of days |

## Accepting
<a id="511"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 05.01.01 |
| Description |As a driver, I want to accept a request I agree with and accept that offered payment upon completion: before I pick up a rider, I have to confirm this request and accept the estimated earning after I pick up the rider.  |
| Risk Level | High |
| Size | One day |


<a id="521"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 05.02.01 |
| Description |As a driver, I want to view the currently active request: drivers are able to see how is the processing about this current active request.|
| Risk Level | High |
| Size | One day |

<a id="531"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 05.03.01 |
| Description |As a driver, I want to be notified if my ride offer was accepted: Drivers will be notified if riders double-check and confirm their payment.|
| Risk Level | Low |
| Size | One day |

## Offline behavior
<a id="611"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 06.01.01 |
| Description |As a driver, I want to see requests that I already accepted while offline: the status of this request should be kept to make sure drivers can see it still.|
| Risk Level | High |
| Size | One day |

<a id="621"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 06.02.01 |
| Description |As a rider, I want to see the current request, even if I am offline. the status of this request should be kept to make sure riders can see it still.|
| Risk Level | High |
| Size | Couple of days |


## Location
<a id="711"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 07.01.01 |
| Description |As a rider, I want to specify a start and end geo-locations on a map for a request: riders have an optional choice that they can move an icon on a map to chose start location and end location.|
| Risk Level | High |
| Size | One day |

<a id="721"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 07.02.01 |
| Description |As a driver, I want to view start and end geo-locations on a map for a request: drivers are able to see riders' start and end position.|
| Risk Level | Medium |
| Size | One day |

## Payment
<a id="811"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 08.01.01 |
| Description |As a rider, I wish to generate a QR-Bucks QR Code for my driver to scan to pay them: riders are able to let drivers scan their generated QR Code according to the real cost in riding.|
| Risk Level | high |
| Size | Two days |

<a id="812"/></a>
| Type | Description |
| -- | -- |
| User Story ID | US 08.02.01 |
| Description |As a driver I want to scan my rider's QR-Bucks to get paid: drivers can earn money from scanning their riders' QR code.|
| Risk Level | high |
| Size | One day |