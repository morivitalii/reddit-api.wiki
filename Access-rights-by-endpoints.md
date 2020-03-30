# Access rights by endpoints

## GET /

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓       | ✓    | ✓     | ✓      | –         | –      | –      | –              |

## POST /api/sign_up

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓       | ✕    | –     | –      | –         | –      | –      | –              |

## POST /api/sign_in

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓       | ✕    | –     | –      | –         | –      | –      | –              |

## GET /api/communities/:community_id/mod_queues/new/posts

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕       | ✕    | ✓     | ✕      | ✓         | –      | –      | –              |

## GET /api/communities/:community_id/mod_queues/new/comments

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕       | ✕    | ✓     | ✕      | ✓         | –      | –      | –              |

## GET /api/communities/:community_id/mod_queues/reports/posts

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕       | ✕    | ✓     | ✕      | ✓         | –      | –      | –              |

## GET /api/communities/:community_id/mod_queues/reports/comments

| Visitor | User | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:-------:|:----:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕       | ✕    | ✓     | ✕      | ✓         | –      | –      | –              |