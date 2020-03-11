* Add column to table to flag a score as 'starred'
  * [High Scores Table](https://quizlet.atlassian.net/wiki/spaces/ENG/pages/208764929/High+Scores+Table)
  * [SEO Add is_admin column to the ratings table](https://quizlet.atlassian.net/browse/SEO-475)
  * [How To Deploy a Production Schema Patch](https://quizlet.atlassian.net/wiki/spaces/P/pages/28278938/How+To+Deploy+a+Production+Schema+Patch)
  * PRODB Ticket
    * [PRODDB Schema update for 'ratings' table](https://quizlet.atlassian.net/browse/PRODDB-128)
  * Dev work to update table
    * [Updated YAML file PR](https://github.com/quizlet/quizlet-shared-config/pull/758)
    * [Generated files update PR](https://github.com/quizlet/quizlet-web/pull/28006)
  * [SEO Update the logic when storing a rating that sets the value of the is_admin flag in the ratings table](https://quizlet.atlassian.net/browse/SEO-477)
* Update the cron job for the high scores
  * classes/tasks/PopulateHighScoresAsyncTask.php
* Run a backfill
  * [Backfill the is_admin column on the ratings table (approx 2k records)](https://quizlet.atlassian.net/browse/SEO-476)
  * Backfill would need to query Sessions for high scores by unique user and mode pair?
* Update WebSetsController to get starred high scores from the table

---
For SRE Ticket
* PRODDB ticket
  * Summarize what you are trying to accomplish with this change and how it contributes to the solution.
  * Schema patch SQL statement
  * How data is to be inserted
  * How data is to be queried
  * Expected system loads
  * Fields that should be used as indices
  * Approximate number of rows in the tab
* Post a link to the open ticket in Slack #prod so that an SRE can claim it.


Paul's patch sql
```
ALTER TABLE ratings 
	ADD `is_user_admin` tinyint(1) unsigned DEFAULT 0 NOT NULL,
	ADD INDEX is_user_admin (`is_user_admin`);
```