## We've moved! Please visit our [new wiki](https://packagecloud.atlassian.net/wiki/display/ENTERPRISE/Documentation+Home) and update your bookmarks.

## Recommended Settings

We recommended the following setup for [Amazon RDS](https://aws.amazon.com/rds/):

  * Size: `db.m3.large`

  * Performance: `500` to `1000` IOPS (SSD)

  * Storage: `100` to `300` GB

  * Version: MySQL `5.5.x` (`5.5.41` is latest as of writing) *Note: AuroraDB should also work, but is untested at this time.*

  * Multi AZ: `Enabled`

  * Backups: `Enabled`
