-- DEV only (TMBCSDEV). To be run by the DBA after approval.
IF NOT EXISTS (SELECT 1 FROM dbo.Users WHERE UserID = 'CC438' AND Deleted = 0)
BEGIN
    INSERT INTO dbo.Users (UserID, UserType, Employee, Deleted)
    VALUES ('CC438', 'User', 'Manikant Singh', 0);
END
