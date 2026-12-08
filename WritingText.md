SELECT Selection_id, Tab, Section, Selection
FROM dbo.[03_LIBRARY_09_Selections]
WHERE Tab = 'Samples' AND Section = 'Review Type'
ORDER BY Selection_id;
