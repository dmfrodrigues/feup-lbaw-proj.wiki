# EAP: Architecture Specification and Prototype

product vision


## A7: High-level architecture. Privileges. Web resources specification

The architecture of the web application to develop is documented indicating the catalogue of resources and the properties of each resource, including references to the graphical interfaces, and the format of JSON responses.

This specification adheres to the OpenAPI standard using YAML.


### 1. Overview

|      |      |
| ---- | ---- |
| **M01: Authentication and Individual Profile** | Web resources associated with authenticated and user profile, including the following features: sign-up; sign-in; logout; view and edit profile information. |
| **M02: Auction** | Web resources associated with auctions, including the following features: view auction; create auction; edit auction; delete auction; list and search auctions. |
| **M03: Bids, Comments & Favourites** | Web resources associated with the interaction of users with auctions through bids, comments and favourites lists, including the following features: add bid; add comment; list comments for an auction; add and remove auction to "Favourites". |
| **M04: User and Auction Administration** | Web resources associted with user administration including the following features: delete comment; ban user from auction; remove buyer and/or seller permissions from user; ban user from website; deactivate auction; give mod permissions to user. |
| **M05: Static Pages** | Web resources associted with static content including the following pages: About; Terms of Service; Error Page; Banned User Notice. |


### 2. Permissions

The following table presents the several permission levels used for access conditions management.

|      |      |      |
| ---- | ---- | ---- |
| **PUB** | Public | Non Authenticated Users |
| **USR** | User   | Authenticated Users |
| **BUY** | Buyer  | User with Buyer Permissions |
| **INV** | Invited Buyer | User with Buyer Permissions for a Private Auction |
| **SLR** | Seller | User with Seller Permissions |
| **OWN** | Owner  | Owner of the content (e.g. own profile, own auction) |
| **MOD** | Moderator | Moderator of the content (e.g. auction) |
| **ADM** | Administrator | Administrator of website. |
| **BAN** | Banned | User banned from website |

### 3. OpenAPI Specification

This section includes the complete API specification in OpenAPI (YAML).

Additionally, the OpenAPI YAML file is in the group's repository.

You can also find Swagger generated documentation (for easy navigation) in the following link: [Swagger Docummentation](https://app.swaggerhub.com/apis-docs/leonormsousa/TokyoDriftAuctionHouse/1.0)


## A8: Vertical prototype

The Vertical prototype has the main goal of serving as a first contact with the remaining technologies to be used in the project, allowing for a general architectural validation.

### 1. Implemented Features

#### 1.1 Implemented User Stories

The following user stories were implemented in the prototype:

| ID   | Name | Priority | Description |
| ---- | ---- |   ----   |    ----     |
| US01 | See Home | high | As a *Person*, I want to access the Home page, so that I can see a brief presentation of the website. |
| US05 | Public auction info | high | As a Person, I want to see the public information of an auction so that I can see if it interests me, and sign in/sign-up to participate. |
| US07 | See public profiles | low | As a *Person*, I want to see a public profile so that I can check who’s on the platform. |
| US11 | Sign-up | high | As a *Visitor*, I want to register into the system, so that I can authenticate into the system. |
| US12 | Sign-in | high | As a *Visitor*, I want to authenticate into the system, so that I can participate in auctions. |
| US21 | Profile | high | As a *User*, I want to view and edit my profile, so that I can keep it updated. |
| US22 | Others' profiles | high | As a *User*, I want to see the available data on another user so that I can better profile other people during auctions. |
| US23 | Comment | high | As a *User*, I want to comment on a given auction, so that I can better engage with the seller/buyers in a long time frame. |
| US24 | Logout | high | As a *User*, I want to logout, so that I can leave the system in a safe way. |

#### 1.2 Implemented Web Resources

**M01: Authentication and Individual Profile**

| Web Resource Reference | URL |
| ----  | ---- |
| R101: Login Action        | POST /login       |
| R102: Logout Action       | POST /logout      |
| R103: Sign up Form        | /signup           |
| R104: Sign up Action      | POST /signup      |
| R105: View User Profile   | /users/{id}       |
| R106: Edit Profile Action | PUT /users/{id}   |

**M02: Auction**

| Web Resource Reference | URL |
| ----  | ---- |
| R202: View Auction            | /auctions/{id} |
| R205: View Create Auction Form| /auctions/new  |

**M03: Bids, Comments & Favourites**

| Web Resource Reference | URL |
| ----  | ---- |
| R302: Add Comment to Auction Action   | POST /auctions/{id}/comments |

**M04: User and Auction Administration**
| Web Resource Reference | URL |
| ----  | ---- |
| R402: Remove Comment Action | DELETE /auctions/{id}/comments/{comment_id} |

### 2. Prototype

The prototype is available at ------- TODO -------

User Credentials:
- Email: user@example.com
- Password: 1234

The code is available at https://git.fe.up.pt/lbaw/lbaw2021/lbaw2174/-/tree/master

## Revision history
Changes made to the first submission:

1. ...

GROUP2174, 22/04/2021

Diogo Miguel Ferreira Rodrigues, up201806429@fe.up.pt (Editor)

João António Cardoso Vieira e Basto de Sousa, up201806613@fe.up.pt

Leonor Martins de Sousa, up201705377@fe.up.pt

Rafael Soares Ribeiro, up201806330@fe.up.pt