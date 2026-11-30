DECLARE @t nvarchar(max) = (SELECT CAST(Risk_rating_justification AS nvarchar(max))
                            FROM dbo.[02_CORE_02_Reviews] WHERE Review_id = 21865);
WITH n AS (SELECT TOP (LEN(@t)) ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) AS i
           FROM sys.all_objects a CROSS JOIN sys.all_objects b)
SELECT i AS Position, UNICODE(SUBSTRING(@t, i, 1)) AS Code,
       SUBSTRING(@t, CASE WHEN i > 15 THEN i - 15 ELSE 1 END, 30) AS Context
FROM n
WHERE UNICODE(SUBSTRING(@t, i, 1)) IN (45, 173, 8208, 8209, 8210, 8211, 8212, 8213, 8722)
ORDER BY i;
