## We've moved! Please visit our [new wiki](https://packagecloud.atlassian.net/wiki/display/ENTERPRISE/Documentation+Home) and update your bookmarks.

## See our new [step-by-step High Availability Guide!](https://packagecloud.atlassian.net/wiki/pages/viewpage.action?pageId=15269949)

~~~# Recommended High-Availability setup~~~

~~~For a high availability setup, we recommend 2 frontend servers: an "active" one taking traffic, and another, "passive" one for hot-swap. Both configured to use the same [RDS](RDS)  database and [S3](S3) for [Repository Storage](Repository-Storage).~~~

~~~*Warning: Because of the embedded job queue, only a single "active" packagecloud.io frontend can be receiving pushes at any given time (reads are fine). Running multiple frontends at once can lead to repository corruption. *~~~
