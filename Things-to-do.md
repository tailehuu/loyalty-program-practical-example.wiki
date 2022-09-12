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
