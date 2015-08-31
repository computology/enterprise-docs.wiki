## Overview
The installation of `packagecloud:enterprise` requires **no** extra software
  other than a supported operating system running on a machine with at least
  2 GB of RAM. Follow the instructions listed below and be sure to have the
  following credentials available:

* AWS Credentials (AWS access key ID, AWS secret key)

* `packagecloud:enterprise` license key

* packageclod.io API token associated with the user who received the license


  If you have any questions or issues with the installation,
  please contact [support@packagecloud.io](mailto:support@packagecloud.io)

## Installation Instructions

1. Make sure you have `curl` installed on your system. It's possible
that your system doesn't come with `curl` installed by default. We use this program to install the repository that contains
`packagecloud:enterprise`, as outlined in #2.

2. Install the `packagecloud:enterprise` repository on your system.
   - Run the following bash script - [link to script](https://gist.github.com/armandocanals/0a47b468ecf112838d6e)
   - `curl -s https://3b37305fa8c18522cc7f0b66d654e971a9b52e1c4393917a:@packagecloud.io/install/repositories/computology/packagecloud-enterprise/script.deb | sudo bash`

3. Install the `packagecloud:enterprise` distribution from the repository installed in step 2.
   - `sudo apt-get install packagecloud`

4. Configure Your Installation:
   - Edit `/etc/packagecloud/packagecloud.rb` as root
     - Set the `external_url` to the url on which `packagecloud:enterprise` will be reachable. This will likely either be a subdomain or fqdn.
     - Enter your `packagecloud_rails['enterprise_license_key'|'api_token']` associated with your `packagecloud:enterprise` account.
     - Configure GPG Settings:
         - Set the value of `packagecloud_gpg['email']` to the address associated with your `packagecloud:enterprise` installation.
         - Change `packagecloud_gpg['realname'|'comment'|'expire_date'|'length']` so they are relevant to your business. Packagecloud will then generate a key for you based on these settings.
         - For custom configurations, please read the comments inside `/etc/packagecloud/packagecloud.rb` under `GPG key settings`.

     - Configure AWS Settings:
         - Set your `packagecloud_rails['aws_access_key'|'aws_secret_key']` to match your AWS credentials.
         - You are required to change the name of the `packagecloud_rails['aws_repo_bucket_name']` to a name of your choosing.
         - If you set `packagecloud_rails['aws_create_bucket']` to true please ensure your IAM user has sufficient access rights to create buckets.

5. Reconfigure `packagecloud:enterprise` with your newly configured settings:
   - Run `sudo packagecloud-ctl reconfigure`
   - *if you make changes to the `/etc/packagecloud/packagecloud.rb` file you must run the `packagecloud-ctl reconfigure` command*

## Installation Notes
- `packagecloud-ctl reconfigure` can take a few minutes on its initial run since `packagecloud:enterprise`
generates a 4096 bit private key for GPG signing purposes.

- You should be able to visit the site in a browser by visiting the fqdn of the machine (http://your-fqdn-here.com).

## Pushing a package to your own packagecloud
In order to push packages to `packagecloud:enterprise` you will need to pass some extra flags to the command line client. For example, to push to ubuntu trusty:

`package_cloud push --url http://your-fqdn-here.com --config ~/.your-config  user/repo/ubuntu/trusty  /path/to/file.deb`

## TL;DR Instructions

1. Make sure you have `curl` installed for #2.

2. `curl https://3b37305fa8c18522cc7f0b66d654e971a9b52e1c4393917a:@packagecloud.io/install/repositories/computology/packagecloud-enterprise/script.deb | sudo bash`

3. `sudo apt-get install packagecloud`

4. Edit (as root) `/etc/packagecloud/packagecloud.rb` -- you will
need to fill in the GPG key information and your AWS credentials and
bucket name. If you use IAM, make sure the user has sufficient
privileges to create buckets. You can also manually create a bucket if
you like and disable bucket creation.

5. `sudo packagecloud-ctl reconfigure`
