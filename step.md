reset 
SELECT
  COUNT(*) AS total_transactions,

  SUM(CASE WHEN status = 'success' THEN 1 ELSE 0 END) AS total_success,

  SUM(CASE WHEN status IN ('pending', 'failed') THEN 1 ELSE 0 END) AS pending_or_failed,

  SUM(CASE
      WHEN status = 'success'
       AND diff_seconds >= 86400
       AND diff_seconds < 172800
      THEN 1 ELSE 0
  END) AS success_after_1_day,

  SUM(CASE
      WHEN status = 'success'
       AND diff_seconds >= 172800
       AND diff_seconds < 259200
      THEN 1 ELSE 0
  END) AS success_after_2_days,

  SUM(CASE
      WHEN status = 'success'
       AND diff_seconds >= 259200
       AND diff_seconds < 345600
      THEN 1 ELSE 0
  END) AS success_after_3_days,

  SUM(CASE
      WHEN status = 'success'
       AND diff_seconds >= 345600
       AND diff_seconds < 432000
      THEN 1 ELSE 0
  END) AS success_after_4_days,

  SUM(CASE
      WHEN status = 'success'
       AND diff_seconds >= 432000
      THEN 1 ELSE 0
  END) AS success_after_4_plus_days

FROM (
  SELECT
    status,
    initiated_datetime,
    last_updated_datetime,
    ((last_updated_datetime / 1000000) - initiated_datetime) AS diff_seconds
  FROM transactions
  WHERE initiated_datetime BETWEEN
    UNIX_TIMESTAMP('2020-12-01 00:00:00')
    AND
    UNIX_TIMESTAMP('2025-12-31 23:59:59')
) t;
reset commit
