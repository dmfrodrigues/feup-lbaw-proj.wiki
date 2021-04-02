# ER: Requirements Specification Component

## A1: Tokyo Drift Auction House
In this project, we will develop an information system with a web interface to support an online car auction house.

This platform meets the existing demand of vehicle sellers/buyers, being a practical solution for sellers to get their product to more customers and buyers to have a wider range of options.

In general terms, in this auction house, it will be possible to create, sign in and edit account details, to auction any type of vehicle in public or private auctions, to filter and bid on existing auctions, and interact among users (via auction-specific comment section).

Authenticated users can administer their accounts and mark their favorite auctions as well as interact with each other via the comment section of auctions.

The auctions displayed to the users can be filtered based on several search options such as brand, year, category (e.g., antique, budget, sports), horsepower, and condition (Mint, Clean, Average, Rough), among others.

The auction system automatically manages the biddings deadlines, optionally preventing last-second bids by setting a timer between bids of the same user, and determining the winning bid when the auction has ended. Alternatively, the auction can be stopped manually by any of the administrators/moderators, who can also ban users and delete content if needed.

There are 4 main profiles, with different permission levels: visitor, authenticated, moderator, and administrator.
- A visitor (non authenticated user) is only allowed access to public information, such as public auctions.
- An authenticated user comprises the 2 sides of an auction: buyer and seller. In general, this rank accumulates the visitor permissions with the possibility to see user profiles, create auctions (seller sub-rank), and participate in public auctions, as well as private auctions to which the user has been invited (buyer sub-rank).
- A moderator can delete comments and ban users to keep interactions within the Terms of Service.
- An administrator combines the previous roles’ permissions with the ability to access, modify and delete all information stored by the information system.


# A2: Actors and User stories

This artifact contains the specification of the actors and their user stories, serving as agile documentation of project requirements.


## Actors

Actors are represented in Figure 1 and described in Table 1.

<img height="400" src="uploads/132f80434eab3297a5c86d486ea9a61b/actors.svg">

**Figure 1.** Actors

| Identifier | Description | Examples |
| -------- | -------- | -------- |
| Person | Generic “person” that has access to public information. | n/a |
| Visitor | Non authenticated “person” that can register and/or sign in. | n/a |
| User | An authenticated user that has an account that they can administer; has personal data, namely username, name, email, profile picture (optional), and address (optional). | dmfr |
| Buyer | Authenticated user that can participate in auctions as a buyer (i.e., can bid, comment, and chat). | dmfr |
| Seller | Authenticated user that can create an auction (pays fee). | ClassicDrifters |
| Owner | Seller that is an owner of an item being auctioned and that can configure or cancel an auction they created. | ClassicDrifters |
| AuctionMod | Authenticated user that is responsible for some of the system contents. Can moderate a public or private auction they were assigned to. | mrJones |
| GlobalMod | Authenticated user that is responsible for part of the system contents. Can moderate all public and private auctions. | mrJames |
| Admin | Authenticated user that is responsible for managing users, auctions, comments, and website contents. | admin |
| AuthAPI | External Authentication API that can be used for sign-up, sign-in, and logout. | Google |
| MapsAPI | External API for map visualization. | Google |

**Table 1.** Actors’ description


## User Stories

### Person

| ID   | Name     | Priority | Description |
|------|----------|----------|-------------|
| US01 | See Home | high     | As a *Person*, I want to access the Home page, so that I can see a brief presentation of the website. |
| US02 | See About | high | As a *Person*, I want to access the About page so that I can see a longer presentation of the website. |
| US03 | See Contacts | high | As a *Person*, I want to access the Contacts page, so that I can ask a question about the website or report a technical issue. |
| US04 | See ToS | high | As a *Person*, I want to access the Terms of Service (ToS) so that I am fully aware of the rules I must obey to use this website. |
| US05 | Public auction info | high | As a *Person*, I want to see the public information of an auction so that I can see if it interests me, and sign in/sign-up to participate. |
| US06 | Search | high | As a *Person*, I want to search the website using a particular feature/set of features so that I can find what I want to buy. |
| US07 | See public profiles | low | As a *Person*, I want to see a public profile so that I can check who’s on the platform. |
| US08 | Search by location | low | As a *Person*, I want to see the cars that match a search query on the map around me, so that I can see which auctions are closer to me. |

**Table 2.** Person’s user stories

### Visitor

| ID | Name | Priority | Description |
|----|------|----------|-------------|
| US11 | Sign-up | high | As a *Visitor*, I want to register into the system, so that I can authenticate into the system. |
| US12 | Sign-in | high | As a *Visitor*, I want to authenticate into the system, so that I can participate in auctions. |
| US13 | Sign-up using API | low | As a *Visitor*, I want to register into the system using my Google account, so that I can authenticate into the system. |
| US14 | Sign-in using API | low | As a *Visitor*, I want to authenticate into the system using my Google account, so that I can participate in auctions. |

**Table 3.** Visitor user stories

### User

| ID | Name | Priority | Description |
| -------- | -------- | -------- | -------- |
| US21 | Profile | high | As a *User*, I want to view and edit my profile, so that I can keep it updated. |
| US22 | Others' profiles | high | As a *User*, I want to see the available data on another user so that I can better profile other people during auctions.
| US23 | Comment | high | As a *User*, I want to comment on a given auction, so that I can better engage with the seller/buyers in a long time frame.
| US24 | Logout | high | As a *User*, I want to logout, so that I can leave the system in a safe way.
| US25 | Favorite | high | As a *User*, I want to add auctions to my favorites list, so that I can easily find them.
| US26 | Become seller | medium | As a *User*, I want to become a seller, by paying a monthly fee, so that I can create new auctions.
| US27 | Privacy of Profile | low | As a *User*, I want to make my profile private or public, so that I can control who sees my information.
| US28 | Chat | low | As a *User*, I want to chat in real-time with other people at an auction so that I can better engage with the seller/buyers.

**Table 4.** User’s user stories

### Buyer

| ID   | Name | Priority | Description |
|------|------|----------|-------------|
| US31 | Bid  | high     | As a *Buyer*, I want to bid on an item, so that I can try to acquire it. |

**Table 5.** Buyer’s user stories

### Seller

| ID   | Name | Priority | Description |
|------|------|----------|-------------|
| US41 | Create auction | high | As a *Seller*, I want to create a new auction, so that I can sell an item I own. |

**Table 6.** Seller’s user stories

### Owner

| ID | Name | Priority | Description |
| -- | ---- | -------- | ----------- |
| US51 | Edit auction | high | As an *Owner*, I want to edit an auction I own, so that I can add more information on request from buyers. |
| US52 | Delete auction | high | As an *Owner*, I want to delete an auction I own, so that I can cancel the sale. |

**Table 7.** Owner’s user stories

### AuctionMod

| ID   | Name | Priority | Description |
|------|------|----------|-------------|
| US61 | Delete comment | high | As an *AuctionMod*, I want to delete a comment from an auction I moderate, so that auctions are free of comments going against ToS. |
| US62 | Ban user from auction | high | As an *AuctionMod*, I want to ban a user from joining an auction I moderate, so that I can keep an auction free of trolls on chat or comments. |
| US63 | Deactivate auction | medium | As an *AuctionMod*, I want to deactivate an ongoing auction, so that I can stop the sale from happening, in the event of seller mistake, item damage, or any other reasonable cause. |

**Table 8.** Auction moderator’s user stories

### GlobalMod

| ID | Name | Priority | Description |
| -- | ---- | -------- | ----------- |
| US71 | Delete any comment | high | As a *GlobalMod*, I want to delete any comment so that auctions are free of comments going against ToS. |
| US72 | Ban user from any auction | high | As a *GlobalMod*, I want to ban any user from joining an auction, so that I can keep an auction free of trolls on chat or comments. |
| US73 | Ban user from website | high | As a *GlobalMod*, I want to ban a user from using the website for a certain amount of time (possibly a long time), so that I can keep the website free of habitual trolls.|

**Table 9.** Global moderator’s user stories

### Admin

| ID | Name | Priority | Description |
|----|------|----------|-------------|
|US81| Create Account | high | As an *Admin*, I want to create a user account for someone else.|
|US82| Delete Account | high | As an *Admin*, I want to delete a user account.|
|US83| Change Account Type | high | As an *Admin*, I want to change any account type.|
|US84| Change Pages | medium | As an *Admin*, I want to change the website’s contents so I can keep them updated.|
|US85| Accept Seller | low | As an *Admin*, I want to accept a user’s request to become a seller.|

**Table 10.** Admin’s user stories

## Supplementary requirements

### Business rules

| ID | Name | Description |
| -- | ---- | ----------- |
| BR01 | No Spam | Anti-spam techniques should be employed to avoid auction spam, comment spam, or chat spam.|
| BR02| Owner is Mod | An auction owner is automatically suggested as a moderator for that auction, except if he/she explicitly opts out.|
| BR03| Ownership | Owner cannot bid in own auctions.|
| BR04| Owner Deletion| When an Owner account is deleted, all its auctions are deleted, including ongoing auctions, that are immediately stopped.|
|BR05| User Deletion | When a User is deleted, his/her profile data is deleted, but the comments are maintained.|
| BR06| Auction Creation Date | An auction opening date must be after its creation date.|
| BR07| Auction Closing Date | An auction closing date must be at least 1 hour after the auction’s opening date.|
| BR08| Delete Auction| An auction can only be deleted by its owner or an admin if it still hasn’t started or if no bids have been made yet.|

**Table 11.** Business rules


### Technical requirements

| ID | Name | Description |
| -- | ---- | ----------- |
| TR01| Security| The system shall protect information from unauthorized access through the use of an authentication and verification system.|
| TR02 | Robustness | The system must be prepared to handle and continue operating when runtime errors occur.| 
| TR03 | Ethics | The system must respect the ethical principles in software development (for example, the password must be stored encrypted to ensure that only the owner knows it).|
| TR04 | Usability | The system should be simple and easy to use.|

**Table 12.** Technical Requirements


### Restrictions

| ID | Name | Description |
| -- | ---- | ----------- |
| C01| Deadline| The system should be ready by the end of June. |
| C02| Database| At the database level, PostgreSQL must be used. |
| C03| Server  | PHP as a programming language on the server, Laravel as the server framework, and NGINX as the webserver. |
| C04| Environment | Docker as a virtualization environment. |
| C05| Version Control| Git for software versioning. |
| C06| Client  | HTML, CSS, JavaScript as client languages. |

**Table 13.** Restrictions

## A3: User Interface Prototype
This user interface prototype has the following goals:
1. Identify and describe user requirements, and raise new ones;
2. Not only preview but also test the user interface of the product to be developed;
3. Enable quick and continuous design changes of the user interface.

This artifact includes three parts:
1. Overview of the interface elements and common features to all pages;
2. Overview of the information architecture from the viewpoint of the users (sitemap);
3. Identification/description of the interactions with the system. 

The user interface was implemented using the [Bootstrap](https://getbootstrap.com/) framework (together with HTML, Javascript, and CSS).

### 1. Interface and common features

![image](uploads/78357209d8681e7ff774f829bef98873/image.png)
**Figure 1.** Interfaces guidelines

1. Logo and name
2. Navbar
3. Page Content
4. Footer

In this figure some characteristics common to all pages are highlighted:

- Using Bootstrap's responsive elements we built the interfaces in a bottom-up manner that suits various screen sizes, from 19" desktops to 4" smartphones.
- We used a red and dark grey color scheme throughout the whole website, to emphasize clickable elements.
- The common links to the various pages maintain their position to make the user experience consistent, e.g. the navbar links and logo.

### 2. Sitemap

![image](uploads/617d095cea308d848c698c849f5dcefd/image.png)
**Figure 2.** [InVision Sitemap](https://projects.invisionapp.com/freehand/document/S4YgX8OXH)

### 3. Wireflows

![image](uploads/83a42526ba846cc6093aadc6c4e445b0/image.png)
**Figure 3.** [InVision Wireflows](https://projects.invisionapp.com/freehand/document/S4YgX8OXH)

### 4. Interfaces
Screenshots, structured in subsections, including a reference, a description, and a URL to the working version.

| Index |
| ----- |
| [UI01: Home page](#ui01-home-page) |
| [UI02: Profile page](#ui02-profile-page) |
| [UI03: Search page](#ui03-search-page) |
| [UI04: Auction page](#ui04-auction-page) |
| [UI05: New auction page](#ui05-new-auction-page) |
| [UI06: Moderator page](#ui06-moderator-page) |
| [UI07: Login (overlay)](#ui07-login-overlay) |
| [UI08: Signup page](#ui08-signup-page) |
| [UI09: About page](#ui09-about-page) |
| [UI10: Terms of Service page](#ui10-terms-of-service-page) |
| [UI11: Banned User Notice page](#ui11-banned-user-notice-page) |
| [UI12: Error page](#ui12-error-page)|

### UI01: Home page

Main website page where you can start discovering auctions.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/84c27b9d1b6dfe4c80659140cb95a627/image.png) | ![image](uploads/9ade75c7b9f8b80e9513bcaa9de6221a/image.png) |

**Figure 4.** [Home page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/homepage.php)

### UI02: Profile page

A registered user's page. Contains their purchase and sale history, currently active postings, auctions where the user is participating, and also the privileges they possess. It is also where users can edit their current information.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/f300419f84f9e03339a482e26472f6a8/image.png) | ![image](uploads/180e30877c59f7d9ac6e9bc71a016da0/image.png) |

**Figure 5.** [Profile page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/profile.php)

### UI03: Search page

A page where users can apply filters and search for a specific auction, be it horsepower or category.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/6e65e6f18df455083ff4c7f48e196bf5/image.png) | ![image](uploads/80550bc93bbb3ce01ade5184d7333a43/image.png) |

**Figure 6.** [Search page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/search.php)

### UI04: Auction page

A specific auction page. Contains all the information about the car, as well as the bid information and a comment section.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/7d0ffe30fee65f143a5068eeee62d955/image.png) | ![image](uploads/3d7ccc630adc422485a70da86906a75a/image.png) |

**Figure 7.** [Auction page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/auction.php)

### UI05: New auction page

The page where a user can create a new auction by introducing all the needed details.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/db45be626002dbd865296af5334578c0/image.png) | ![image](uploads/fffee64189a7cec75fa04cd493b8c27f/image.png) |

**Figure 8.** [New auction page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/create_auction.php)

### UI06: Moderator page

The page where moderators can consult all the auctions they have privileges over. It is also the page where admins can manage user's roles on the site.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/c444344a42c7ffd8f3fc3e9e22c723b5/image.png) | ![image](uploads/83cce3440d5f6f653358d83b73ec3f41/image.png) |

**Figure 9.** [Moderator page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/mod.php)

### UI07: Login (overlay)

The page where you can authenticate yourself into the system.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/b5a09aefb7e97cc850a50203a0e40946/image.png) | ![image](uploads/75551d502c2337c259c6a36d83df5ca3/image.png) |

**Figure 10.** [Login (overlay shows when pressing the text)](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/homepage.php)

### UI08: Signup page

The page where you can register yourself as a new user.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/123ba0f2e4146a4ee502164d06f777d3/image.png) | ![image](uploads/1b238787552c01ef552d8c0743a64be9/image.png) |

**Figure 11.** [Signup page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/sign-up.php)

### UI09: About page

The page where you can find a bit more about the website corporation, as well as contact information.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/c57ab10934cf40ac2a34ae19a9c388f5/image.png) | ![image](uploads/a7a07b7864167df29b69afbb273fd38a/image.png) |

**Figure 12.** [About page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/about.php)

### UI10: Terms of Service page

The page where all terms of use are listed, for all types of users.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/53be9a7bd5eef31bbf7fd43d2135be63/image.png) | ![image](uploads/a7c591e270353ee2473d942a38d66697/image.png) |

**Figure 13.** [Terms of Service page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/tos.php)

### UI11: Banned User Notice page

The page users are met with when they have been banned from the site.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/dc2d423258d3574c704acc252b4d4f46/image.png) | ![image](uploads/9bf3dd5e2d0ea5a8f56fa24d22061f4a/image.png) |

**Figure 14.** [Banned User Notice page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/banned.php)

### UI12: Error page

The page showed when something is not found.

| Desktop | Mobile |
| :-----: | :----: |
| ![image](uploads/35189a09666825b83d6597cfc23d57df/image.png) | ![image](uploads/c9103a7371600a4615bb9564cd7cbdf2/image.png) |

**Figure 15.** [Error page](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/404.php)

## A4: Conceptual Data Model

### 1. Class diagram

![TokyoDriftAuction_LBAW](uploads/779b7e3fcdbf0c97a753e0864c49419b/TokyoDriftAuction_LBAW.png)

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
| R14 | ban(<ins>id</ins>, user → user **NN**, createdBy → admin **NN**, createdOn **NN** **DF** Now, start **NN** **DF** Now, end **NN** **CK** end > start, reason **NN**, banType **CK** banType **IN** BanType, auction → auction **CK** (banType = 'AuctionBan' ⇔ auction ≠ **NULL**)) |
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
    createdBy integer REFERENCES "admin"(id) NOT NULL,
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

João António Cardoso Vieira e Basto de Sousa, up201806613@fe.up.pt (Editor)

Leonor Martins de Sousa, up201705377@fe.up.pt

Rafael Soares Ribeiro, up201806330@fe.up.pt