-> What are the top 10 customers by revenue

sqlite> select CustomerId, Total 
   ...> from Invoice
   ...> order by Total DESC
   ...> limit 10;
6|25.86
26|23.86
45|21.86
46|21.86
7|18.86
25|18.86
57|17.91
5|16.86
43|16.86
24|15.86


-> Which products have never been ordered

select t.trackId
from Track as t
LEFT JOIN InvoiceLine as i
on t.trackId = i.trackId
where t.trackId IS NULL

180
3181
3183
3184
3185
3188
3189
3190
3192
3193
3194
3195
3197
3198
3199
3203
3207
3211
3213
3215
3216
3217
3219
3220
3221
3228
3236
3239
3240
3242
3243
3251
3339
3340
3341
3343
3344
3345
3348
3361
3362
3363
3402
3429
3336
3452
3498
3349
3350
3352
3353
3354
3357
3358
3359



-> Average of revenue from customer ID after summing the ssame customer revenue, and select those with totalspent > average

sqlite> SELECT CustomerId,
       SUM(Total) AS TotalSpent
FROM Invoice
GROUP BY CustomerId
HAVING SUM(Total) > (
    SELECT AVG(CustomerTotal)
    FROM (
        SELECT SUM(Total) AS CustomerTotal
        FROM Invoice
        GROUP BY CustomerId
    ) sub
);




sqlite> WITH CustomerTotals AS (
    SELECT CustomerId,
           SUM(Total) AS TotalSpent
    FROM Invoice
    GROUP BY CustomerId
),
AverageTotal AS (
    SELECT AVG(TotalSpent) AS AvgSpent
    FROM CustomerTotals
)
SELECT *
FROM CustomerTotals
WHERE TotalSpent > (SELECT AvgSpent FROM AverageTotal);





sqlite> CREATE TEMP TABLE TempCustomerTotals AS
SELECT CustomerId,
       SUM(Total) AS TotalSpent
FROM Invoice
GROUP BY CustomerId;
sqlite> SELECT *
FROM TempCustomerTotals
WHERE TotalSpent > (
    SELECT AVG(TotalSpent)
    FROM TempCustomerTotals
);