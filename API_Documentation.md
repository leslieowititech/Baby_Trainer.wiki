# API-Routes

**Goal**: _Choose a couple of API Routes to implement._

To make a REST API request you may combine a URL with an HTTP method `GET`, `POST`, `PUT`, or `DELETE`. Logged in users may only `POST`, `PUT`, `DELETE` owned Lists and Tasks, which are dynamically rendered AJAX requests. Any verification will be validated with session authentication.

## Routes to implement

| Resources |
| -------- |
| 1. [Home](https://github.com/leslieowititech/Baby_Trainer/wiki/API_Documentation#home) |
| 2. [Feed](https://github.com/leslieowititech/Baby_Trainer/wiki/API_Documentation#feed) |
| 3. [Sleep](https://github.com/leslieowititech/Baby_Trainer/wiki/API_Documentation#sleep) |
| 4. [Diaper](https://github.com/leslieowititech/Baby_Trainer/wiki/API_Documentation#diaper) |
| 5. [Users](https://github.com/leslieowititech/Baby_Trainer/wiki/API_Documentation#users) |
| 6. [Charts](https://github.com/leslieowititech/Baby_Trainer/wiki/API_Documentation#charts) |
| 7. [Babies](https://github.com/leslieowititech/Baby_Trainer/wiki/API_Documentation#babies) |

## Home
A user can `GET` the splash page:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/` | `GET` | gets the splash page |

## Feed          
A logged-in user can `GET` any Feeds available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/feeds` | `GET` | request all feeds records |
| `/api/feeds/:baby_id/` | `GET` | request all feeds owned by a specific baby|
| `/api/feeds/:baby_id/:id` | `GET` | request a single feed by the id number |

A logged-in user can `POST`, `PUT`, or `DELETE` only Feeds owned by the same user:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/feeds/` | `POST` | create a new feed |
| `/api/feeds/:baby_id/:id` | `PUT` | edit the feed with the id |
| `/api/feeds/:baby_id/:id` | `DELETE` | delete the feed with the id |

## Charts          
A logged-in user can `GET` any Chart data available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/charts` | `GET` | request all chart records |
| `/api/charts/:feed_id/` | `GET` | request all feed chart data owned by a specific baby|
| `/api/charts/:sleep_id/` | `GET` | request all sleep chart data owned by a specific baby|
| `/api/charts/:diaper_id/` | `GET` | request all diaper chart data owned by a specific baby|


## Diaper          
A logged-in user can `GET` any Diaper data available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/diapers` | `GET` | request all diaper logs records |
| `/api/diapers/:baby_id/` | `GET` | request all diaper logs owned by a specific baby|
| `/api/diapers/:baby_id/:id` | `GET` | request a single diaper log by the id number |

A logged-in user can `POST`, `PUT`, or `DELETE` only diaper logs owned by the same user:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/diapers/` | `POST` | create a new feed |
| `/api/diapers/:baby_id/:id` | `PUT` | edit the diaper log with the id |
| `/api/diapers/:baby_id/:id` | `DELETE` | delete the diaper log with the id |

## Sleep          
A logged-in user can `GET` any Sleep data available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/sleep` | `GET` | request all sleep records |
| `/api/sleep/:baby_id/` | `GET` | request all sleep data owned by a specific baby|
| `/api/sleep/:baby_id/:id` | `GET` | request a single sleep record by the id number |

A logged-in user can `POST`, `PUT`, or `DELETE` only sleep records owned by the same user:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/sleep/` | `POST` | create a new sleep schedule |
| `/api/sleep/:baby_id/:id` | `PUT` | edit the sleep record with the id |
| `/api/sleep/:baby_id/:id` | `DELETE` | delete the sleep schedule with the id |


## Users
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/users` | `GET` | request all users |
| `/api/users/:id` | `GET` | request a specific user|

## Babies
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/babies` | `GET` | request all babies |
| `/api/babies/:id` | `GET` | request a specific baby|

A logged-in user can `POST`, `PUT`, or `DELETE` only Babies owned by the same user:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/babies/` | `POST` | create a new baby |
| `/api/babies/:id` | `PUT` | edit the baby with the id |
| `/api/babies/:id` | `DELETE` | delete the feed with the id |
