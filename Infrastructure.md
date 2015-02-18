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

### Google Analytics
Presumably GitHub will track repository and Wiki access, but what about the dbdt.org page?
This seems like a good excuse to try Google Analytics.


Tracking ID
UA-59912605-1
Website tracking

This is the Universal Analytics tracking code for this property. To get all the benefits of Universal Analytics for this property, copy and paste this code into every web page that you want to track.

    <script>
      (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
      (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
      m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
      })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

      ga('create', 'UA-59912605-1', 'auto');
      ga('send', 'pageview');
 
    </script>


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