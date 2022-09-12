# Design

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

# Things to do

## Users

- Create user
- Get user's detail. ie: name, point, tier, rewards...

## Points

- PointEarningWorker: create point record
- PointExpiredWorker: reset point to zero every year

## Loyalty

Point to tier

    < 1_000:            standard
    >= 1_000 & < 5_000: gold
    >= 5_000:           premium

## Transactions

Workflow:

Create transaction => create point (async) => update user's tier (async)

## Reward

At the beginning of every month, let's call RewardWorker which will

- Give Free Coffee reward        if user.point >= 100
- Give Free Coffee reward        if user.dob == current month
- Give 5% Cash Rebate reward     if user.transactions.where(created_at: beginning_of_month..end_of_month).where('amount >= ?', 100) >= 10
- Give Free Movie Tickets reward if user.transactions.where(created_at: beginning_of_tx..beginning_of_tx_plus_60_days).sum(:amount) > = 1000
