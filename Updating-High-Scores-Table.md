* Add column to table to flag a score as 'starred'
  * [Add is_admin column to the ratings table](https://quizlet.atlassian.net/browse/SEO-475)
  * [How To Deploy a Production Schema Patch](https://quizlet.atlassian.net/wiki/spaces/P/pages/28278938/How+To+Deploy+a+Production+Schema+Patch)
  * [Update the logic when storing a rating that sets the value of the is_admin flag in the ratings table](https://quizlet.atlassian.net/browse/SEO-477)
* Update the cron job for the high scores
* Run a backfill
  * [Backfill the is_admin column on the ratings table (approx 2k records)](https://quizlet.atlassian.net/browse/SEO-476)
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