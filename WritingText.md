SELECT Review_id, Customer_name
FROM dbo.[02_CORE_02_Reviews] WITH (NOLOCK)
WHERE CAST(Risk_rating_justification AS nvarchar(max)) LIKE N'%' + NCHAR(8209) + N'%'
   OR CAST(Risk_rating_justification AS nvarchar(max)) LIKE N'%' + NCHAR(8208) + N'%';
