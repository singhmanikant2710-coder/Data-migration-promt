-- TMBCSDEV only. Run after approval.
BEGIN TRAN;

IF NOT EXISTS (SELECT 1 FROM dbo.Users WHERE UserID = 'CC438' AND Deleted = 0)
BEGIN
    DECLARE @NewId INT = (SELECT ISNULL(MAX(ID), 0) + 1 FROM dbo.Users WITH (UPDLOCK, HOLDLOCK));
    INSERT INTO dbo.Users (ID, UserID, UserType, Employee, Deleted)
    VALUES (@NewId, 'CC438', 'User', 'Manikant Singh', 0);
END

SELECT * FROM dbo.Users WHERE UserID = 'CC438';   -- check: exactly 1 row

COMMIT TRAN;   -- if the result looks wrong, run ROLLBACK TRAN instead
