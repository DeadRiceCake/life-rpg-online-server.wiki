# user
| column name       | data type     | Constraints | default value     | description                             |
| ----------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                | varchar(36)   | PK          | uuid()            | pk 컬럼                                  |
| join_by           | varchar(10)   | NOT NULL    |                   | 회원가입 경로(로컬, 구글 등...)           |
| sns_key           | varchar(255)  |             |                   | 외부 회원가입시 인증 키                   |
| status            | varchar(10)   | NOT NULL    | 'NORMAL'          | 상태값(일반, 탈퇴, 휴면 등...)            |
| last_logged_in_at | TIMESTAMP     |             | CURRENT_TIMESTAMP | 마지막 접속 일자                          |
| created_at        | TIMESTAMP     |             | CURRENT_TIMESTAMP | 생성일                                   |
| deleted_at        | TIMESTAMP     |             | CURRENT_TIMESTAMP | 탈퇴일                                   |

# hero
# shop
# item
# equipment
# hero_equipment
# inventory
# dungeon
# monster
# daily_todo
# weekly_todo
# monthly_todo
# todo_history
# battle_history
# dungeon_clear_history