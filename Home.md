# Introduction

At its most basic level the Browser Capabilities Project (also known as _browscap_ or _BCP_) maintains and offers free downloads of a browscap.ini file.

Browscap.ini is, as the filename might indicate, a browser capabilities database. It's essentially a list of all known browsers and bots, along with their default capabilities and limitations.

The combination of functions built into web scripting languages like [PHP](http://www.php.net/) and [ASP](http://en.wikipedia.org/wiki/Active_Server_Pages), plus the browscap.ini itself provides a way to more easily customize content for a specific visitor's web browser. Not everyone uses the same browser, and not all browsers behave the same way, but by using this combination you can create web pages that adapt to the default capabilities of most web browsers.

# History

Microsoft had a good idea when they created browscap.dll and browscap.ini to use for browser identification in conjunction with their web server products.

In theory, someone at Microsoft would routinely update the browscap.ini file and make it available to its customers. As a result web developers would all have reliable and accurate browser identification in order to know exactly what features the client's browser supports by default, and analytics people would have the data they need to better interpret website usage patterns.

Sadly, Microsoft itself never made any attempt to keep the file up to date. Instead they outsourced the updates to a third-party who charges for them.

During the mid to late 1990s there was a brief wellspring of volunteers who did a good job of maintaining various browscap.ini files for awhile. Over the years though all of those sites have disappeared for various reasons ranging from a lack of time, to a loss of interest, to unaffordable bandwidth fees; even with abuse mitigation procedures in place our monthly bandwidth usage is still measured in terabytes. The Browser Capabilities Project though is still here and continues to see record numbers of downloads of _the files_.

# The Future!

The Browser Capabilities Project is currently undergoing a complete ground-up rewrite from it's humble VB6 application beginnings into a new PHP project which is being done completely openly on GitHub.

At the moment, a prototype of the new tool is being written over on the [asgrim/browscap](https://github.com/asgrim/browscap) repository, and contributions are more than welcome.

# Active Maintainers

To ensure the future of BCP, there are now several maintainers:

* [R. Moose](https://github.com/radmoose)
* [James Titcumb](https://github.com/asgrim)
* [Joshua Estes](https://github.com/JoshuaEstes)

None of this would be possible without the help of Gary Keith, who was the sole long-term maintainer previously.

# Browscap Tool Commands

* [[Build Command]] - used to build the various generated files
* [[Diff Command]] - compare two INI files, regardless of order or format

# RFC List

* [[RFC-SourceFileFormats]]
* [[RFC-GeneratedFileFormats]]
* [[RFC-Schema]]
* [[RFC-Capabilities]]