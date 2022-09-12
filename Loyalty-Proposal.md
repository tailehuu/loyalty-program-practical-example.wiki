## Schema

**users**

| attribute  | type     | required | note                                             |
|------------|----------|----------|--------------------------------------------------|
| id         | integer  | YES      |
| name       | string   | YES      |
| dob        | string   |          |
| point      | integer  |          | Default is `0`                                   |
| tier       | string   |          | standard, gold or premium. Default is `standard` |
| currency   | string   | YES      | USD, EUR, SGD. Default is `USD`                  |
| created_at | datetime | YES      |
| updated_at | datetime | YES      |

**transactions**

| attribute        | type     | required | note                           |
|------------------|----------|----------|--------------------------------|
| id               | integer  | YES      |
| user_id          | integer  | YES      |
| amount           | decimal  | YES      |
| currency         | string   | YES      |
| transaction_type | string   | YES      |
| status           | string   | YES      | pending, processing, processed |
| note             | text     |          |
| created_at       | datetime | YES      |
| updated_at       | datetime | YES      |

**points**

This table is intent to save user's point history

| attribute  | type     | required | note                             |
|------------|----------|----------|----------------------------------|
| id         | integer  | YES      |
| user_id    | integer  | YES      |
| point      | integer  | YES      |
| note       | text     | YES      | earn 10 points for spending $100 | 
| created_at | datetime | YES      |
| updated_at | datetime | YES      |

**rewards**

| attribute  | type     | required |
|------------|----------|----------|
| id         | integer  | YES      |
| name       | string   | YES      |
| created_at | datetime | YES      |
| updated_at | datetime | YES      |

**user_rewards**

| attribute  | type     | required | note               |
|------------|----------|----------|--------------------|
| id         | integer  | YES      |
| user_id    | integer  | YES      |
| reward_id  | integer  | YES      |
| status     | string   | YES      | pending, completed |
| created_at | datetime | YES      |
| updated_at | datetime | YES      |

## Diagram

TBD
