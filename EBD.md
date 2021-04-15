# EBD: Database Specification Component

## A4: Conceptual Data Model

### 1. Class diagram

The Conceptual Domain Model contains the identification and description of the entities of the domain and the relationships between them in an UML class diagram.

The diagram of Figure 1 presents the main organisational entities, the relationships between them, attributes and their domains, and the multiplicity of relationships for Tokyo Drift Auction House. 

![uml](img/uml.svg)

Figure 1: UML conceptual data model

The "diagrams.net" tool was used.

## A5: Relational Schema, validation and schema refinement

This artifact contains the Relational Schema obtained by mapping from the Conceptual Data Model. The Relational Schema includes the relation schema, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.

### 1. Relational Schema

Relation schemas are specified in the compact notation: 

| Relation reference | Relation Compact Notation                                    |
|--------------------|--------------------------------------------------------------|
| R01 | user(<ins>id</ins>, firstName **NN**, lastName **NN**, email EMAIL_T **NN** **UK**, username **NN** **UK**, password **NN**, location, about, registeredOn PASTTIMESTAMP, profileImage → image)  |
| R02 | global_mod(<ins>id</ins> → user)                        |
| R03 | admin(<ins>id</ins> → user)                            |
| R04 | seller(<ins>id</ins> → user)                           |
| R05 | vehicle(<ins>id</ins>, owner → user **NN**, brand **NN**, model **NN**, condition CONDITION_T **NN**, year **NN** **CK** year ≤ year(now), horsepower **NN** **CK** horsepower ≥ 0, description) |
| R06 | auction(<ins>id</ins>, auction_name **NN**, vehicle_id → vehicle **NN**, startingBid EUROCENTS **CK** startingBid ≥ 0, creationTime PASTTIMESTAMP, startingTime **CK** startingTime ≥ creationTime, endingTime **NN** **CK** endingTime ≥ startingTime + 1hour, auctionType AUCTIONTYPE_T **NN** **DF** 'Public') |
| R07 | auction_mod(<ins>auction_id</ins> → auction, <ins>user_id</ins> → user) |
| R08 | image(<ins>id</ins>, path **NN**)                            |
| R09 | invoice(<ins>id</ins>, user_id → user **NN**, createdOn PASTTIMESTAMP, vatNumber VATNUMBER_T, value EUROCENTS **CK** value ≥ 0, description **NN**) |
| R10 | vehicle_image(<ins>vehicle_id</ins> → vehicle, <ins>image_id</ins> → image, sequence_number **NN** **CK** sequence_number ≥ 0) **UK**(vehicle, sequence_number) |
| R11 | auction_guest(<ins>user_id</ins> → User, <ins>auction_id</ins> → auction) |
| R12 | favorite_auction(<ins>user_id</ins> → user, <ins>auction_id</ins> → auction) |
| R13 | comment(<ins>id</ins>, user_id → user **NN**, auction → auction **NN**, time NowTimeStamp **CK** time ≤ now, content **NN**) |
| R14 | ban(<ins>id</ins>, user_id → user **NN**, createdBy → user **NN**, createdOn PASTTIMESTAMP, startTime FUTURETIMESTAMP **CK** startTime ≥ createdOn, endTime FUTURETIMESTAMP **CK** end > start, reason **NN**, banType BANTYPE_T **NN**, auction_id → auction)  **CK** (banType = 'AuctionBan' ⇔ auction_id ≠ **NULL**) |
| R15 | bid(<ins>id</ins>, user_id → user **NN**, auction_id → auction **NN**, amount EUROCENTS **CK** amount > 0, createdOn PASTTIMESTAMP) **CK** user ≠ auction.vehicle.user |

### 2. Domains

Specification of additional domains:

| Domain Name     | Domain Specification                                                           |
|-----------------|--------------------------------------------------------------------------------|
| PASTTIMESTAMP   | TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK(VALUE <= CURRENT_TIMESTAMP) |
| FUTURETIMESTAMP | TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK(VALUE >= CURRENT_TIMESTAMP) |
| EUROCENTS       | INTEGER NOT NULL                                                               |
| EMAIL_T         | TEXT CHECK(VALUE LIKE '_%@_%.__%')                                             |
| CONDITION_T     | ENUM ('Mint', 'Clean', 'Average', 'Rough')                                     |
| AUCTIONTYPE_T   | ENUM ('Public', 'Private')                                                     |
| BANTYPE_T       | ENUM ('BuyerBan', 'SellerBan', 'AllBan', 'AuctionBan')                         |

### 3. Schema validation

| **Table R01** (user) | |
|----------------------|-|
| **Keys:** { id }, { email }, { username } | |
| **Functional Dependencies** | |
| FD101 | { id } → { firstName, lastName, email, username, password, location, about, registeredOn, profileImage } |
| FD102 | { email } → { id, firstName, lastName, username, password, location, about, registeredOn, profileImage } |
| FD103 | { username } → { id, firstName, lastName, email, password, location, about, registeredOn, profileImage } |
| **NORMAL FORM** | BCNF |

| **Table R02** (global_mod) | |
|----------------------|-|
| **Keys:** { id } | |
| **NORMAL FORM** | BCNF |

| **Table R03** (admin) | |
|----------------------|-|
| **Keys:** { id } | |
| **NORMAL FORM** | BCNF |

| **Table R04** (seller) | |
|----------------------|-|
| **Keys:** { id } | |
| **NORMAL FORM** | BCNF |

| **Table R05** (vehicle) | |
|----------------------|-|
| **Keys:** { id } | |
| **Functional Dependencies** | |
| FD201 | { id } → { owner, brand, model, condition, year, horsepower, description } |
| **NORMAL FORM** | BCNF |

| **Table R06** (auction) | |
|----------------------|-|
| **Keys:** { id } | |
| **Functional Dependencies** | |
| FD301 | { id } → { name, vehicle_id, startingBid, startingTime, endingTime, auctionType } |
| **NORMAL FORM** | BCNF |

| **Table R07** (auction_mod) | |
|----------------------|-|
| **Keys:** { auction_id, user_id } | |
| **NORMAL FORM** | BCNF |

| **Table R08** (image) | |
|----------------------|-|
| **Keys:** { id } | |
| **Functional Dependencies** | |
| FD801 | { id } → { path } |
| **NORMAL FORM** | BCNF |

| **Table R09** (invoice) | |
|----------------------|-|
| **Keys:** { id } | |
| **Functional Dependencies** | |
| FD901 | { id } → { user_id, createdOn, vatNumber, value, description } |
| **NORMAL FORM** | BCNF |

| **Table R10** (vehicle_image) | |
|----------------------|-|
| **Keys:** { vehicle_id, image_id }, { vehicle_id, sequence_number } | |
| **Functional Dependencies** | |
| FD1001 | { vehicle_id, image_id } → { sequence_number } |
| FD1002 | { vehicle_id, sequence_number } → { image_id } |
| **NORMAL FORM** | BCNF |

| **Table R11** (auction_guest) | |
|----------------------|-|
| **Keys:** { user_id, auction_id } | |
| **NORMAL FORM** | BCNF |

| **Table R12** (favourite_auction) | |
|----------------------|-|
| **Keys:** { user_id, auction_id } | |
| **NORMAL FORM** | BCNF |

| **Table R13** (comment) | |
|----------------------|-|
| **Keys:** { id } | |
| **Functional Dependencies** | |
| FD1301 | { id } → { user_id, auction_id, time, content } |
| **NORMAL FORM** | BCNF |

| **Table R14** (ban) | |
|----------------------|-|
| **Keys:** { id } | |
| **Functional Dependencies** | |
| FD1401 | { id } → {  user_id, createdBy, createdOn, start, end, reason, banType, auction_id } |
| **NORMAL FORM** | BCNF |

| **Table R15** (bid) | |
|----------------------|-|
| **Keys:** { id } | |
| **Functional Dependencies** | |
| FD1401 | { id } → {  user_id, auction_id, amount, time } |
| **NORMAL FORM** | BCNF |

All relations are in the Boyce–Codd Normal Form (BCNF), because for every one of its dependencies X → Y, at least one of the following conditions hold:

*X → Y is a trivial functional dependency (Y ⊆ X),  
X is a superkey for schema R.*

Thus, the relational schema is also in the BCNF and therefore there is no need for it to be refined using normalisation. 

### 4. SQL Code

```sql
DROP DOMAIN IF EXISTS PASTTIMESTAMP     CASCADE;
DROP DOMAIN IF EXISTS FUTURETIMESTAMP   CASCADE;
DROP DOMAIN IF EXISTS EUROCENTS         CASCADE;
DROP DOMAIN IF EXISTS EMAIL_T           CASCADE;
DROP DOMAIN IF EXISTS VATNUMBER_T       CASCADE;
DROP TYPE   IF EXISTS CONDITION_T       CASCADE;
DROP TYPE   IF EXISTS AUCTIONTYPE_T     CASCADE;
DROP TYPE   IF EXISTS BANTYPE_T         CASCADE;

DROP TABLE IF EXISTS "user"                 CASCADE;
DROP TABLE IF EXISTS "global_mod"           CASCADE;
DROP TABLE IF EXISTS "admin"                CASCADE;
DROP TABLE IF EXISTS "seller"               CASCADE;
DROP TABLE IF EXISTS "vehicle"              CASCADE;
DROP TABLE IF EXISTS "auction"              CASCADE;
DROP TABLE IF EXISTS "auction_mod"          CASCADE;
DROP TABLE IF EXISTS "image"                CASCADE;
DROP TABLE IF EXISTS "invoice"              CASCADE;
DROP TABLE IF EXISTS "vehicle_image"        CASCADE;
DROP TABLE IF EXISTS "auction_guest"        CASCADE;
DROP TABLE IF EXISTS "favourite_auction"    CASCADE;
DROP TABLE IF EXISTS "comment"              CASCADE;
DROP TABLE IF EXISTS "ban"                  CASCADE;
DROP TABLE IF EXISTS "bid"                  CASCADE;

CREATE DOMAIN   PASTTIMESTAMP   AS TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK(VALUE <= CURRENT_TIMESTAMP);
CREATE DOMAIN   FUTURETIMESTAMP AS TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP;
CREATE DOMAIN   EUROCENTS       AS INTEGER      NOT NULL;
CREATE DOMAIN   EMAIL_T         AS TEXT         CHECK(VALUE LIKE '_%@_%.__%');
CREATE DOMAIN   VATNUMBER_T     AS CHAR(16);
CREATE TYPE     CONDITION_T     AS ENUM ('Mint', 'Clean', 'Average', 'Rough');
CREATE TYPE     AUCTIONTYPE_T   AS ENUM ('Public', 'Private');
CREATE TYPE     BANTYPE_T       AS ENUM ('BuyerBan', 'SellerBan', 'AllBan', 'AuctionBan');

CREATE TABLE "image" (
    id      SERIAL  PRIMARY KEY,
    path    TEXT    NOT NULL
);

CREATE TABLE "user" (
    id              SERIAL          PRIMARY KEY,
    firstName       TEXT            NOT NULL,
    lastName        TEXT            NOT NULL,
    email           EMAIL_T         NOT NULL UNIQUE,
    username        TEXT            NOT NULL UNIQUE,
    password        TEXT            NOT NULL,
    location        TEXT            ,
    about           TEXT            ,
    registeredOn    PASTTIMESTAMP   ,
    profileImage    INTEGER         REFERENCES "image"(id)
);

CREATE TABLE "global_mod" (
    id INTEGER PRIMARY KEY REFERENCES "user"(id) ON DELETE CASCADE
);

CREATE TABLE "admin" (
    id INTEGER PRIMARY KEY REFERENCES "user"(id) ON DELETE CASCADE
);

CREATE TABLE "seller" (
    id INTEGER PRIMARY KEY REFERENCES "user"(id) ON DELETE CASCADE
);

CREATE TABLE "vehicle" (
    id          SERIAL      PRIMARY KEY,
    owner       INTEGER     REFERENCES "user"(id) NOT NULL,
    brand       TEXT        NOT NULL,
    model       TEXT        NOT NULL,
    condition   CONDITION_T NOT NULL DEFAULT 'Mint',
    year        INTEGER     NOT NULL CHECK(year <= date_part('year', CURRENT_TIMESTAMP)),
    horsepower  INTEGER     NOT NULL CHECK(horsepower >= 0),
    description TEXT
);

CREATE TABLE "auction" (
    id              SERIAL          PRIMARY KEY,
    auction_name    TEXT            NOT NULL,
    vehicle_id      INTEGER         NOT NULL REFERENCES "vehicle"(id),
    startingBid     EUROCENTS       CHECK (startingBid >= 0),
    creationTime    PASTTIMESTAMP   ,
    startingTime    TIMESTAMP       NOT NULL CHECK (startingTime >= creationTime),
    endingTime      TIMESTAMP       NOT NULL CHECK (endingTime >= startingTime + INTERVAL '1 hour'),
    auctionType     AUCTIONTYPE_T   NOT NULL DEFAULT 'Public'
);

CREATE TABLE "auction_mod" (
	user_id     INTEGER     REFERENCES "user"(id) ON DELETE CASCADE,
    auction_id  INTEGER     REFERENCES "auction"(id),
	PRIMARY KEY(user_id, auction_id)
);

CREATE TABLE "invoice" (
    id          SERIAL          PRIMARY KEY,
    user_id     INTEGER         NOT NULL REFERENCES "user"(id),
    createdOn   PASTTIMESTAMP   ,
    vatNumber   VATNUMBER_T     ,
    value       EUROCENTS       CHECK(value >= 0),
    description TEXT            NOT NULL
);

CREATE TABLE "vehicle_image" (
    vehicle_id      INTEGER     NOT NULL REFERENCES "vehicle"(id),
    image_id        INTEGER     NOT NULL REFERENCES "image"(id) ON DELETE CASCADE,
    sequence_number INTEGER     NOT NULL CHECK(sequence_number >= 0),
	PRIMARY KEY(vehicle_id, image_id),
    UNIQUE(vehicle_id, sequence_number)
);

CREATE TABLE "auction_guest" (
    user_id     INTEGER     REFERENCES "user"(id),
    auction_id  INTEGER     REFERENCES "auction"(id),
	PRIMARY KEY(user_id, auction_id)
);

CREATE TABLE "favourite_auction" (
    user_id     INTEGER     REFERENCES "user"(id),
    auction_id  INTEGER     REFERENCES "auction"(id),
	PRIMARY KEY(user_id, auction_id)
);

CREATE TABLE "comment" (
    id          SERIAL          PRIMARY KEY,
    user_id     INTEGER         NOT NULL REFERENCES "user"(id),
    auction_id  INTEGER         NOT NULL REFERENCES "auction"(id),
    createdOn   PASTTIMESTAMP   ,
    content     TEXT            NOT NULL
);

CREATE TABLE "ban" (
    id          SERIAL          PRIMARY KEY,
    user_id     INTEGER         NOT NULL REFERENCES "user"(id),
    createdBy   INTEGER         NOT NULL REFERENCES "user"(id),
    createdOn   PASTTIMESTAMP   ,
    startTime   FUTURETIMESTAMP CHECK(startTime >= createdOn),
    endTime     FUTURETIMESTAMP CHECK(endTime > startTime),
    reason      TEXT            NOT NULL,
    banType     BANTYPE_T       NOT NULL,
    auction_id  INTEGER         REFERENCES "auction"(id)
    CONSTRAINT auction_id CHECK ((banType != 'AuctionBan') OR (banType = 'AuctionBan' AND auction_id IS NOT NULL))
);

CREATE TABLE "bid" (
    id          SERIAL          PRIMARY KEY,
    user_id     INTEGER         REFERENCES "user"(id) NOT NULL,
    auction_id  INTEGER         REFERENCES "auction"(id) NOT NULL,
    amount      EUROCENTS       CHECK (amount > 0),
    createdOn   PASTTIMESTAMP
);
```


## Revision history
Changes made to the first submission:

1. ...

GROUP2174, 18/03/2021

Diogo Miguel Ferreira Rodrigues, up201806429@fe.up.pt

João António Cardoso Vieira e Basto de Sousa, up201806613@fe.up.pt

Leonor Martins de Sousa, up201705377@fe.up.pt

Rafael Soares Ribeiro, up201806330@fe.up.pt