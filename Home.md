Welcome to the DAD wiki!

# Update: April 7, 2016
The first pass at moving from tracking positions to tracking hunks has been hugely successful. With absolutely no optimizations on a dev instance running in a vagrant I'm getting double the insert rates that I get on my production server with 192 gigs of RAM!

Another nice side effect is that I'm now effectively storing the *exact* log message in every case rather than a somewhat massaged copy. To avoid creating yet another join I'm storing the hunks in a string at the moment and then looking them up. We'll see if that proves to be a bad decision when we're looking at billions of events.

The transition went so smoothly that it has me very suspicious. I'll be poking and prodding at it over the next few days and add in an insert cache for the hunks before I push the code up.

# Important Note
Please note that over the past week I've been making a large number of improvements for efficiency of inserts. This has lead to a decision to fundamentally change how events or currently stored.  Committed changes over the past week have doubled insert performance. The planned shift in the architecture is expected to increase that by at least 500%.  Additionally, the adjustments will improve display, searching and correlation performance by an estimated 10,000%, though I might be too optimistic there.

This change will fundamentally change how events are stored, eliminating the positions table and related fields. The best advice would be to begin storing text logs long term now for reimportation when the changes are made. To this end, the automatic deletion of processed logs after 24 hours has been disabled in the log importer.
# End Notice

![DAD Dashboard](http://auditcasts.com/dad.tiff)
DAD has undergone some really substantial changes in the last few months.  It went from being an absolutely mess of PHP, Java, Perl and JavaScript to being almost entirely Ruby on Rails.  Of course, there's still some JavaScript in there and I have not yet gotten around to rewriting the syslog listener as a Ruby script, but that's coming soon.  As of May, 2015, DAD is able to hit sustained insert rates of more than 200 events per second on a small 16 gig development server.

More than anything else I decided to get this Wiki running to start documenting useful jobs that DAD is great for searching for and alerting on.  Bear in mind that the software is absolutely, unequivocally, Alpha software at the moment.  For example, even though I have the entire rights and user management system sitting in a directory, I have violated my own standards for getting that incorporated first in favor of some fast functionality.  What this means is that DAD is likely rife with vulnerabilities, and I know it.  Frankly, you have the ability to jam Ruby code right into it as an automated job so I'm not too worried just yet. :)

Anyway, what you're likely most interested in for the moment are example jobs:

[[Example Jobs]]