# Harvest-for-Salesforce by joeferraro - dia.flavour

Timetracking was something we - as a team - sucked horribly for a long, long time. As a Salesforce implementation, we even went to the depths of filing Google Sheets. Being the cloud alter-ego of Excel, Google Sheets is the Devil's nerve-wracking little brother. 

Eventually, we found Harvest (harvestapp.com) which
* is fairly cheap
* covers a sufficient amount of our requirements
* is fairly well documented
* has decent App for Desktop and Mobile
* has quite a good API 
* that has been implemented by MavensMate's Joe Ferraro an age ago.

Harvest even has a sibling called Forecast that integrates ressource planning, and there we had a deal.

Now - these nice timecards have to fly into Salesforce. We thought of exporting to excel, then importing to Salesforce, and... no. Not again.

So I decided to start my own after hours project for the greater good of my team. Here's an up-to-date, test-covered release candidate of Joe's Harvest-for-Salesforce. Happily built with MavensMate :)