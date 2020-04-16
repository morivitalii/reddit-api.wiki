# Access rights by endpoints

#### GET /

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓       | ✓    | ✓     | ✓      | –         | –      | –      | –              |

#### POST /api/sign_up.json

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓       | ✕    | –     | –      | –         | –      | –      | –              |

#### POST /api/sign_in.json

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓       | ✕    | –     | –      | –         | –      | –      | –              |

## Exiles

#### GET /api/exiles.json

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓       | ✓    | ✓     | ✕      | –         | –      | –      | –              |

#### GET /api/exiles/:id.json

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓       | ✓    | ✓     | ✕      | –         | –      | –      | –              |

#### POST /api/exiles.json

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕       | ✕    | ✓     | ✕      | –         | –      | –      | –              |

#### DELETE /api/exiles/:id.json

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕       | ✕    | ✓     | ✕      | –         | –      | –      | –              |

## Community mod queues

#### GET /api/communities/:community_id/mod_queues/new/posts.json

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕       | ✕    | ✓     | ✕      | ✓         | –      | –      | –              |

#### GET /api/communities/:community_id/mod_queues/new/comments.json

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕       | ✕    | ✓     | ✕      | ✓         | –      | –      | –              |

#### GET /api/communities/:community_id/mod_queues/reports/posts.json

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕       | ✕    | ✓     | ✕      | ✓         | –      | –      | –              |

#### GET /api/communities/:community_id/mod_queues/reports/comments.json

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕       | ✕    | ✓     | ✕      | ✓         | –      | –      | –              |