# EBD: Database Specification Component

## A4: Conceptual Data Model

### 1. Class diagram

The Conceptual Domain Model contains the identification and description of the entities of the domain and the relationships between them in an UML class diagram.

The diagram of Figure 1 presents the main organisational entities, the relationships between them, attributes and their domains, and the multiplicity of relationships for Tokyo Drift Auction House. 

![TokyoDriftAuction_LBAW](uploads/779b7e3fcdbf0c97a753e0864c49419b/TokyoDriftAuction_LBAW.png)

Figure 1: UML conceptual data model

The "diagrams.net" tool was used.

## A5: Relational Schema, validation and schema refinement

This artifact contains the Relational Schema obtained by mapping from the Conceptual Data Model. The Relational Schema includes the relation schema, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.

### 1. Relational Schema

Relation schemas are specified in the compact notation: 

| Relation reference | Relation Compact Notation                                    |
|--------------------|--------------------------------------------------------------|
| R01 | user(<ins>id</ins>, firstName **NN**, lastName **NN**, email **NN** **UK**, username **NN** **UK**, password **NN**, location, about, registeredOn **NN** **DF** Now)  |
| R02 | global_mod(<ins>id</ins> → user)                        |
| R03 | admin(<ins>id</ins> → user)                            |
| R04 | seller(<ins>id</ins> → user)                           |
| R05 | vehicle(<ins>id</ins>, owner → seller **NN**, brand **NN**, model **NN**, condition **NN** **CK** condition **IN** Condition, manufactureYear **NN** **CK** manufactureYear > 1800, horsepower **NN** **CK** horsepower > 0) |
| R06 | auction(<ins>id</ins>, name **NN**, vehicle → vehicle **NN**, startingBid **NN** **CK** startingBid ≥ 0, creationTime **NN** **DF** Now **CK** creationTime ≤ CURRENT_TIMESTAMP, startingTime **NN** **DF** Now **CK** startingTime ≥ CURRENT_TIMESTAMP, endingTime **NN** **CK** endingTime > startingTime, auctionType **CK** auctionType **IN** AuctionType **DF** 'Public') |
| R07 | auction_mod(<ins>auction</ins> → auction **NN**, <ins>user</ins> → user **NN**) |
| R08 | image(<ins>id</ins>, path **NN**)                            |
| R09 | profile_image(<ins>user</ins> → user **NN**, image → image **NN**) |
| R10 | vehicle_image(<ins>vehicle</ins> → vehicle **NN**, <ins>image</ins> → image **NN**, order **NN**) |
| R11 | auction_guest(<ins>user</ins> → User, <ins>auction</ins> → auction) |
| R12 | favorite_auction(<ins>user</ins> → user, <ins>auction</ins> → auction) |
| R13 | auction_comment(<ins>id</ins>, user → user **NN**, auction → auction **NN**, time **NN** **DF** Now, content **NN**) |
| R14 | ban(<ins>id</ins>, user → user **NN**, createdBy → user **NN**, createdOn **NN** **DF** Now, start **NN** **DF** Now, end **NN** **CK** end > start, reason **NN**, banType **CK** banType **IN** BanType, auction → auction **CK** (banType = 'AuctionBan' ⇔ auction ≠ **NULL**)) |
| R15 | bidding(<ins>id</ins>, user → user **NN**, auction → auction **NN**, amount **NN** **CK** amout > 0, createdOn **NN** **DF** Now) |

### 2. Domains

Specification of additional domains:

| Domain Name | Domain Specification                                   |
|-------------|--------------------------------------------------------|
| NowTimeStamp   | TIMESTAMP DEFAULT CURRENT_TIMESTAMP                   |
| Condition   | ENUM ('Mint', 'Clean', 'Average', 'Rough')             |
| AuctionType | ENUM ('Public', 'Private')                             |
| BanType     | ENUM ('BuyerBan', 'SellerBan', 'AllBan', 'AuctionBan') |

### 3. Schema validation

| **Table R01** (user) | |
|----------------------|-|
| **Keys:** { id }, { email }, { username } | |
| **Functional Dependencies** | |
| FD101 | { id } → { firstName, lastName, email, username, password, location, about, registeredOn } |
| FD102 | { email } → { id, firstName, lastName, username, password, location, about, registeredOn } |
| FD103 | { username } → { id, firstName, lastName, email, password, location, about, registeredOn } |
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
| FD201 | { id } → { owner, brand, model, condition, manufactureYear, horsepower } |
| **NORMAL FORM** | BCNF |

| **Table R06** (auction) | |
|----------------------|-|
| **Keys:** { id } | |
| **Functional Dependencies** | |
| FD301 | { id } → { name, vehicle, startingBid, startingTime, endingTime, auctionType } |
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

| **Table R09** (profile_image) | |
|----------------------|-|
| **Keys:** { user_id } | |
| **Functional Dependencies** | |
| FD901 | { user_id } → { image } |
| **NORMAL FORM** | BCNF |

| **Table R10** (vehicle_image) | |
|----------------------|-|
| **Keys:** { vehicle, image } | |
| **Functional Dependencies** | |
| FD1001 | { vehicle, image } → { order } |
| **NORMAL FORM** | BCNF |

| **Table R11** (auction_guest) | |
|----------------------|-|
| **Keys:** { user_id, auction_id } | |
| **NORMAL FORM** | BCNF |

| **Table R12** (favourite_auction) | |
|----------------------|-|
| **Keys:** { user_id, auction_id } | |
| **NORMAL FORM** | BCNF |

| **Table R13** (auction_comment) | |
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

| **Table R15** (bidding) | |
|----------------------|-|
| **Keys:** { id } | |
| **Functional Dependencies** | |
| FD1401 | { id } → {  user_id, auction_id, amount, createdOn } |
| **NORMAL FORM** | BCNF |

All relations are in the Boyce–Codd Normal Form (BCNF), because for every one of its dependencies X → Y, at least one of the following conditions hold:

*X → Y is a trivial functional dependency (Y ⊆ X),
X is a superkey for schema R.*

Thus, the relational schema is also in the BCNF and therefore there is no need for it to be refined using normalisation. 

### 4. SQL Code

```sql=
DROP DOMAIN IF EXISTS nowtimestamp CASCADE;
DROP TABLE IF EXISTS "user" CASCADE;
DROP TABLE IF EXISTS "global_mod" CASCADE;
DROP TABLE IF EXISTS "admin" CASCADE;
DROP TABLE IF EXISTS "seller" CASCADE;
DROP TABLE IF EXISTS "vehicle" CASCADE;
DROP TABLE IF EXISTS "auction" CASCADE;
DROP TABLE IF EXISTS "auction_mod" CASCADE;
DROP TABLE IF EXISTS "image" CASCADE;
DROP TABLE IF EXISTS "profile_image" CASCADE;
DROP TABLE IF EXISTS "vehicle_image" CASCADE;
DROP TABLE IF EXISTS "auction_guest" CASCADE;
DROP TABLE IF EXISTS "favourite_auction" CASCADE;
DROP TABLE IF EXISTS "auction_comment" CASCADE;
DROP TABLE IF EXISTS "ban" CASCADE;
DROP TABLE IF EXISTS "bidding" CASCADE;

CREATE DOMAIN nowtimestamp AS timestamp without time zone DEFAULT CURRENT_TIMESTAMP NOT NULL;

CREATE TABLE "user" (
    id SERIAL PRIMARY KEY,
    firstName text NOT NULL,
    lastName text NOT NULL,
    email text NOT NULL UNIQUE,
    username text NOT NULL UNIQUE,
    password text NOT NULL,
    location text,
    about text,
    registeredOn nowtimestamp
);

CREATE TABLE "global_mod" (
    id integer PRIMARY KEY REFERENCES "user"(id) ON DELETE CASCADE
);

CREATE TABLE "admin" (
    id integer PRIMARY KEY REFERENCES "user"(id) ON DELETE CASCADE
);

CREATE TABLE "seller" (
    id integer PRIMARY KEY REFERENCES "user"(id) ON DELETE CASCADE
);

CREATE TABLE "vehicle" (
    id SERIAL PRIMARY KEY,
    owner integer REFERENCES "seller"(id) NOT NULL,
    brand text NOT NULL,
    model text NOT NULL,
    condition text NOT NULL DEFAULT 'Mint' CHECK (condition IN ('Mint', 'Clean', 'Average', 'Rough')),
    manufactureYear integer NOT NULL CHECK (manufactureYear > 1800),
    horsepower integer NOT NULL CHECK (horsepower > 0)
);

CREATE TABLE "auction" (
    id SERIAL PRIMARY KEY,
    auction_name text NOT NULL,
    vehicle integer REFERENCES "vehicle"(id) NOT NULL,
    startingBid integer NOT NULL CHECK (startingBid > 0),
    creationTime nowtimestamp,
    startingTime nowtimestamp CHECK (startingTime >= CURRENT_TIMESTAMP), 
    endingTime timestamp NOT NULL CHECK (endingTime >= startingTime),
    auctionType text NOT NULL DEFAULT 'Public' CHECK (auctionType IN ('Public', 'Private'))
);

CREATE TABLE "auction_mod" (
	user_id integer REFERENCES "user"(id) ON DELETE CASCADE,
    auction_id integer REFERENCES "auction"(id),
	PRIMARY KEY(user_id, auction_id)
);

CREATE TABLE "image" (
    id SERIAL PRIMARY KEY,
    path text NOT NULL
);

CREATE TABLE "profile_image" (
    user_id integer PRIMARY KEY REFERENCES "user"(id) NOT NULL,
    image integer REFERENCES image(id) ON DELETE CASCADE NOT NULL
);

CREATE TABLE "vehicle_image" (
    vehicle integer REFERENCES "vehicle"(id) NOT NULL,
    image integer REFERENCES "image"(id) ON DELETE CASCADE NOT NULL,
    sequence_number integer,
	PRIMARY KEY(vehicle, image)
);

CREATE TABLE "auction_guest" (
    user_id integer REFERENCES "user"(id),
    auction_id integer REFERENCES "auction"(id),
	PRIMARY KEY(user_id, auction_id)
);

CREATE TABLE "favourite_auction" (
    user_id integer REFERENCES "user"(id),
    auction_id integer REFERENCES "auction"(id),
	PRIMARY KEY(user_id, auction_id)
);

CREATE TABLE "auction_comment" (
    id SERIAL PRIMARY KEY,
    user_id integer REFERENCES "user"(id) NOT NULL,
    auction_id integer REFERENCES "auction"(id) NOT NULL,
    createdOn nowtimestamp,
    content text NOT NULL
);

CREATE TABLE "ban" (
    id SERIAL PRIMARY KEY,
    user_id integer REFERENCES "user"(id) NOT NULL,
    createdBy integer REFERENCES "user"(id) NOT NULL,
    createdOn nowtimestamp,
    startTime nowtimestamp,
    endTime timestamp NOT NULL,
    reason text NOT NULL,
    banType text NOT NULL CHECK (banType IN ('BuyerBan', 'SellerBan', 'AllBan', 'AuctionBan')),
    auction_id integer REFERENCES "auction"(id)
    CONSTRAINT auction_id CHECK ((banType <> 'AuctionBan') OR (banType = 'AuctionBan' AND auction_id IS NOT NULL))
);

CREATE TABLE "bidding" (
    id SERIAL PRIMARY KEY,
    user_id integer REFERENCES "user"(id) NOT NULL,
    auction_id integer REFERENCES "auction"(id) NOT NULL,
    amount integer NOT NULL CHECK (amount > 0),
    createdOn nowtimestamp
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