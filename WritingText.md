SELECT 'Samples' AS T, COUNT(*) AS Cnt FROM dbo.[02_CORE_01_Samples] WHERE Sample_id BETWEEN 378 AND 385
UNION ALL SELECT 'Reviews', COUNT(*) FROM dbo.[02_CORE_02_Reviews] WHERE Sample_id BETWEEN 378 AND 385
UNION ALL SELECT 'Accounts', COUNT(*) FROM dbo.[02_CORE_04_Accounts] a JOIN dbo.[02_CORE_02_Reviews] r ON r.Review_id = a.Review_id WHERE r.Sample_id BETWEEN 378 AND 385
UNION ALL SELECT 'Findings', COUNT(*) FROM dbo.[02_CORE_07_Findings] f JOIN dbo.[02_CORE_02_Reviews] r ON r.Review_id = f.Review_id WHERE r.Sample_id BETWEEN 378 AND 385
UNION ALL SELECT 'All reviews (total)', COUNT(*) FROM dbo.[02_CORE_02_Reviews];
