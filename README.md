# Leet-Code-Preparation SQL and Python

### Combine 2 tables
select p.firstName, p.lastName, a.city, a.state from person p left join Address a on a.personid=p.personid
________________________________________________________________________________
### 181. Employees Earning More Than Their Managers
select e.name as Employee from Employee e join Employee m on e.managerid=m.id where m.salary<e.salary;
______________________________________________________________________________
### 1204. Last Person to Fit in the Bus
SELECT top 1 person_name
FROM ( SELECT  person_name, SUM(weight) OVER (ORDER BY turn) AS running_weight
  FROM Queue
) t
WHERE running_weight <= 1000
ORDER BY running_weight DESC
_____________________________________________________________________________
### 1045. Customers Who Bought All Products
SELECT customer_id FROM Customer GROUP BY customer_id
HAVING COUNT(DISTINCT product_key) =  (SELECT COUNT(*) FROM Product);
______________________________________________________________________________
### 1251. Average Selling Price
SELECT 
    p.product_id,
    ROUND(
        ISNULL(
            SUM(p.price * u.units) * 1.0 
            / NULLIF(SUM(u.units), 0),
        0),
    2) AS average_price
FROM Prices p
LEFT JOIN UnitsSold u
    ON p.product_id = u.product_id
    AND u.purchase_date BETWEEN p.start_date AND p.end_date
GROUP BY p.product_id;

_____________________________________________________________________________
### 1731. The Number of Employees Which Report to Each Employee
select e.employee_id, e.name,count(f.reports_to) as reports_count,floor(avg(f.age+0.5)) as average_age from employees e join employees f on e.employee_id=f.reports_to  
group by e.employee_id, e.name order by e.employee_id
______________________________________________________________________________________
### 3793. Find Users with High Token Usage
SELECT 
    p.user_id,
    COUNT(*) AS prompt_count,
    ROUND(AVG(CAST(tokens AS DECIMAL(10,2))), 2) AS avg_tokens
FROM prompts p
GROUP BY p.user_id
HAVING 
    COUNT(*) >= 3
    AND MAX(p.tokens) > AVG(p.tokens)
ORDER BY 
    avg_tokens DESC,
    user_id ASC;
___________________________________________________________________________________

### 511. Game Play Analysis I
select player_id, first_login  from(select player_id, event_date as first_login,
row_number() over (partition by player_id  order by event_date asc) as row_num
 from activity ) a
 where row_num=1
 _____________________________________________________________________________

 ### 1661. Average Time of Process per Machine

 select a.machine_id,round(avg(b.timestamp-a.timestamp),3) as processing_time
FROM Activity a
JOIN Activity b

    ON a.machine_id = b.machine_id
   AND a.process_id = b.process_id
   AND a.activity_type = 'start'
   AND b.activity_type = 'end'
GROUP BY a.machine_id;
_____________________________________________________________________________
### 1667 Fix Names in a Table
select user_id, 
 UPPER(LEFT(name, 1)) + LOWER(SUBSTRING(name, 2, LEN(name))) AS name
from users
order by user_id
____________________________________________________________________________
### 1633. Percentage of Users Attended a Contest

SELECT 
    r.contest_id,
    ROUND(COUNT(r.user_id) * 100.0 / 
          (SELECT COUNT(*) FROM Users), 2) AS percentage
FROM Register r
GROUP BY r.contest_id
ORDER BY percentage DESC, r.contest_id ASC
_____________________________________________________________________
### 3475. DNA Pattern Recognition
select sample_id , dna_sequence , species , 
CASE 
        WHEN dna_sequence LIKE 'ATG%' THEN 1 
        ELSE 0 
    END AS has_start, 
    CASE 
        WHEN dna_sequence LIKE '%TAA'
          OR dna_sequence LIKE '%TAG'
          OR dna_sequence LIKE '%TGA'
        THEN 1 
        ELSE 0 
    END AS has_stop,   
    CASE 
        WHEN dna_sequence LIKE '%ATAT%' THEN 1 
        ELSE 0 
    END AS has_atat, 
    CASE 
        WHEN dna_sequence LIKE '%GGG%' THEN 1 
        ELSE 0 
    END AS has_ggg
FROM Samples
ORDER BY sample_id;
_________________________________________________________________________________
### 177. Nth Highest Salary
CREATE FUNCTION getNthHighestSalary(@N INT) RETURNS INT AS
BEGIN
    RETURN (
        /* Write your T-SQL query statement below. */
        select max(salary)
        from(
select salary, dense_rank() over (order by salary desc) as dns from Employee
        ) d 
        where dns=@N
    );
END
________________________________________________________________________________
### 1873. Calculate Special Bonus
SELECT 
    employee_id,
    CASE 
        WHEN employee_id % 2 = 1 AND name NOT LIKE 'M%' 
        THEN salary
        ELSE 0
    END AS bonus
FROM Employees
ORDER BY employee_id;
____________________________________________________________________________________
### 196. Delete Duplicate Emails
DELETE p1
FROM Person p1
JOIN Person p2
  ON p1.email = p2.email
 AND p1.id > p2.id;
 _________________________________________________________________________________________
### 180. Consecutive Numbers
select distinct consecutivenums from(select num as consecutivenums,
lead(num,1) over (order by id asc) as lnum1,
lead(num,2) over (order by id asc) as lnum2
 from logs
) k where consecutivenums =lnum1
and consecutivenums =lnum2
_______________________________________________________________________________________
### 584. Find Customer Referee
select name from Customer where referee_id !=2 or referee_id is null
_______________________________________________________________________________
### 586. Customer Placing the Largest Number of Orders
SELECT top 1 customer_number
FROM Orders
GROUP BY customer_number
ORDER BY COUNT(*) DESC;
__________________________________________________________________________________________
### 607. Sales Person
SELECT s.name
FROM SalesPerson s
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders o
    JOIN Company c ON c.com_id = o.com_id
    WHERE o.sales_id = s.sales_id
      AND c.name = 'RED'
);
_________________________________________________________________________________________________
### 595. Big Countries
select name, population, area from World where
area>= 3000000
or population>= 25000000
_________________________________________________________________________________________________
### 175. Combine Two Tables
select p.firstName, p.lastName, a.city, a.state from person p left join Address a on a.personid=p.personid
__________________________________________________________________________________________________
### 596. Classes With at Least 5 Students
select class from courses
group by class
having count(class)>=5
__________________________________________________________________________________________________
### 577. Employee Bonus
select e.name, b.bonus  from Employee e left join bonus b
on e.empid=b.empid where b.bonus<1000
or b.bonus is null
_______________________________________________________________________________________________________
### 610. Triangle Judgement
select x,y,z,
    CASE
        WHEN x + y > z 
         AND x + z > y 
         AND y + z > x
        THEN 'Yes'
        ELSE 'No'
    END AS triangle
FROM Triangle;
_________________________________________________________________________________________________________
### 183. Customers Who Never Order
select c.name as Customers from Customers c left join Orders o on c.id=o.customerId where o.customerid is null
______________________________________________________________________________________________________________
### 197. Rising Temperature
select w.id from Weather w join weather e on e.id=e.id
where w.recorddate= DATEADD(day, 1, e.recordDate)
and w.temperature>e.temperature
______________________________________________________________________________________________________________
### 1075. Project Employees I
select p.project_id, round(avg(1.00*e.experience_years),2)  as average_years from project p join employee e on e.employee_id=p.employee_id
group by p.project_id
order by p.project_id
_______________________________________________________________________________________________________________
### 610. Triangle Judgement
select x,y,z,
    CASE
        WHEN x + y > z 
         AND x + z > y 
         AND y + z > x
        THEN 'Yes'
        ELSE 'No'
    END AS triangle
FROM Triangle;
_________________________________________________________________________________________________________________
### 1280. Students and Examinations
select s.student_id, s.student_name, su.subject_name,
 count(e.subject_name) as attended_exams from Students s 
 CROSS JOIN Subjects su
LEFT JOIN Examinations e
    ON e.student_id = s.student_id
    AND e.subject_name = su.subject_name
group by s.student_id, s.student_name, su.subject_name
order by student_id, subject_name
____________________________________________________________________________________________________________
### 1527. Patients With a Condition
select patient_id , patient_name , conditions from patients
where conditions like '% DIAB1%'
or conditions like 'DIAB1%'
_______________________________________________________________________________________________________________
### 2356. Number of Unique Subjects Taught by Each Teacher
select teacher_id,count(distinct subject_id)as cnt from teacher 
group by teacher_id
_______________________________________________________________________________________________________________
### 1327. List the Products Ordered in a Period
select p.product_name, SUM(o.unit) AS unit from products p
join orders o on o.product_id=p.product_id
where order_date>'2020-01-31' and order_date<'2020-03-01'
group by product_name having SUM(o.unit)>=100
______________________________________________________________________________________________________________
### 1693. Daily Leads and Partners
select date_id, make_name,count(distinct lead_id)  as unique_leads,count(distinct partner_id)   as unique_partners from dailysales group by date_id,make_name
________________________________________________________________________________________________
### 178. Rank Scores
select score, dense_rank() over(order by score desc) as rank from Scores
______________________________________________________________________________________________________
### 1393. Capital Gain/Loss
select stock_name,
sum(case when operation='Sell' then price
when operation='Buy' then -price
end)
as capital_gain_loss from stocks
group by stock_name
______________________________________________________________________________________________________
### 1907. Count Salary Categories
SELECT 
    'Low Salary' AS category,
    SUM(CASE WHEN income < 20000 THEN 1 ELSE 0 END) AS accounts_count
FROM Accounts
UNION ALL
SELECT 
    'Average Salary',
    SUM(CASE WHEN income BETWEEN 20000 AND 50000 THEN 1 ELSE 0 END)
FROM Accounts
UNION ALL
SELECT 
    'High Salary',
    SUM(CASE WHEN income > 50000 THEN 1 ELSE 0 END)
FROM Accounts;
__________________________________________________________________________________________
### 1158. Market Analysis I
select u.user_id as buyer_id,u.join_date, count(o.order_id) as orders_in_2019 from 
users u left join orders o on u.user_id = o.buyer_id 
 and o.order_date >= '2019-01-01'
   AND o.order_date < '2020-01-01'
GROUP BY u.user_id, u.join_date;
_________________________________________________________________________________________
### 184. Department Highest Salary
SELECT
    d.name AS Department,
    e.name AS Employee,
    e.salary AS Salary
FROM Employee e
JOIN Department d
  ON e.departmentId = d.id
JOIN (
    SELECT departmentId, MAX(salary) AS max_salary
    FROM Employee
    GROUP BY departmentId
) m
  ON e.departmentId = m.departmentId
 AND e.salary = m.max_salary;
______________________________________________________________________________________________
### 1164. Product Price at a Given Date
WITH ranked_prices AS (
    SELECT
        product_id,
        new_price,
        change_date,
        ROW_NUMBER() OVER (
            PARTITION BY product_id
            ORDER BY change_date DESC
        ) AS rn
    FROM Products
    WHERE change_date <= '2019-08-16'
)
SELECT
    p.product_id,
    COALESCE(r.new_price, 10) AS price
FROM (SELECT DISTINCT product_id FROM Products) p
LEFT JOIN ranked_prices r
    ON p.product_id = r.product_id
   AND r.rn = 1;
_____________________________________________________________________________________________
### 1978. Employees Whose Manager Left the Company
SELECT e.employee_id FROM Employees e
WHERE e.salary < 30000
  AND e.manager_id IS NOT NULL
  AND NOT EXISTS (
      SELECT 1
      FROM Employees m
      WHERE m.employee_id = e.manager_id
  )
ORDER BY e.employee_id;
_______________________________________________________________________________________________
### 1407. Top Travellers
select u.name, COALESCE(SUM(r.distance), 0) AS travelled_distance
 from users u left join 
rides r on r.user_id= u.id 
group by u.name , u.id
order by travelled_distance desc, u.name asc
__________________________________________________________________________________________________________________
### 3436. Find Valid Emails
SELECT user_id, email
FROM Users
WHERE email REGEXP '^[A-Za-z0-9_]+@[A-Za-z]+\\.com$'
ORDER BY user_id;
___________________________________________________________________________________________________________________
### 1517. Find Users With Valid E-Mails
SELECT user_id, name, mail FROM Users
WHERE RIGHT(mail, 13) COLLATE Latin1_General_CS_AS like '@leetcode.com'
AND LEFT(mail, 1) LIKE '[a-zA-Z]'
AND LEFT(mail, LEN(mail) - 13) NOT LIKE '%[^a-zA-Z0-9_.-]%';
___________________________________________________________________________________________________________________
### 3465. Find Products with Valid Serial Numbers
SELECT
    p.product_id,
    p.product_name,
    p.description
FROM products p
WHERE
       p.description COLLATE Latin1_General_CS_AS LIKE 'SN[0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9][^A-Za-z0-9]%'
    OR p.description COLLATE Latin1_General_CS_AS LIKE '%[^A-Za-z0-9]SN[0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9][^A-Za-z0-9]%'
    OR p.description COLLATE Latin1_General_CS_AS LIKE '%[^A-Za-z0-9]SN[0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9]'
    OR p.description COLLATE Latin1_General_CS_AS LIKE 'SN[0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9]'
ORDER BY p.product_id;
_________________________________________________________________________________________________________________
### 176. Second Highest Salary
select max(salary) as secondhighestsalary 
from   employee 
where salary<(select max(salary) from employee)
_________________________________________________________________________________________________________________
### 619. Biggest Single Number
SELECT MAX(num) AS num
FROM mynumbers
WHERE num IN (
    SELECT num
    FROM mynumbers
    GROUP BY num
    HAVING COUNT(*) = 1
);
_________________________________________________________________________________________________________________
### 3220. Odd and Even Transactions
select transaction_date,
    SUM(CASE WHEN amount % 2 = 1 THEN amount ELSE 0 END) AS odd_sum,
    SUM(CASE WHEN amount % 2 = 0 THEN amount ELSE 0 END) AS even_sum
 from transactions 
 group by transaction_date
 order by transaction_date asc
__________________________________________________________________________________________________________________
### 1193. Monthly Transactions I
select  FORMAT(trans_date, 'yyyy-MM') AS month,country,count(*) as trans_count,
sum(case when state = 'approved' THEN 1 ELSE 0 END) AS approved_count,
sum(amount) as trans_total_amount,
SUM(CASE WHEN state = 'approved' THEN amount ELSE 0 END) AS approved_total_amount
from transactions
GROUP BY FORMAT(trans_date, 'yyyy-MM'), country;
_________________________________________________________________________________________________________________
### 3497. Analyze Subscription Conversion 
select user_id,
round(avg(case when activity_type='free_trial' then activity_duration*1.0 end),2)  as trial_avg_duration, 
round(avg(case when activity_type='paid' then activity_duration*1.0  end),2)  as paid_avg_duration from useractivity
group by user_id
HAVING 
SUM(CASE WHEN activity_type = 'free_trial' THEN 1 ELSE 0 END) > 0
AND SUM(CASE WHEN activity_type = 'paid' THEN 1 ELSE 0 END) > 0
order by user_id
_________________________________________________________________________________________________________________
### 608. Tree Node
select id,
case when p_id is null then 'Root'
when id in (select distinct p_id from tree) then 'Inner'
else 'Leaf'
 end as type 
 from tree
_________________________________________________________________________________________________________________
### 602. Friend Requests II: Who Has the Most Friends
SELECT top 1 id, COUNT(*) AS num
FROM
(SELECT requester_id AS id FROM RequestAccepted
 UNION ALL SELECT accepter_id AS id FROM RequestAccepted
) t
GROUP BY id
ORDER BY num DESC;
________________________________________________________________________________________________________
### 626. Exchange Seats
SELECT 
CASE
WHEN id % 2 = 1 AND id + 1 <= (SELECT MAX(id) FROM Seat) THEN id + 1
WHEN id % 2 = 0 THEN id - 1
ELSE id
END AS id,student
FROM Seat ORDER BY id;
________________________________________________________________________________________________________
### 1174. Immediate Food Delivery II
SELECT 
ROUND(100.0 * AVG(
CASE WHEN d.order_date = d.customer_pref_delivery_date THEN 1.0
ELSE 0.0 END),2) AS immediate_percentage
FROM Delivery d
JOIN (
SELECT customer_id, MIN(order_date) AS first_order_date
FROM Delivery
GROUP BY customer_id
) f
ON d.customer_id = f.customer_id
AND d.order_date = f.first_order_date;
_______________________________________________________________________________________________________
### 3564. Seasonal Sales Analysis
WITH category_sales AS (
SELECT CASE
WHEN MONTH(s.sale_date) IN (12, 1, 2) THEN 'Winter'
WHEN MONTH(s.sale_date) IN (3, 4, 5) THEN 'Spring'
WHEN MONTH(s.sale_date) IN (6, 7, 8) THEN 'Summer'
WHEN MONTH(s.sale_date) IN (9, 10, 11) THEN 'Fall'
END AS season,
p.category,
SUM(s.quantity) AS total_quantity,
SUM(s.quantity * s.price) AS total_revenue
FROM sales s
JOIN products p
ON s.product_id = p.product_id
GROUP BY
CASE
WHEN MONTH(s.sale_date) IN (12, 1, 2) THEN 'Winter'
WHEN MONTH(s.sale_date) IN (3, 4, 5) THEN 'Spring'
WHEN MONTH(s.sale_date) IN (6, 7, 8) THEN 'Summer'
WHEN MONTH(s.sale_date) IN (9, 10, 11) THEN 'Fall'
END,
p.category
),
ranked AS (
SELECT *,
ROW_NUMBER() OVER (
PARTITION BY season
ORDER BY total_quantity DESC,
total_revenue DESC,
category ASC
) AS rn
FROM category_sales
)
SELECT season,category,total_quantity,total_revenue
FROM ranked
WHERE rn = 1
ORDER BY season;
_________________________________________________________________________________________________________
### 3521. Find Product Recommendation Pairs
SELECT
p1.product_id AS product1_id,
p2.product_id AS product2_id,
i1.category AS product1_category,
i2.category AS product2_category,
COUNT(DISTINCT p1.user_id) AS customer_count
FROM ProductPurchases p1
JOIN ProductPurchases p2
ON p1.user_id = p2.user_id
AND p1.product_id < p2.product_id
JOIN ProductInfo i1
ON p1.product_id = i1.product_id
JOIN ProductInfo i2
ON p2.product_id = i2.product_id
GROUP BY
p1.product_id,
p2.product_id,
i1.category,
i2.category
HAVING COUNT(DISTINCT p1.user_id) >= 3
ORDER BY
customer_count DESC,
product1_id ASC,
product2_id ASC;
____________________________________________________________________________________________
### 1934. Confirmation Rate
SELECT
s.user_id,
ROUND(AVG(CASE WHEN c.action = 'confirmed' THEN 1.00
 ELSE 0.00 END),2) AS confirmation_rate
FROM Signups s
LEFT JOIN Confirmations c
ON s.user_id = c.user_id
GROUP BY s.user_id;
____________________________________________________________________________________________
### 1321. Restaurant Growth
WITH daily_amount AS (
    SELECT
        visited_on,
        SUM(amount) AS amount
    FROM Customer
    GROUP BY visited_on
),
moving_amount AS (
    SELECT
        visited_on,
        SUM(amount) OVER (
            ORDER BY visited_on
            ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
        ) AS amount,
        ROUND(
            SUM(amount) OVER (
                ORDER BY visited_on
                ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
            ) / 7.0,
            2
        ) AS average_amount,
        COUNT(*) OVER (
            ORDER BY visited_on
            ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
        ) AS day_count
    FROM daily_amount
)
SELECT
    visited_on,
    amount,
    average_amount
FROM moving_amount
WHERE day_count = 7
ORDER BY visited_on;
____________________________________________________________________________________________
### 3580. Find Consistently Improving Employees
WITH ranked_reviews AS (
SELECT
employee_id,
review_date,
rating,
ROW_NUMBER() OVER (
PARTITION BY employee_id
ORDER BY review_date DESC
) AS rn
FROM performance_reviews
),
last_three AS (
SELECT
employee_id,
review_date,
rating,
ROW_NUMBER() OVER (
PARTITION BY employee_id
ORDER BY review_date ASC
) AS chronological_rn
FROM ranked_reviews
WHERE rn <= 3
),
pivoted AS (
SELECT
employee_id,
MAX(CASE WHEN chronological_rn = 1 THEN rating END) AS first_rating,
MAX(CASE WHEN chronological_rn = 2 THEN rating END) AS second_rating,
MAX(CASE WHEN chronological_rn = 3 THEN rating END) AS third_rating,
COUNT(*) AS review_count
FROM last_three
GROUP BY employee_id
)
SELECT
e.employee_id,
e.name,
p.third_rating - p.first_rating AS improvement_score
FROM pivoted p
JOIN employees e
ON p.employee_id = e.employee_id
WHERE p.review_count = 3
AND p.first_rating < p.second_rating
AND p.second_rating < p.third_rating
ORDER BY improvement_score DESC, e.name ASC;
_____________________________________________________________________________________
### 3554. Find Category Recommendation Pairs
WITH user_categories AS (
SELECT DISTINCT
pp.user_id,
pi.category
FROM ProductPurchases pp
JOIN ProductInfo pi
ON pp.product_id = pi.product_id
),
category_pairs AS (
SELECT
uc1.category AS category1,
uc2.category AS category2,
uc1.user_id
FROM user_categories uc1
JOIN user_categories uc2
ON uc1.user_id = uc2.user_id
AND uc1.category < uc2.category
)
SELECT
category1,
category2,
COUNT(DISTINCT user_id) AS customer_count
FROM category_pairs
GROUP BY category1, category2
HAVING COUNT(DISTINCT user_id) >= 3
ORDER BY customer_count DESC, category1 ASC, category2 ASC;
____________________________________________________________________________________________
### 185. Department Top Three Salaries
WITH ranked_salary AS (
SELECT
e.id,
e.name AS employee,
e.salary,
e.departmentId,
DENSE_RANK() OVER (
PARTITION BY e.departmentId
ORDER BY e.salary DESC
) AS salary_rank
FROM Employee e
)
SELECT
d.name AS Department,
r.employee AS Employee,
r.salary AS Salary
FROM ranked_salary r
JOIN Department d
ON r.departmentId = d.id
WHERE r.salary_rank <= 3;
______________________________________________________________________________________________
### 3832. Find Users with Persistent Behavior Patterns
WITH one_action_days AS (
    SELECT
        user_id,
        action_date,
        MIN(action) AS action
    FROM activity
    GROUP BY user_id, action_date
    HAVING COUNT(*) = 1
),
grouped_days AS (
    SELECT
        user_id,
        action,
        action_date,
        DATEADD(
            DAY,
            -ROW_NUMBER() OVER (
                PARTITION BY user_id, action
                ORDER BY action_date
            ),
            action_date
        ) AS grp
    FROM one_action_days
),
streaks AS (
    SELECT
        user_id,
        action,
        COUNT(*) AS streak_length,
        MIN(action_date) AS start_date,
        MAX(action_date) AS end_date
    FROM grouped_days
    GROUP BY user_id, action, grp
    HAVING COUNT(*) >= 5
),
ranked AS (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY user_id
            ORDER BY streak_length DESC, start_date ASC
        ) AS rn
    FROM streaks
)
SELECT
    user_id,
    action,
    streak_length,
    start_date,
    end_date
FROM ranked
WHERE rn = 1
ORDER BY streak_length DESC, user_id ASC;
_______________________________________________________________________________________
### 3374. First Letter Capitalization II
___________________________________________________________________________________
### 3451. Find Invalid IP Addresses
SELECT
ip,
COUNT(*) AS invalid_count
FROM logs
WHERE ip NOT REGEXP '^((25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])$'
GROUP BY ip
ORDER BY invalid_count DESC, ip DESC;
_______________________________________________________________________________________
### 3673. Find Zombie Sessions
WITH session_summary AS (
SELECT
session_id,
user_id,
DATEDIFF(
MINUTE,
MIN(event_timestamp),
MAX(event_timestamp)
) AS session_duration_minutes,

SUM(CASE WHEN event_type = 'scroll' THEN 1 ELSE 0 END) AS scroll_count,
SUM(CASE WHEN event_type = 'click' THEN 1 ELSE 0 END) AS click_count,
SUM(CASE WHEN event_type = 'purchase' THEN 1 ELSE 0 END) AS purchase_count
FROM app_events
GROUP BY session_id, user_id
)
SELECT
session_id,
user_id,
session_duration_minutes,
scroll_count
FROM session_summary
WHERE session_duration_minutes > 30
AND scroll_count >= 5
AND CAST(click_count AS DECIMAL(10, 2)) / scroll_count < 0.20
AND purchase_count = 0
ORDER BY scroll_count DESC, session_id ASC;
_______________________________________________________________________________________________
### 601. Human Traffic of Stadium
WITH filtered AS (
SELECT
id,
visit_date,
people,
id - ROW_NUMBER() OVER (ORDER BY id) AS grp
FROM Stadium
WHERE people >= 100
),
valid_groups AS (
SELECT
grp
FROM filtered
GROUP BY grp
HAVING COUNT(*) >= 3
)
SELECT
f.id,
f.visit_date,
f.people
FROM filtered f
JOIN valid_groups v
ON f.grp = v.grp
ORDER BY f.visit_date ASC;
_____________________________________________________________________________________________
### 3482. Analyze Organization Hierarchy
WITH hierarchy AS (
    SELECT
        employee_id,
        employee_name,
        manager_id,
        salary,
        1 AS level
    FROM Employees
    WHERE manager_id IS NULL
    UNION ALL
    SELECT
        e.employee_id,
        e.employee_name,
        e.manager_id,
        e.salary,
        h.level + 1 AS level
    FROM Employees e
    INNER JOIN hierarchy h
        ON e.manager_id = h.employee_id
),
subordinates AS (
    SELECT
        employee_id AS manager_id,
        employee_id AS employee_id,
        salary
    FROM Employees
    UNION ALL
    SELECT
        s.manager_id,
        e.employee_id,
        e.salary
    FROM subordinates s
    INNER JOIN Employees e
        ON e.manager_id = s.employee_id
)
SELECT
    h.employee_id,
    h.employee_name,
    h.level,
    COUNT(s.employee_id) - 1 AS team_size,
    SUM(s.salary) AS budget
FROM hierarchy h
INNER JOIN subordinates s
    ON h.employee_id = s.manager_id
GROUP BY
    h.employee_id,
    h.employee_name,
    h.level
ORDER BY
    h.level ASC,
    budget DESC,
    h.employee_name ASC
OPTION (MAXRECURSION 0);
___________________________________________________________________________________
### 550. Game Play Analysis IV
WITH first_login AS (
SELECT
player_id,
MIN(event_date) AS first_date
FROM Activity
GROUP BY player_id
)
SELECT
ROUND(
CAST(COUNT(a.player_id) AS FLOAT) / COUNT(f.player_id),
2
) AS fraction
FROM first_login f
LEFT JOIN Activity a
ON f.player_id = a.player_id
AND a.event_date = DATEADD(DAY, 1, f.first_date);
_______________________________________________________________________________________________
### 570. Managers with at Least 5 Direct Reports
SELECT m.name FROM Employee e
JOIN Employee m ON e.managerId = m.id
GROUP BY m.id, m.name
HAVING COUNT(e.id) >= 5;
_______________________________________________________________________________________________
### 585. Investments in 2016
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
FROM (
    SELECT
        pid,
        tiv_2015,
        tiv_2016,
        lat,
        lon,
        COUNT(*) OVER (PARTITION BY tiv_2015) AS same_tiv_2015_count,
        COUNT(*) OVER (PARTITION BY lat, lon) AS same_location_count
    FROM Insurance
) x
WHERE same_tiv_2015_count > 1
  AND same_location_count = 1;
____________________________________________________________________________________________
### 1341. Movie Rating
SELECT results
FROM
(
    SELECT TOP 1
        u.name AS results,
        1 AS sort_order
    FROM MovieRating mr
    JOIN Users u
        ON mr.user_id = u.user_id
    GROUP BY u.user_id, u.name
    ORDER BY COUNT(*) DESC, u.name ASC
) A
UNION ALL
SELECT results
FROM
(
    SELECT TOP 1
        m.title AS results,
        2 AS sort_order
    FROM MovieRating mr
    JOIN Movies m
        ON mr.movie_id = m.movie_id
    WHERE mr.created_at >= '2020-02-01'
      AND mr.created_at < '2020-03-01'
    GROUP BY m.movie_id, m.title
    ORDER BY AVG(CAST(mr.rating AS FLOAT)) DESC, m.title ASC
) B;
_________________________________________________________________________________
### 3626. Find Stores with Inventory Imbalance
WITH ranked_inventory AS (
    SELECT
        i.store_id,
        i.product_name,
        i.quantity,
        i.price,
        COUNT(*) OVER (PARTITION BY i.store_id) AS product_count,
        ROW_NUMBER() OVER (
            PARTITION BY i.store_id
            ORDER BY i.price DESC, i.product_name
        ) AS expensive_rank,
        ROW_NUMBER() OVER (
            PARTITION BY i.store_id
            ORDER BY i.price ASC, i.product_name
        ) AS cheapest_rank
    FROM inventory i
),
most_expensive AS (
    SELECT
        store_id,
        product_name AS most_exp_product,
        quantity AS most_exp_quantity
    FROM ranked_inventory
    WHERE expensive_rank = 1
),
cheapest AS (
    SELECT
        store_id,
        product_name AS cheapest_product,
        quantity AS cheapest_quantity,
        product_count
    FROM ranked_inventory
    WHERE cheapest_rank = 1
)
SELECT
    s.store_id,
    s.store_name,
    s.location,
    me.most_exp_product,
    c.cheapest_product,
    ROUND(
        CAST(c.cheapest_quantity AS DECIMAL(10, 2)) 
        / me.most_exp_quantity,
        2
    ) AS imbalance_ratio
FROM stores s
JOIN most_expensive me
    ON s.store_id = me.store_id
JOIN cheapest c
    ON s.store_id = c.store_id
WHERE c.product_count >= 3
  AND me.most_exp_quantity < c.cheapest_quantity
ORDER BY imbalance_ratio DESC, s.store_name ASC;
___________________________________________________________________________________
### 3716. Find Churn Risk Customers
WITH user_events AS (
    SELECT
        user_id,
        event_date,
        event_type,
        plan_name,
        monthly_amount,

        ROW_NUMBER() OVER (
            PARTITION BY user_id
            ORDER BY event_date DESC, event_id DESC
        ) AS rn,

        MIN(event_date) OVER (
            PARTITION BY user_id
        ) AS first_event_date,

        MAX(event_date) OVER (
            PARTITION BY user_id
        ) AS last_event_date,
        MAX(monthly_amount) OVER (
            PARTITION BY user_id
        ) AS max_historical_amount,
        SUM(CASE WHEN event_type = 'downgrade' THEN 1 ELSE 0 END) OVER (
            PARTITION BY user_id
        ) AS downgrade_count
    FROM subscription_events
)

SELECT
    user_id,
    plan_name AS current_plan,
    monthly_amount AS current_monthly_amount,
    max_historical_amount,
    DATEDIFF(day, first_event_date, last_event_date) AS days_as_subscriber
FROM user_events
WHERE rn = 1
  AND event_type <> 'cancel'
  AND downgrade_count >= 1
  AND monthly_amount < max_historical_amount * 0.50
  AND DATEDIFF(day, first_event_date, last_event_date) >= 60
ORDER BY days_as_subscriber DESC, user_id ASC;
______________________________________________________________________________
### 3586. Find COVID Recovery Patients
WITH first_positive AS (
    SELECT
        patient_id,
        MIN(test_date) AS first_positive_date
    FROM covid_tests
    WHERE result = 'Positive'
    GROUP BY patient_id
),
first_negative_after_positive AS (
    SELECT
        fp.patient_id,
        fp.first_positive_date,
        MIN(ct.test_date) AS first_negative_date
    FROM first_positive fp
    JOIN covid_tests ct
        ON fp.patient_id = ct.patient_id
       AND ct.result = 'Negative'
       AND ct.test_date > fp.first_positive_date
    GROUP BY fp.patient_id, fp.first_positive_date
)

SELECT
    p.patient_id,
    p.patient_name,
    p.age,
    DATEDIFF(DAY, f.first_positive_date, f.first_negative_date) AS recovery_time
FROM first_negative_after_positive f
JOIN patients p
    ON f.patient_id = p.patient_id
ORDER BY
    recovery_time ASC,
    p.patient_name ASC;
_________________________________________________________________________________________________
### 3421. Find Students Who Improved
WITH ranked_scores AS (
    SELECT
        student_id,
        subject,
        score,
        exam_date,
        ROW_NUMBER() OVER (
            PARTITION BY student_id, subject
            ORDER BY exam_date ASC
        ) AS rn_first,
        ROW_NUMBER() OVER (
            PARTITION BY student_id, subject
            ORDER BY exam_date DESC
        ) AS rn_latest
    FROM Scores
),
first_scores AS (
    SELECT
        student_id,
        subject,
        score AS first_score
    FROM ranked_scores
    WHERE rn_first = 1
),
latest_scores AS (
    SELECT
        student_id,
        subject,
        score AS latest_score
    FROM ranked_scores
    WHERE rn_latest = 1
)

SELECT
    f.student_id,
    f.subject,
    f.first_score,
    l.latest_score
FROM first_scores f
JOIN latest_scores l
    ON f.student_id = l.student_id
   AND f.subject = l.subject
WHERE l.latest_score > f.first_score
ORDER BY
    f.student_id ASC,
    f.subject ASC;
________________________________________________________________________________
### 3611. Find Overbooked Employees
WITH weekly_meetings AS (
    SELECT
        employee_id,
        DATEADD(
            DAY,
            -DATEDIFF(DAY, '19000101', meeting_date) % 7,
            CAST(meeting_date AS DATE)
        ) AS week_start_date,
        SUM(duration_hours) AS total_meeting_hours
    FROM meetings
    GROUP BY
        employee_id,
        DATEADD(
            DAY,
            -DATEDIFF(DAY, '19000101', meeting_date) % 7,
            CAST(meeting_date AS DATE)
        )
),
meeting_heavy AS (
    SELECT
        employee_id,
        COUNT(*) AS meeting_heavy_weeks
    FROM weekly_meetings
    WHERE total_meeting_hours > 20
    GROUP BY employee_id
)

SELECT
    e.employee_id,
    e.employee_name,
    e.department,
    mh.meeting_heavy_weeks
FROM meeting_heavy mh
JOIN employees e
    ON mh.employee_id = e.employee_id
WHERE mh.meeting_heavy_weeks >= 2
ORDER BY
    mh.meeting_heavy_weeks DESC,
    e.employee_name ASC;
____________________________________________________________________________________________
### 3601. Find Drivers with Improved Fuel Efficiency
WITH trip_efficiency AS (
    SELECT
        driver_id,
        CASE
            WHEN MONTH(trip_date) BETWEEN 1 AND 6 THEN 'FIRST_HALF'
            WHEN MONTH(trip_date) BETWEEN 7 AND 12 THEN 'SECOND_HALF'
        END AS year_half,
        distance_km / fuel_consumed AS efficiency
    FROM trips
),
driver_half_avg AS (
    SELECT
        driver_id,
        AVG(CASE WHEN year_half = 'FIRST_HALF' THEN efficiency END) AS first_half_avg,
        AVG(CASE WHEN year_half = 'SECOND_HALF' THEN efficiency END) AS second_half_avg
    FROM trip_efficiency
    GROUP BY driver_id
)
SELECT
    d.driver_id,
    d.driver_name,
    ROUND(a.first_half_avg, 2) AS first_half_avg,
    ROUND(a.second_half_avg, 2) AS second_half_avg,
    ROUND(a.second_half_avg - a.first_half_avg, 2) AS efficiency_improvement
FROM driver_half_avg a
JOIN drivers d
    ON a.driver_id = d.driver_id
WHERE a.first_half_avg IS NOT NULL
  AND a.second_half_avg IS NOT NULL
  AND a.second_half_avg > a.first_half_avg
ORDER BY
    efficiency_improvement DESC,
    d.driver_name ASC;
______________________________________________________________________________________________
### 3642. Find Books with Polarized Opinions
SELECT
    b.book_id,
    b.title,
    b.author,
    b.genre,
    b.pages,
    MAX(rs.session_rating) - MIN(rs.session_rating) AS rating_spread,
    ROUND(
        1.0 * SUM(
            CASE 
                WHEN rs.session_rating <= 2 OR rs.session_rating >= 4 
                THEN 1 ELSE 0 
            END
        ) / COUNT(*),
        2
    ) AS polarization_score
FROM books b
JOIN reading_sessions rs
    ON b.book_id = rs.book_id
GROUP BY
    b.book_id,
    b.title,
    b.author,
    b.genre,
    b.pages
HAVING
    COUNT(*) >= 5
    AND MAX(CASE WHEN rs.session_rating >= 4 THEN 1 ELSE 0 END) = 1
    AND MAX(CASE WHEN rs.session_rating <= 2 THEN 1 ELSE 0 END) = 1
    AND 1.0 * SUM(
        CASE 
            WHEN rs.session_rating <= 2 OR rs.session_rating >= 4 
            THEN 1 ELSE 0 
        END
    ) / COUNT(*) >= 0.6
ORDER BY
    polarization_score DESC,
    b.title DESC;
__________________________________________________________________________________
### 3705. Find Golden Hour Customers
WITH customer_stats AS (
    SELECT
        customer_id,
        COUNT(*) AS total_orders,
        SUM(
            CASE
                WHEN CAST(order_timestamp AS TIME) BETWEEN '11:00:00' AND '14:00:00'
                  OR CAST(order_timestamp AS TIME) BETWEEN '18:00:00' AND '21:00:00'
                THEN 1
                ELSE 0
            END
        ) AS peak_hour_orders,
        SUM(
            CASE
                WHEN order_rating IS NOT NULL THEN 1
                ELSE 0
            END
        ) AS rated_orders,
        AVG(CAST(order_rating AS DECIMAL(10, 2))) AS average_rating
    FROM restaurant_orders
    GROUP BY customer_id
)
SELECT
    customer_id,
    total_orders,
    ROUND(peak_hour_orders * 100.0 / total_orders, 0) AS peak_hour_percentage,
    ROUND(average_rating, 2) AS average_rating
FROM customer_stats
WHERE total_orders >= 3
  AND peak_hour_orders * 1.0 / total_orders >= 0.60
  AND average_rating >= 4.0
  AND rated_orders * 1.0 / total_orders >= 0.50
ORDER BY
    average_rating DESC,
    customer_id DESC;
________________________________________________________________________________________________
### 1070. Product Sales Analysis III
WITH first_sale_year AS (
    SELECT
        product_id,
        MIN(year) AS first_year
    FROM Sales
    GROUP BY product_id
)
SELECT
    s.product_id,
    f.first_year,
    s.quantity,
    s.price
FROM Sales s
JOIN first_sale_year f
    ON s.product_id = f.product_id
   AND s.year = f.first_year;
_________________________________________________________________________________________________
### 3808. Find Emotionally Consistent Users
WITH reaction_counts AS (
    SELECT
        user_id,
        reaction,
        COUNT(*) AS reaction_count
    FROM reactions
    GROUP BY user_id, reaction
),
user_totals AS (
    SELECT
        user_id,
        COUNT(*) AS total_reactions
    FROM reactions
    GROUP BY user_id
    HAVING COUNT(DISTINCT content_id) >= 5
),
ranked_reactions AS (
    SELECT
        rc.user_id,
        rc.reaction,
        rc.reaction_count,
        ut.total_reactions,
        ROW_NUMBER() OVER (
            PARTITION BY rc.user_id
            ORDER BY rc.reaction_count DESC, rc.reaction ASC
        ) AS rn
    FROM reaction_counts rc
    JOIN user_totals ut
        ON rc.user_id = ut.user_id
)
SELECT
    user_id,
    reaction AS dominant_reaction,
    ROUND(1.0 * reaction_count / total_reactions, 2) AS reaction_ratio
FROM ranked_reactions
WHERE rn = 1
  AND 1.0 * reaction_count / total_reactions >= 0.60
ORDER BY reaction_ratio DESC, user_id ASC;
__________________________________________________________________________________________________
### 3657. Find Loyal Customers
SELECT
    customer_id
FROM customer_transactions
GROUP BY customer_id
HAVING SUM(CASE WHEN transaction_type = 'purchase' THEN 1 ELSE 0 END) >= 3
   AND DATEDIFF(DAY, MIN(transaction_date), MAX(transaction_date)) >= 30
   AND 1.0 * SUM(CASE WHEN transaction_type = 'refund' THEN 1 ELSE 0 END) / COUNT(*) < 0.20
ORDER BY customer_id ASC;
__________________________________________________________________________________________________
### 3764. Most Common Course Pairs
WITH top_performers AS (
    SELECT
        user_id
    FROM course_completions
    GROUP BY user_id
    HAVING COUNT(*) >= 5
       AND AVG(course_rating * 1.0) >= 4
),
course_sequence AS (
    SELECT
        c.user_id,
        c.course_name AS first_course,
        LEAD(c.course_name) OVER (
            PARTITION BY c.user_id
            ORDER BY c.completion_date, c.course_id
        ) AS second_course
    FROM course_completions c
    INNER JOIN top_performers t
        ON c.user_id = t.user_id)
SELECT
    first_course,
    second_course,
    COUNT(*) AS transition_count
FROM course_sequence
WHERE second_course IS NOT NULL
GROUP BY
    first_course,
    second_course
ORDER BY
    transition_count DESC,
    first_course ASC,
    second_course ASC;
___________________________________________________________________________________
### 3617. Find Students with Study Spiral Pattern
WITH ordered_sessions AS (
    SELECT
        ss.*,
        LAG(session_date) OVER (
            PARTITION BY student_id
            ORDER BY session_date, session_id
        ) AS prev_session_date
    FROM study_sessions ss
),

session_groups AS (
    SELECT
        *,
        SUM(
            CASE
                WHEN prev_session_date IS NULL THEN 1
                WHEN DATEDIFF(DAY, prev_session_date, session_date) > 2 THEN 1
                ELSE 0
            END
        ) OVER (
            PARTITION BY student_id
            ORDER BY session_date, session_id
            ROWS UNBOUNDED PRECEDING
        ) AS group_id
    FROM ordered_sessions
),

numbered_sessions AS (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY student_id, group_id
            ORDER BY session_date, session_id
        ) AS rn,
        COUNT(*) OVER (
            PARTITION BY student_id, group_id
        ) AS group_session_count,
        SUM(hours_studied) OVER (
            PARTITION BY student_id, group_id
        ) AS total_study_hours
    FROM session_groups
),

max_len AS (
    SELECT MAX(group_session_count) / 2 AS max_cycle_length
    FROM numbered_sessions
),

nums AS (
    SELECT 3 AS cycle_length
    UNION ALL
    SELECT cycle_length + 1
    FROM nums
    WHERE cycle_length + 1 <= (
        SELECT max_cycle_length FROM max_len
    )
),

possible_cycles AS (
    SELECT DISTINCT
        ns.student_id,
        ns.group_id,
        n.cycle_length,
        ns.group_session_count,
        ns.total_study_hours
    FROM numbered_sessions ns
    JOIN nums n
        ON ns.group_session_count >= n.cycle_length * 2
),
cycle_check AS (
    SELECT
        pc.student_id,
        pc.group_id,
        pc.cycle_length,
        pc.total_study_hours,
        SUM(
            CASE
                WHEN cur.subject = prev.subject THEN 0
                ELSE 1
            END
        ) AS mismatch_count
    FROM possible_cycles pc
    JOIN numbered_sessions cur
        ON cur.student_id = pc.student_id
        AND cur.group_id = pc.group_id
        AND cur.rn > pc.cycle_length
    JOIN numbered_sessions prev
        ON prev.student_id = cur.student_id
        AND prev.group_id = cur.group_id
        AND prev.rn = cur.rn - pc.cycle_length
    GROUP BY
        pc.student_id,
        pc.group_id,
        pc.cycle_length,
        pc.total_study_hours
),

distinct_subject_check AS (
    SELECT
        pc.student_id,
        pc.group_id,
        pc.cycle_length,
        COUNT(DISTINCT ns.subject) AS distinct_subjects
    FROM possible_cycles pc
    JOIN numbered_sessions ns
        ON ns.student_id = pc.student_id
        AND ns.group_id = pc.group_id
        AND ns.rn <= pc.cycle_length
    GROUP BY
        pc.student_id,
        pc.group_id,
        pc.cycle_length
),
valid_cycles AS (
    SELECT
        cc.student_id,
        cc.group_id,
        cc.cycle_length,
        cc.total_study_hours
    FROM cycle_check cc
    JOIN distinct_subject_check dsc
        ON cc.student_id = dsc.student_id
        AND cc.group_id = dsc.group_id
        AND cc.cycle_length = dsc.cycle_length
    WHERE cc.mismatch_count = 0
      AND dsc.distinct_subjects = cc.cycle_length
),
ranked_cycles AS (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY student_id
            ORDER BY cycle_length DESC, total_study_hours DESC
        ) AS rn
    FROM valid_cycles
)
SELECT
    s.student_id,
    s.student_name,
    s.major,
    rc.cycle_length,
    rc.total_study_hours
FROM ranked_cycles rc
JOIN students s
    ON s.student_id = rc.student_id
WHERE rc.rn = 1
ORDER BY
    rc.cycle_length DESC,
    rc.total_study_hours DESC
OPTION (MAXRECURSION 0);
______________________________________________________________________________
### 262. Trips and Users
SELECT
    t.request_at AS Day,
    ROUND(
        SUM(CASE 
                WHEN t.status IN ('cancelled_by_driver', 'cancelled_by_client') 
                THEN 1 
                ELSE 0 
            END) * 1.0 / COUNT(*),
        2
    ) AS "Cancellation Rate"
FROM Trips t
JOIN Users c
    ON t.client_id = c.users_id
JOIN Users d
    ON t.driver_id = d.users_id
WHERE c.banned = 'No'
  AND d.banned = 'No'
  AND t.request_at BETWEEN '2013-10-01' AND '2013-10-03'
GROUP BY t.request_at;
_________________________________________________________________________________________
______________________________________________________________________________________________
_______________________________________________________________________________________________
### 2877. Create a DataFrame from List
import pandas as pd
def createDataframe(student_data: List[List[int]]) -> pd.DataFrame:
    return pd.DataFrame(student_data, columns=["student_id", "age"])
_________________________________________________________________________________________________
### 2878. Get the Size of a DataFrame
import pandas as pd
def getDataframeSize(players: pd.DataFrame) -> list[int]:
    return [players.shape[0], players.shape[1]]
_________________________________________________________________________________________________
### 2879. Display the First Three Rows
import pandas as pd
def selectFirstRows(employees: pd.DataFrame) -> pd.DataFrame:
    return employees.head(3)
_________________________________________________________________________________________________
### 2880. Select Data
import pandas as pd
def selectData(students: pd.DataFrame) -> pd.DataFrame:
    return students.loc[students["student_id"] == 101, ["name", "age"]]
________________________________________________________________________________________________
### 2881. Create a New Column
import pandas as pd
def createBonusColumn(employees: pd.DataFrame) -> pd.DataFrame:
    employees["bonus"] = employees["salary"] * 2
    return employees
______________________________________________________________________________________________
### 2884. Modify Columns
import pandas as pd
def modifySalaryColumn(employees: pd.DataFrame) -> pd.DataFrame:
    employees["salary"] = employees["salary"] * 2
    return employees
______________________________________________________________________________________________
### 2882. Drop Duplicate Rows
import pandas as pd
def dropDuplicateEmails(customers: pd.DataFrame) -> pd.DataFrame:
    return customers.drop_duplicates(subset='email', keep='first')
______________________________________________________________________________________________
### 2885. Rename Columns
import pandas as pd
def renameColumns(students: pd.DataFrame) -> pd.DataFrame:
    return students.rename(columns={
        "id":"student_id",
        "first":"first_name",
        "last":"last_name",
        "age":"age_in_years",
    })
____________________________________________________________________________________________
### 2883. Drop Missing Data
import pandas as pd
def dropMissingData(students: pd.DataFrame) -> pd.DataFrame:
    return students.dropna(subset=['name'])
______________________________________________________________________________________________
### 2886. Change Data Type
import pandas as pd
def changeDatatype(students: pd.DataFrame) -> pd.DataFrame:
    students['grade'] = students['grade'].astype(int)
    return students
_____________________________________________________________________________________________
### 2887. Fill Missing Data
import pandas as pd
def fillMissingValues(products: pd.DataFrame) -> pd.DataFrame:
    products["quantity"]=products["quantity"].fillna(0)
    return products
_____________________________________________________________________________________________
### 2888. Reshape Data: Concatenate
import pandas as pd
def concatenateTables(df1: pd.DataFrame, df2: pd.DataFrame) -> pd.DataFrame:
    return pd.concat([df1, df2], ignore_index=True)
______________________________________________________________________________________________
### 2891. Method Chaining
import pandas as pd
def findHeavyAnimals(animals: pd.DataFrame) -> pd.DataFrame:
    return animals[animals['weight'] > 100].sort_values(by='weight', ascending=False)[['name']]
_________________________________________________________________________________________________
### 2890. Reshape Data: Melt
import pandas as pd
def meltTable(report: pd.DataFrame) -> pd.DataFrame:
    return report.melt(
        id_vars='product',
        var_name='quarter',
        value_name='sales'
    )
_________________________________________________________________________________________________
### 1114. Print in Order
from threading import Event
class Foo:
    def __init__(self):
        self.first_done = Event()
        self.second_done = Event()

    def first(self, printFirst: "Callable[[], None]") -> None:
        printFirst()
        self.first_done.set()

    def second(self, printSecond: "Callable[[], None]") -> None:
        self.first_done.wait()
        printSecond()
        self.second_done.set()

    def third(self, printThird: "Callable[[], None]") -> None:   
        self.second_done.wait()
        printThird()
_____________________________________________________________________________________________________
### 20. Valid Parentheses
class Solution:
    def isValid(self, s: str) -> bool:
        stack = []
        matching = {
            ')': '(',
            ']': '[',
            '}': '{'
        }
        for bracket in s:
            if bracket in "([{":
                stack.append(bracket)
            else:
                # No opening bracket or wrong bracket type
                if not stack or stack[-1] != matching[bracket]:
                    return False
                stack.pop()
        return len(stack) == 0
________________________________________________________________________________________________________
### 13. Roman to Integer
class Solution:
    def romanToInt(self, s: str) -> int:
        values = {
            'I': 1,
            'V': 5,
            'X': 10,
            'L': 50,
            'C': 100,
            'D': 500,
            'M': 1000
        }
        total = 0
        for i in range(len(s)):
            if i + 1 < len(s) and values[s[i]] < values[s[i + 1]]:
                total -= values[s[i]]
            else:
                total += values[s[i]]
        return total     
_________________________________________________________________________________________________________
### 15. 3Sum
from typing import List
class Solution:
    def threeSum(self, nums: List[int]) -> List[List[int]]:
        nums.sort()
        result = []
        for i in range(len(nums) - 2):
            if i > 0 and nums[i] == nums[i - 1]:
                continue
            if nums[i] > 0:
                break
            left = i + 1
            right = len(nums) - 1
            while left < right:
                total = nums[i] + nums[left] + nums[right]
                if total == 0:
                    result.append([nums[i], nums[left], nums[right]])
                    left += 1
                    right -= 1
                    while left < right and nums[left] == nums[left - 1]:
                        left += 1
                    while left < right and nums[right] == nums[right + 1]:
                        right -= 1
                elif total < 0:
                    left += 1
                else:
                    right -= 1
        return result
___________________________________________________________________________________________
### 21. Merge Two Sorted Lists

class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode()
        current = dummy
        while list1 and list2:
            if list1.val <= list2.val:
                current.next = list1
                list1 = list1.next
            else:
                current.next = list2
                list2 = list2.next
            current = current.next
        if list1:
            current.next = list1
        else:
            current.next = list2
        return dummy.next
______________________________________________________________________________________________
### 3. Longest Substring Without Repeating Characters

class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        left = 0
        max_length = 0
        last_seen = {}
        for right in range(len(s)):
            char = s[right]
            if char in last_seen and last_seen[char] >= left:
                left = last_seen[char] + 1
            last_seen[char] = right
            max_length = max(max_length, right - left + 1)
        return max_length        
______________________________________________________________________________________________
### 12. Integer to Roman
class Solution:
    def intToRoman(self, num: int) -> str:
        values = [
(1000, "M"),
(900, "CM"),
(500, "D"),
(400, "CD"),
(100, "C"),
(90, "XC"),
(50, "L"),
(40, "XL"),
(10, "X"),
(9, "IX"),
(5, "V"),
(4, "IV"),
(1, "I")]
        result = []
        for value, symbol in values:
            while num >= value:
                result.append(symbol)
                num -= value
        return "".join(result) 
_______________________________________________________________________________________________
### 11. Container With Most Water

class Solution:
    def maxArea(self, height: List[int]) -> int:
        left = 0
        right = len(height) - 1
        max_area = 0

        while left < right:
            width = right - left
            container_height = min(height[left], height[right])
            area = width * container_height

            max_area = max(max_area, area)

            if height[left] < height[right]:
                left += 1
            else:
                right -= 1
        return max_area   
_________________________________________________________________________________________________
### 26. Remove Duplicates from Sorted Array
class Solution:
    def removeDuplicates(self, nums: List[int]) -> int:
        write = 1
        for read in range(1, len(nums)):
            if nums[read] != nums[read - 1]:
                nums[write] = nums[read]
                write += 1
        return write
___________________________________________________________________________________________
### 58. Length of Last Word
class Solution:
    def lengthOfLastWord(self, s: str) -> int:
        words = s.split()
        return len(words[-1])
_____________________________________________________________________________________________
### 27. Remove Element
class Solution:
    def removeElement(self, nums: list[int], val: int) -> int:
        k = 0
        for num in nums:
            if num != val:
                nums[k] = num
                k += 1
        return k      
________________________________________________________________________________________
### 21. Merge Two Sorted Lists
class Solution:
    def mergeTwoLists(
        self,
        list1: Optional[ListNode],
        list2: Optional[ListNode]
    ) -> Optional[ListNode]:
        dummy = ListNode()
        current = dummy
        while list1 and list2:
            if list1.val <= list2.val:
                current.next = list1
                list1 = list1.next
            else:
                current.next = list2
                list2 = list2.next
            current = current.next
        if list1:
            current.next = list1
        else:
            current.next = list2
        return dummy.next
_____________________________________________________________________________________________
### 35. Search Insert Position
class Solution:
    def searchInsert(self, nums: List[int], target: int) -> int:
        left = 0
        right = len(nums) - 1
        while left <= right:
            mid = left + (right - left) // 2
            if nums[mid] == target:
                return mid
            elif nums[mid] < target:
                left = mid + 1
            else:
                right = mid - 1
        return left
_____________________________________________________________________________________________
### 9. Palindrome Number
class Solution:
    def isPalindrome(self, x: int) -> bool:
        return str(x) == str(x)[::-1]
______________________________________________________________________________________________
### 14. Longest Common Prefix
class Solution:
    def longestCommonPrefix(self, strs):
        prefix = strs[0]
        for word in strs[1:]:
            while not word.startswith(prefix):
                prefix = prefix[:-1]
                if prefix == "":
                    return ""
        return prefix    
__________________________________________________________________________________________________
### 66. Plus One
class Solution:
    def plusOne(self, digits: List[int]) -> List[int]:
        for i in range(len(digits) - 1, -1, -1):
            if digits[i] < 9:
                digits[i] += 1
                return digits
            digits[i] = 0
        return [1] + digits      
________________________________________________________________________________________________
### 28. Find the Index of the First Occurrence in a String
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:
        for i in range(len(haystack) - len(needle) + 1):
            if haystack[i:i + len(needle)] == needle:
                return i
        return -1   
_________________________________________________________________________________________________
### 23. Merge k Sorted Lists

import heapq
from typing import List, Optional
class Solution:
    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:
        heap = []
        for i, node in enumerate(lists):
            if node:
                heapq.heappush(heap, (node.val, i, node))

        dummy = ListNode(0)
        current = dummy
        while heap:
            value, i, node = heapq.heappop(heap)
            current.next = node
            current = current.next
            if node.next:
                heapq.heappush(heap, (node.next.val, i, node.next))
        return dummy.next     
__________________________________________________________________________________________________
### 70. Climbing Stairs
class Solution:
    def climbStairs(self, n: int) -> int:
        if n <= 2:
            return n
        first = 1
        second = 2
        for i in range(3, n + 1):
            current = first + second
            first = second
            second = current
        return second
___________________________________________________________________________________________________
### 29. Divide Two Integers
class Solution:
    def divide(self, dividend: int, divisor: int) -> int:
        INT_MAX = 2**31 - 1
        INT_MIN = -2**31

        if dividend == INT_MIN and divisor == -1:
            return INT_MAX

        negative = (dividend < 0) != (divisor < 0)

        dividend = abs(dividend)
        divisor = abs(divisor)

        quotient = 0
        while dividend >= divisor:
            temp = divisor
            multiple = 1

            while dividend >= (temp << 1):
                temp <<= 1
                multiple <<= 1
            dividend -= temp
            quotient += multiple
        return -quotient if negative else quotient
___________________________________________________________________________________________________
### 33. Search in Rotated Sorted Array
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        left = 0
        right = len(nums) - 1

        while left <= right:
            mid = (left + right) // 2

            if nums[mid] == target:
                return mid

            if nums[left] <= nums[mid]:

                if nums[left] <= target < nums[mid]:
                    right = mid - 1
                else:
                    left = mid + 1

            else:
                if nums[mid] < target <= nums[right]:
                    left = mid + 1
                else:
                    right = mid - 1

        return -1
________________________________________________________________________________________________
### 39. Combination Sum
class Solution:
    def combinationSum(self, candidates: List[int], target: int) -> List[List[int]]:
        result = []
        def backtrack(start, remaining, current):
            if remaining == 0:
                result.append(current.copy())
                return
            if remaining < 0:
                return
            for i in range(start, len(candidates)):
                current.append(candidates[i])
                backtrack(
                    i,                          # same i → can reuse this number
                    remaining - candidates[i],
                    current
                )
                current.pop()
        backtrack(0, target, [])
        return result
____________________________________________________________________________________________
### 31. Next Permutation
class Solution:
    def nextPermutation(self, nums):
        n = len(nums)

        i = n - 2

        while i >= 0 and nums[i] >= nums[i + 1]:
            i -= 1

        if i >= 0:
            j = n - 1

            while nums[j] <= nums[i]:
                j -= 1

            nums[i], nums[j] = nums[j], nums[i]
        left = i + 1
        right = n - 1

        while left < right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1
____________________________________________________________________________________________
### 4. 4Sum


class Solution:
    def fourSum(self, nums: List[int], target: int) -> List[List[int]]:
        nums.sort()
        n = len(nums)
        result = []

        for i in range(n - 3):
            if i > 0 and nums[i] == nums[i - 1]:
                continue

            for j in range(i + 1, n - 2):
                if j > i + 1 and nums[j] == nums[j - 1]:
                    continue

                left = j + 1
                right = n - 1

                while left < right:
                    total = nums[i] + nums[j] + nums[left] + nums[right]

                    if total == target:
                        result.append([
                            nums[i], nums[j],
                            nums[left], nums[right]
                        ])

                        left += 1
                        right -= 1

                        while left < right and nums[left] == nums[left - 1]:
                            left += 1

                        while left < right and nums[right] == nums[right + 1]:
                            right -= 1

                    elif total < target:
                        left += 1
                    else:
                        right -= 1

        return result
_____________________________________________________________________________________
### 10. Regular Expression Matching
class Solution:
    def isMatch(self, s: str, p: str) -> bool:
        from functools import lru_cache
        @lru_cache(None)
        def dp(i, j):
            if j == len(p):
                return i == len(s)
            first_match = (
                i < len(s) and
                (s[i] == p[j] or p[j] == '.')
            )
            if j + 1 < len(p) and p[j + 1] == '*':
                return dp(i, j + 2) or (first_match and dp(i + 1, j))
            return first_match and dp(i + 1, j + 1)
        return dp(0, 0)
___________________________________________________________________________________________
### 7. Reverse Integer
class Solution:
    def reverse(self, x: int) -> int:
        sign = -1 if x < 0 else 1
        limit = 2147483648 if x < 0 else 2147483647
        rev = 0
        while x:
            digit = abs(x % -10) if x < 0 else x % 10
            if rev > (limit - digit) // 10:
                return 0
            rev = rev * 10 + digit
            x = -(-x // 10) if x < 0 else x // 10
        return sign * rev
_________________________________________________________________________________________
### 528. Random Pick with Weight

import random
import bisect
class Solution:
    def __init__(self, w: List[int]):
        self.prefix = []
        total = 0
        for weight in w:
            total += weight
            self.prefix.append(total)

        self.total = total
    def pickIndex(self) -> int:
        target = random.randint(1, self.total)
        return bisect.bisect_left(self.prefix, target)
_____________________________________________________________________________________
### 55. Jump Game
class Solution:
    def canJump(self, nums: list[int]) -> bool:
        max_reach = 0
        for i in range(len(nums)):
            if i > max_reach:
                return False
            max_reach = max(max_reach, i + nums[i])
        return True
_______________________________________________________________________________________
### 520. Detect Capital
class Solution:
    def detectCapitalUse(self, word: str) -> bool:
        if word.isupper():
            return True
        if word.islower():
            return True
        if word.istitle():
            return True
        return False
______________________________________________________________________________________
### 17. Letter Combinations of a Phone Number

class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if not digits:
            return []
        phone = {
            "2": "abc",
            "3": "def",
            "4": "ghi",
            "5": "jkl",
            "6": "mno",
            "7": "pqrs",
            "8": "tuv",
            "9": "wxyz"
        }
        result = []
        def backtrack(index, current):
            if index == len(digits):
                result.append(current)
                return
            for letter in phone[digits[index]]:
                backtrack(index + 1, current + letter)
        backtrack(0, "")
        return result
_____________________________________________________________________________________
### 518. Coin Change II

class Solution:
    def change(self, amount: int, coins: list[int]) -> int:
        dp = [0] * (amount + 1)
        dp[0] = 1
        for coin in coins:
            for i in range(coin, amount + 1):
                dp[i] += dp[i - coin]
        return dp[amount]
____________________________________________________________________________________
### 521. Longest Uncommon Subsequence I
class Solution:
    def findLUSlength(self, a: str, b: str) -> int:
        if a == b:
            return -1
        return max(len(a), len(b))
sol = Solution()

print(sol.findLUSlength("aba", "cdc"))
print(sol.findLUSlength("aaa", "bbb"))
print(sol.findLUSlength("aaa", "aaa"))
print(sol.findLUSlength("abcd", "abce"))
