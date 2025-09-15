In ERDDAP-CMS there are two types of account:

1. Admin
2. User

## Admin
Admin accounts can:

- Activate user accounts
- Modify users email and password
- Transform users into admins
- Give datasets access to users
- Delete users
- Create, modify and delete all datasets of all users
- See datasets XML configuration

At first startup a default `admin` user is created with the following credentials:
- username: `admin`
- password: `admin`

## User
User accounts can:

- Change their username, affiliation and password
- Create, modify, delete their datasets

# Authentication

ERDDAP-CMS provides two authetication systems:

- [DB-based authentication](https://github.com/ISP-CNR/erddap-cms/wiki/DB%E2%80%90based-authentication)
- [OAuth 2.0 authentication](https://github.com/ISP-CNR/erddap-cms/wiki/OAuth-2.0-Authentication)
