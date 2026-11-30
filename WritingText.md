SELECT TOP 5 r.Review_id, r.Sample_id, r.Customer_name, r.CRO_email, r.CRO_manager_email
FROM dbo.[02_CORE_02_Reviews] r
JOIN dbo.[02_CORE_01_Samples] s ON s.Sample_id = r.Sample_id
WHERE ISNULL(r.Locked, 0) = 0
  AND ISNULL(r.Cancelled, 0) = 0
  AND ISNULL(s.Closed, 0) = 0
  AND r.Completed_date IS NULL
  AND r.Review_approval_date IS NULL
  AND ISNULL(r.CRO_email, '') <> ''
  AND ISNULL(r.CRO_manager_email, '') <> '';
