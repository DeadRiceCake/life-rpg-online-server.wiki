# user
| column name       | data type     | Constraints | default value     | description                             |
| ----------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| join_by           | varchar(10)   | NOT NULL    |                   | 회원가입 경로(로컬, 구글 등...)           |
| email             | varchar(40)   | NOT NULL    |                   | 이메일                                   |
| sns_key           | varchar(255)  |             |                   | 외부 회원가입시 인증 키                   |
| password          | varchar(255)  |             | NULL              | (로컬 로그인의 경우) 비밀번호             |
| role              | varchar(10)   | NOT NULL    | USER              | 권한 종류                                |
| status            | varchar(10)   | NOT NULL    | 'NORMAL'          | 상태값(일반, 탈퇴, 휴면 등...)            |
| last_logged_in_at | TIMESTAMP     |             | CURRENT_TIMESTAMP | 마지막 접속 일자                         |
| created_at        | TIMESTAMP     |             | CURRENT_TIMESTAMP | 생성일                                   |
| updated_at        | TIMESTAMP     |             | CURRENT_TIMESTAMP | 마지막 수정일                            |

# hero
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| user_id                      | varchar(36)   | FK          |                   | fk 컬럼 (user)                          |
| nickname                     | varchar(20)   | NOT NULL    |                   | 캐릭터 닉네임                            |
| job                          | varchar(20)   | NOT NULL    | 'citizen'         | 직업(클래스)                             |
| level                        | int(11)       | NOT NULL    | 1                 | 레벨                                    |
| exp                          | int(11)       | NOT NULL    | 0                 | 경험치                                   |
| max_exp                      | int(11)       | NOT NULL    | 100               | 최대 경험치                              |
| max_hp                       | int(11)       | NOT NULL    | 100               | 최대 hp                                 |
| current_hp                   | int(11)       | NOT NULL    | 100               | 현재 hp                                 |
| max_mp                       | int(11)       | NOT NULL    | 100               | 최대 mp                                 |
| current_mp                   | int(11)       | NOT NULL    | 100               | 현재 mp                                 |
| strength                     | int(11)       | NOT NULL    | 10                | 힘                                      |
| intelligence                 | int(11)       | NOT NULL    | 10                | 지능                                    |
| dexterity                    | int(11)       | NOT NULL    | 10                | 민첩                                    |
| dodge                        | int(11)       | NOT NULL    | 0                 | 회피율                                  |
| critical                     | int(11)       | NOT NULL    | 0                 | 치명율                                  |
| physical_attack              | int(11)       | NOT NULL    | 10                | 물리공격력                               |
| magical_attack               | int(11)       | NOT NULL    | 10                | 마법공격력                               |
| physical_defence             | int(11)       | NOT NULL    | 0                 | 물리방어력                               |
| magical_defence              | int(11)       | NOT NULL    | 0                 | 마법방어력                               |
| fatigue                      | int(11)       | NOT NULL    | 0                 | 피로도                                  |
| max_daily_todo_reward        | int(11)       | NOT NULL    | 0                 | 일간 todo 보상 한도                      |
| received_daily_todo_reward   | int(11)       | NOT NULL    | 0                 | 일간 todo 보상 수령 횟수                 |
| max_weekly_todo_reward       | int(11)       | NOT NULL    | 0                 | 주간 todo 보상 한도                      |
| received_weekly_todo_reward  | int(11)       | NOT NULL    | 0                 | 주간 todo 보상 수령 횟수                 |
| gender                       | varchar(10)   | NOT NULL    |                   | 성별                                    |
| appearance_skin_id           | varchar(36)   | FK          |                   | fk 컬럼 (appearance) / 피부 id          |
| appearance_eye_id            | varchar(36)   | FK          |                   | fk 컬럼 (appearance) / 눈 id            |
| appearance_hair_id           | varchar(36)   | FK          |                   | fk 컬럼 (appearance) / 헤어 id          |
| appearance_beared_id         | varchar(36)   | FK          |                   | fk 컬럼 (appearance) / 수염 id          |
| equipment_helmet_id          | varchar(36)   | FK          |                   | fk 컬럼 (equipment) / 헬멧 id           |
| equipment_top_id             | varchar(36)   | FK          |                   | fk 컬럼 (equipment) / 갑옷 상의 id       |
| equipment_bottoms_id         | varchar(36)   | FK          |                   | fk 컬럼 (equipment) / 갑옷 하의 id       |
| equipment_shoulder_id        | varchar(36)   | FK          |                   | fk 컬럼 (equipment) / 갑옷 어깨 id       |
| equipment_cloak_id           | varchar(36)   | FK          |                   | fk 컬럼 (equipment) / 갑옷 망또 id       |
| equipment_weapon_right_id    | varchar(36)   | FK          |                   | fk 컬럼 (equipment) / 오른손 무기 id     |
| equipment_weapon_left_id     | varchar(36)   | FK          |                   | fk 컬럼 (equipment) / 왼손 무기 id       |
| created_at                   | TIMESTAMP     | NOT NULL    | now()             | 생성일                                  |
| updated_at                   | TIMESTAMP     | NOT NULL    | now()             | 마지막 수정일                            |

# shop
# item
# equipment
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| type                         | varchar(20)   | NOT NULL    |                   | 장비 타입(helmet, accessories 등...)     |
| name                         | varchar(30)   | NOT NULL    |                   | 장비 이름                                |
| rarity                       | varchar(20)   | NOT NULL    |                   | 장비 희귀도(rare, unique 등...)          |
| level_limit                  | int(11)       | NOT NULL    |                   | 장비 착용 레벨 제한                       |
| description                  | varchar(20)   | NOT NULL    |                   | 장비 설명                                |
| created_at                   | TIMESTAMP     | NOT NULL    | now()             | 생성일                                  |
| updated_at                   | TIMESTAMP     | NOT NULL    | now()             | 마지막 수정일                            |

# equipment_stat
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| equipment_id                 | varchar(36)   | FK          |                   | fk 컬럼 (equipment)                     |
| type                         | varchar(20)   | NOT NULL    |                   | 스탯 종류(strength, max_hp) 등...        |
| value                        | int(11)       | NOT NULL    |                   | 스탯 증감 값                             |
| created_at                   | TIMESTAMP     | NOT NULL    | now()             | 생성일                                  |
| updated_at                   | TIMESTAMP     | NOT NULL    | now()             | 마지막 수정일                            |

# hero_equipment
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| hero_id                      | varchar(36)   | FK          |                   | fk 컬럼 (hero)                          |
| equipment_id                 | varchar(36)   | FK          |                   | fk 컬럼 (equipment)                     |
| created_at                   | TIMESTAMP     | NOT NULL    | now()             | 생성일                                  |
| updated_at                   | TIMESTAMP     | NOT NULL    | now()             | 마지막 수정일                            |

# inventory_equipment
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| hero_id                      | varchar(36)   | FK          |                   | fk 컬럼 (hero)                          |
| equipment_id                 | varchar(36)   | FK          |                   | fk 컬럼 (equipment)                     |
| acquired_at                  | TIMESTAMP     |             | now()             | 획득 일시                                |
| updated_at                   | TIMESTAMP     | NOT NULL    | now()             | 마지막 수정일                            |

# inventory_item

# appearance
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| type                         | varchar(20)   | NOT NULL    |                   | 외형 타입(helmet, accessories 등...)     |
| name                         | varchar(30)   | NOT NULL    |                   | 외형 이름                                |
| description                  | varchar(20)   | NOT NULL    |                   | 장비 설명                                |
| created_at                   | TIMESTAMP     | NOT NULL    | now()             | 생성일                                  |
| updated_at                   | TIMESTAMP     | NOT NULL    | now()             | 마지막 수정일                            |

# hero_appearance
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| hero_id                      | varchar(36)   | FK          |                   | fk 컬럼 (hero)                          |
| appearance_id                | varchar(36)   | FK          |                   | fk 컬럼 (appearance)                    |
| created_at                   | TIMESTAMP     | NOT NULL    | now()             | 생성일                                  |
| updated_at                   | TIMESTAMP     | NOT NULL    | now()             | 마지막 수정일                            |

# dungeon

# monster

# daily_todo
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| hero_id                      | varchar(36)   | FK          |                   | fk 컬럼 (hero)                          |
| title                        | varchar(50)   | NOT NULL    |                   | TODO 제목                               |
| description                  | varchar(255)  |             | NULL              | TODO 설명                               |
| display order                | int(11)       | NOT NULL    |                   | 정렬 순서                                |
| is_done                      | tinyint(1)    | NOT NULL    | 0                 | 완료 여부                                |
| reward_stat                  | varchar(20)   | NOT NULL    |                   | 완료 시 증가시킬 스탯                     |

# weekly_todo
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| hero_id                      | varchar(36)   | FK          |                   | fk 컬럼 (hero)                          |
| title                        | varchar(50)   | NOT NULL    |                   | TODO 제목                               |
| description                  | varchar(255)  |             | NULL              | TODO 설명                               |
| display order                | int(11)       | NOT NULL    |                   | 정렬 순서                                |
| is_done                      | tinyint(1)    | NOT NULL    | 0                 | 완료 여부                                |
| days_to_repeat               | simpleArray   | NOT NULL    |                   | 매주 TODO를 수행해야할 요일들             |
| days_completed               | simpleArray   |             | NULL              | TODO를 완료한 요일들                      |
| reward_stat                  | varchar(20)   | NOT NULL    |                   | 완료 시 증가시킬 스탯                     |

# deadline_todo
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| hero_id                      | varchar(36)   | FK          |                   | fk 컬럼 (hero)                          |
| title                        | varchar(50)   | NOT NULL    |                   | TODO 제목                               |
| description                  | varchar(255)  |             | NULL              | TODO 설명                               |
| display order                | int(11)       | NOT NULL    |                   | 정렬 순서                                |
| is_done                      | tinyint(1)    | NOT NULL    | 0                 | 완료 여부                                |
| deadline                     | TIMESTAMP     | NOT NULL    |                   | 마감기한                                 |

# daily_todo_history
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| hero_id                      | varchar(36)   | FK          |                   | fk 컬럼 (hero)                          |
| title                        | varchar(50)   | NOT NULL    |                   | TODO 제목                               |
| description                  | varchar(255)  |             | NULL              | TODO 설명                               |
| reward_stat                  | varchar(20)   | NOT NULL    |                   | 완료 시 증가시킬 스탯                     |
| completed_at                 | TIMESTAMP     |             | now()             | 완료 일시                                |

# weekly_todo_history
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| hero_id                      | varchar(36)   | FK          |                   | fk 컬럼 (hero)                          |
| title                        | varchar(50)   | NOT NULL    |                   | TODO 제목                               |
| description                  | varchar(255)  |             | NULL              | TODO 설명                               |
| days_to_repeat               | simpleArray   | NOT NULL    |                   | 매주 TODO를 수행해야할 요일들             |
| reward_stat                  | varchar(20)   | NOT NULL    |                   | 완료 시 증가시킬 스탯                     |
| completed_at                 | TIMESTAMP     |             | now()             | 완료 일시                                |

# deadline_todo_history
| column name                  | data type     | Constraints | default value     | description                             |
| ---------------------------- | ------------- | ----------- | ----------------- | --------------------------------------- |
| id                           | varchar(36)   | PK          | uuid()            | pk 컬럼                                 |
| hero_id                      | varchar(36)   | FK          |                   | fk 컬럼 (hero)                          |
| title                        | varchar(50)   | NOT NULL    |                   | TODO 제목                               |
| description                  | varchar(255)  |             | NULL              | TODO 설명                               |
| deadline                     | TIMESTAMP     | NOT NULL    |                   | 마감 기한                                |
| completed_at                 | TIMESTAMP     |             | now()             | 완료 일시                                |

# battle_history
# dungeon_clear_history