# Infrastructure
Several different tools are required in order to achieve the project objectives
+ project page: 
+ source revision control software to enable distributed access and development
+ issue tracking
+ data storage

## Project web page
The stable URL should be www.dbdt.org, which is currently an alias (CNAME) for bjackel.github.io/dbdt, but this may be subject to change.

Configuration notes: set up CNAME on registrar, add CNAME file to gh-pages

TBD - dbdt.ca has also been purchased, should redirect to dbdt.org

## Revision Control
A GitHub repository bjackel.github.io/dbdt was set up in February 2015, may be subject to major changes up to April 2015.

Configuration notes: publicly readable but not world writable

## Issue Tracking
Some mechansism is required for interested users to identify problems and submit feature requests.  The GitHub "issue" tools should be sufficient for our needs

## Data Storage
GitHub does not currently specify storage caps

 https://help.github.com/articles/what-is-my-disk-quota/

but presumably there is some upper limmit.  For larger data files we have created an Amazon S3 "bucket" which has been set up as per

 http://docs.aws.amazon.com/AmazonS3/latest/dev/HostingWebsiteOnS3Setup.html

with CNAME alias

 data.dbdt.org

presently broken, need to identify why, until then use 

 http://dbdt.s3-website-us-west-2.amazonaws.com/

Note: dBdt relies entirely on data provided by other researchers.  These primary data should be obtained directly from the data providers.