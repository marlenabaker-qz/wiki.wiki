# Summary of Work

* Work with SRE on PRODDB ticket
* Implement schema update
* Work with SRE to roll out schema update
* Update `PopulateHighScoresAsyncTask.php`
* Run backfill to populate column for existing high scores and `selected_only` high scores
* Update WebSetsController to use the `high_scores` table for `starred` high scores

***

# Research
* Add column to table to flag a score as 'starred'
  * [High Scores Table](https://quizlet.atlassian.net/wiki/spaces/ENG/pages/208764929/High+Scores+Table)
  * [SEO Add is_admin column to the ratings table](https://quizlet.atlassian.net/browse/SEO-475)
  * [How To Deploy a Production Schema Patch](https://quizlet.atlassian.net/wiki/spaces/P/pages/28278938/How+To+Deploy+a+Production+Schema+Patch)
  * PRODB Ticket
    * [PRODDB Schema update for 'ratings' table](https://quizlet.atlassian.net/browse/PRODDB-128)
  * Dev work to update table
    * [Updated YAML file PR](https://github.com/quizlet/quizlet-shared-config/pull/758)
    * [Generated files update PR](https://github.com/quizlet/quizlet-web/pull/28006)
* Update the cron job for the high scores
  * classes/tasks/PopulateHighScoresAsyncTask.php
  * [SEO Update the logic when storing a rating that sets the value of the is_admin flag in the ratings table](https://quizlet.atlassian.net/browse/SEO-477)
* Run a backfill
  * [Backfill the is_admin column on the ratings table (approx 2k records)](https://quizlet.atlassian.net/browse/SEO-476)
  * Backfill would need to query Sessions for high scores by unique user and mode pair with 'selected_only = true'
  * Safe to assume all existing records are false?
* Update WebSetsController to get starred high scores from the table


***

# For SRE Ticket
* PRODDB ticket
  * Summarize what you are trying to accomplish with this change and how it contributes to the solution.
    * In order to reduce load on QSessions, we are updating this table to handle 'selected_only' scores. This will allow us to double the calls moved to this table rather than sessions. 
  * Schema patch SQL statement: `ALTER TABLE high_scores ADD `selected_only` tinyint(1) unsigned DEFAULT 0 NOT NULL`
  * How data is to be inserted
    * With a chron job
  * How data is to be queried
    * With each query to fetch the users' high scores
  * Expected system loads
  * Fields that should be used as indices
    * none?
  * Approximate number of rows in the table
* Post a link to the open ticket in Slack #prod so that an SRE can claim it.


Paul's patch sql
```
ALTER TABLE ratings 
	ADD `is_user_admin` tinyint(1) unsigned DEFAULT 0 NOT NULL,
	ADD INDEX is_user_admin (`is_user_admin`);
```