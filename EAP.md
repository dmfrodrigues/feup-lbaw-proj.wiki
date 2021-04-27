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

You can also find Swagger generated documentation (for easy navigation) in the following link: [Swagger Docummentation](https://app.swaggerhub.com/apis-docs/leonormsousa/TokyoDriftAuctionHouse/1.0-oas3)


## Revision history
Changes made to the first submission:

1. ...

GROUP2174, 22/04/2021

Diogo Miguel Ferreira Rodrigues, up201806429@fe.up.pt (Editor)

João António Cardoso Vieira e Basto de Sousa, up201806613@fe.up.pt

Leonor Martins de Sousa, up201705377@fe.up.pt

Rafael Soares Ribeiro, up201806330@fe.up.pt