SELECT UNICODE(SUBSTRING(Risk_rating_justification, CHARINDEX(N'post', Risk_rating_justification) + 4, 1)) AS HyphenCode
FROM dbo.[02_CORE_02_Reviews] WHERE Review_id = 21865;
