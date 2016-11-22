## We've moved! Please visit our [new wiki](https://packagecloud.atlassian.net/wiki/display/ENTERPRISE/Documentation+Home) and update your bookmarks.

*NOTE*: The changes summarized here are affecting only packagecloud:enterprise from release to release. Changes affecting the packagecloud.io website are not reflected below.
# 1.0.45 (released November 22, 2016)

### New Features

* Support for external Redis
* [Moved the enterprise documentation to a new home](https://packagecloud.atlassian.net/wiki/spaces/ENTERPRISE)

# 1.0.44 (released November 14, 2016)

### Bug fixes

* Extremely long package descriptions are now truncated before save

* Fixes `gpg.key` URL in Proxy Configuration

# 1.0.43 (released November 4, 2016)

### New Features

* New architectures for RPM: `cortexa9hf_vfp_neon`, `snarc_soca9`

* New architectures for Debian: `arm64`

* [SBT and Scala support](http://blog.packagecloud.io/eng/2016/08/22/sbt-snapshot-deploys-and-fatjar-support/)

* [Acquire-by-hash support for APT repositories](http://blog.packagecloud.io/eng/2016/09/27/fixing-apt-hash-sum-mismatch-consistent-apt-repositories/). You can take advantage of this feature right away using our back ported APT clients for `ubuntu/precise` and `ubuntu/trusty`, see our post for details: http://blog.packagecloud.io/eng/2016/10/17/apt-by-hash-backport-ubuntu-trusty-precise/

* [OpenSuse support (zypper)](http://blog.packagecloud.io/eng/2016/10/17/support-for-zypper-opensuse-suse-enterprise/)

* Yocto Linux support (Poky)

### Bug fixes

* Better error handling during uploads
* Python repositories are now reindexed when renamed




# 1.0.42 (released October 17, 2016)

### New Features

* Minor tweaks to better support http/https proxying, such as when using Amazon Elastic Load Balancer.

# 1.0.41 (released October 5, 2016)

### Bug fixes

* Skip the on-boarding process for users listed in `users.yml` that aren't already in the database by adding `action: 'delete'` to individual the user entry.

# 1.0.40 (released September 22, 2016)

### Bug fixes

* Upgraded openssl to 1.0.1u, addressing [CVE-2016-6304](https://www.openssl.org/news/secadv/20160922.txt).

# 1.0.39 (released August 10, 2016)

### New features

* Added a dialog for creating master tokens and read tokens from the web UI.

### Bug fixes

* Fixed a bug preventing certain RubyGem packages from being uploaded.
* Fixed a bug preventing certain RubyGem packages from being deleted.

# 1.0.38 (released August 3, 2016)

### New features

* Java JAR support added.
* Repository pages can now have markdown READMEs.
* Package dependencies are now returned for each package when using the package show API.
* Statistics API URLs are now returned for each package when using the package show API.
* Allow the log level to be adjusted to prevent excessive logging. The default log level has been set to 'error' unless otherwise specified with `packagecloud_rails['log_level']` in `/etc/packagecloud/packagecloud.rb`.
* Add support for Linux Mint 18.
* Add support for Fedora 24.
* Add support for the ppcel64 architecture for Debian packages.

### Bug fixes

* Fix rendering of package descriptions
* Fix bad query that occasionally caused MySQL deadlock errors when marking packages as being indexed.
* When a user on packagecloud:enterprise is disabled, all collaborations that user had are now deleted.
* Allow python wheels with periods in the name to be uploaded.
* Fix handling of ARM-architecture RPM packages.
* Strip 4-byte UTF-8 characters from description fields to prevent a MySQL error on insertion.
* Debian packages with unknown architectures are now rejected.

# 1.0.37 (released May 10, 2016)

### Performance improvements

* Performance improvement for Debian package indexer. Reindex times are significantly reduced for large (> 2000 package) repositories.
* Improve performance of all package servers. The latency between making a request for a package via `apt-get`, `yum install`, `pip install`, and `gem install` and receiving a 302 has been reduced by 40-60%.
* Improve performance of RPM indexer significantly. Repositories with large numbers of packages (> 2000 packages) will have the most noticeable speed increase.

### New features
* Search was rewritten from the ground up to be much faster and easier to use.
* Added a badge to repository pages to indicate if a package is currently being indexed. Once the package is indexed, the badge disappears.
* Added an "indexed" attribute to package API results.
* Added "download_url" to package API results.
* Added a delete button to package pages.
* Enabled SHA256 GPG signatures for Debian Wheezy and above (previously was only Debian Jessie and above).

### Bug fixes
* Fix some broken javascript includes preventing certain front end panels from displaying properly
* Fix a bug in the RPM indexer where noarch RPM would queue a reindex of the SRPM packages.
* Fix authentication bug for the RubyGems dependency API. This (and only this) endpoint must be accessible with read tokens and not normal API tokens so that bundler can properly use the endpoint.
* Fix a small bug for APT Empty Indexes.

# 1.0.36
* [Updates OpenSSL to 1.0.1t](https://www.openssl.org/news/secadv/20160503.txt)


# 1.0.35
* Add repository collaborations to new and existing users by passing a list of repository paths (`:user/:repo`) to a user entry in the users seed file `/etc/packagecloud/users.yml`:

```
users:
   - { email: 'tester@test.com', name: 'tester', password: 'encrypt_me', collaborations: ['user/repo'] }
```


# 1.0.34
* Fix `reindex_debs` rake task (additional specs were added to prevent future breakage of this task)
* Fix a very rare bug when rending RPM Package details pages 

# 1.0.33
* Embedded install instructions
* Better error messages for web uploads
* Display checksums on package pages
* Remove XZ support (see the [Release Notes](https://github.com/computology/enterprise-docs/wiki/Release-Notes))
* Add SHA256 GPG signatures for recent Ubuntu and CentOS distributions
* Allow users to remove themselves as collaborators from repositories
* Fix a race condition in the Debian indexer for packages with architecture type all
* Support RubyGems dependencies API endpoint
* Added support for S3 Transfer Acceleration (see the [S3 guide](https://github.com/computology/enterprise-docs/wiki/S3))
* Ruby bumped to 2.1.9 with back-ported patch to avoid [rare segmentation faults](https://bugs.ruby-lang.org/issues/12308)

# 1.0.32
* Fix timezone SQL table import bug affecting new installs (upgrades are unaffected).
* Fix typos in config and users.yml files.

# 1.0.31
* Cosmetic changes for displaying long package descriptions, additional package info (like size),
  website footer, page tiles, and more.
* Stats API for getting download stats and repository installation stats and docs.

# 1.0.30
* Updates openssl to 1.0.1s (https://www.openssl.org/news/secadv/20160301.txt)

# 1.0.29
* Python support

# 1.0.28
* CentOS 6 support
* Fixes bug around mysql not starting up if mysql was already installed on host vm (in some cases)

# 1.0.27
* Updates openssl to 1.0.1q (https://www.openssl.org/news/secadv/20151203.txt)

# 1.0.26
* Fixes regression introduced in 1.0.25 for private source file downloads

# 1.0.25 (yanked)
* Support for storing packages and repository metadata on the local hard disk instead of AWS S3
* Add support for Elementary OS
* Fix bug for subdomain in private repository bundler install scripts

# 1.0.24

* Add Bundler tab to install page
* Fix rubygem installation scripts for private repos
* Safeguards to prevent partially downloaded install scripts from running

# 1.0.23

* Fix a bug in the Fog library preventing users from issuing HEAD requests
* Rearrange Debian package indexer to avoid race condition for packages with architecture type 'all'
* Add Ubuntu Wily support
* Add LinuxMint support
* Add Raspbian support
* Add mirroring information to repository pages
* Several updates to install bash script, remove hostname use for public repos, provide os overrides
* Update the manual install instructions to make them easier to read and follow
* Fix minor bug in web-based package upload

# 1.0.22

* Add tcmalloc - reducing the memory use baseline by approximately 20%
* Refactor and reorganize most of the javascript code in the app
* Performance improvement for buffering large packages (> 350 mb)
* Performance improvement for processing and storing data about large packages (> 350mb)
* More error checking when generating config files used by installation scripts

# 1.0.21

* Fix NGINX route to prevent certain APIs from hitting the non-API worker processes
* Pass through NGINX read timeout variable so users can adjust as needed
* Update disallowed username list
* Modify repository deletion to not queue a reindex
* Minor performance enhancements in libraries that process Debian and RPM packages

# 1.0.20

* Modify enterprise installer to deal with fixing permissions on previous installations of enterprise
* Add a set of bootstrap tasks to separate database creation and installation

# 1.0.19

* Fix bug in background delete jobs
* Add buildkite documentation

# 1.0.18

* Bump openssl version

# 1.0.17

* Fixed some logging bugs affecting background job processing
* Fix minor permissions bug during enterprise installation
* Refactor background delete job
* Add additional packagecloud-ctl commands for queue status and deletion
* Bump openssl version
