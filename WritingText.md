SELECT TOP 1 r.Review_id, r.Sample_id, r.Customer_name
FROM dbo.[02_CORE_02_Reviews] r
JOIN dbo.[02_CORE_01_Samples] s ON s.Sample_id = r.Sample_id
WHERE ISNULL(r.Locked,0) = 0 AND ISNULL(r.Cancelled,0) = 0 AND ISNULL(s.Closed,0) = 0;
