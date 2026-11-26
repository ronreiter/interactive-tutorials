Tutorial
--------

Four repair cases each have two versions. How do you get four comparisons out of eight rows? A self-join lets you put each case beside its other version. You give one table two aliases and match the columns that must stay the same.

Suppose a table records a modeled repair balance for each city, number of approved labor hours, and hourly reimbursement limit. A shop bills four hours in every scenario. You want to compare the driver's balance with a $150 hourly limit and a $175 limit. If you match by city alone, the three-hour case can pair with a four-hour case. That comparison changes two things at once.

Here is a quick check to run against the starter table. Predict the count before you run it.

    SELECT COUNT(*)
    FROM repair_scenarios AS lower_limit
    JOIN repair_scenarios AS higher_limit
      ON higher_limit.city = lower_limit.city
    WHERE lower_limit.hourly_limit = 150
      AND higher_limit.hourly_limit = 175;

It returns eight pairs. Each city has two rows at each limit, so a match on city alone makes four pairs per city. Only two of those pairs hold approved hours constant. Add that condition to the join to get one pair for each city and hour count.

Exercise
--------

Use a self-join to show how much the driver's balance falls when the hourly limit rises from $150 to $175. Return the city, the approved hours, and the balance at $150 minus the balance at $175, in cents. Keep rows where the change is zero. Sort by city and then by approved hours.

Each case has $600 of approved parts and a $100 deductible. The model values each approved hour at the lower of the shop rate and the hourly limit. Austin's modeled shop rate is $148.45, so raising the limit above $150 has no effect there. The eight balances are modeled examples from the [Repair Bill Lab scenario data and model](https://autowarranty.autos/research/repair-bill-lab).

Tutorial Code
-------------

    CREATE TABLE repair_scenarios (
        city TEXT,
        approved_hours INTEGER,
        hourly_limit INTEGER,
        balance_cents INTEGER,
        PRIMARY KEY (city, approved_hours, hourly_limit)
    );

    INSERT INTO repair_scenarios VALUES
        ('Atlanta', 3, 150, 26404), ('Atlanta', 3, 175, 25351),
        ('Atlanta', 4, 150, 11404), ('Atlanta', 4, 175, 10000),
        ('Austin',  3, 150, 24845), ('Austin',  3, 175, 24845),
        ('Austin',  4, 150, 10000), ('Austin',  4, 175, 10000);

    -- Write your SELECT here.

Expected Output
---------------
Atlanta|3|1053
Atlanta|4|1404
Austin|3|0
Austin|4|0

Solution
--------

    CREATE TABLE repair_scenarios (
        city TEXT,
        approved_hours INTEGER,
        hourly_limit INTEGER,
        balance_cents INTEGER,
        PRIMARY KEY (city, approved_hours, hourly_limit)
    );

    INSERT INTO repair_scenarios VALUES
        ('Atlanta', 3, 150, 26404), ('Atlanta', 3, 175, 25351),
        ('Atlanta', 4, 150, 11404), ('Atlanta', 4, 175, 10000),
        ('Austin',  3, 150, 24845), ('Austin',  3, 175, 24845),
        ('Austin',  4, 150, 10000), ('Austin',  4, 175, 10000);

    SELECT lower_limit.city,
           lower_limit.approved_hours,
           lower_limit.balance_cents - higher_limit.balance_cents AS reduction_cents
    FROM repair_scenarios AS lower_limit
    JOIN repair_scenarios AS higher_limit
      ON higher_limit.city = lower_limit.city
     AND higher_limit.approved_hours = lower_limit.approved_hours
    WHERE lower_limit.hourly_limit = 150
      AND higher_limit.hourly_limit = 175
    ORDER BY lower_limit.city, lower_limit.approved_hours;
