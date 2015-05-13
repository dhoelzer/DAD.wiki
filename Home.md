Welcome to the DAD wiki!

![DAD Dashboard](http://auditcasts.com/dad.tiff)
DAD has undergone some really substantial changes in the last few months.  It went from being an absolutely mess of PHP, Java, Perl and JavaScript to being almost entirely Ruby on Rails.  Of course, there's still some JavaScript in there and I have not yet gotten around to rewriting the syslog listener as a Ruby script, but that's coming soon.  As of May, 2015, DAD is able to hit sustained insert rates of more than 200 events per second on a small 16 gig development server.

More than anything else I decided to get this Wiki running to start documenting useful jobs that DAD is great for searching for and alerting on.  Bear in mind that the software is absolutely, unequivocally, Alpha software at the moment.  For example, even though I have the entire rights and user management system sitting in a directory, I have violated my own standards for getting that incorporated first in favor of some fast functionality.  What this means is that DAD is likely rife with vulnerabilities, and I know it.  Frankly, you have the ability to jam Ruby code right into it as an automated job so I'm not too worried just yet. :)

Anyway, what you're likely most interested in for the moment are example jobs:

[[Example Jobs]]