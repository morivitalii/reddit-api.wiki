# Access rights by endpoints

## GET /

| Signed out | Signed in | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:----------:|:---------:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓          | ✓         | ✓     | ✓      | –         | –      | –      | –              |

## POST /api/sign_up

| Signed out | Signed in | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:----------:|:---------:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓          | ✕         | ✕     | ✕      | –         | –      | –      | –              |

## POST /api/sign_in

| Signed out | Signed in | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:----------:|:---------:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✓          | ✕         | ✓     | ✕      | ✓         | ✕      | ✕      | –              |

## GET /api/communities/:community_id/mod_queues/new/comments

| Signed out | Signed in | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:----------:|:---------:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕          | ✕         | ✓     | ✕      | ✓         | ✕      | ✕      | –              |

## GET /api/communities/:community_id/mod_queues/reports/comments

| Signed out | Signed in | Admin | Exiled | Moderator | Muted  | Banned | Author / Owner |
|:----------:|:---------:|:-----:|:------:|:---------:|:------:|:------:|:--------------:|
| ✕          | ✕         | ✓     | ✕      | ✓         | ✕      | ✕      | –              |