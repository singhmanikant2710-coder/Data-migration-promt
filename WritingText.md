SELECT Review_id, Customer_name
FROM dbo.[02_CORE_02_Reviews] WITH (NOLOCK)
WHERE CAST(Risk_rating_justification AS nvarchar(max)) LIKE N'%1.57x%0.85x%';
