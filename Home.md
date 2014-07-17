Welcome to the BarkingOwl wiki!

###About###

BarkingOwl is a set of tools packaged in a library that focus on finding different document types on websites (such as PDFs, DOC, XLS, TXT, HTML, etc).  The library is made up of two primary parts: the Scraper and the Dispatcher.

The BarkingOwl Scraper is the core of the system, and does most of the hard work.  There is an extension to the Scraper called the ScraperWrapper that allows for the Scraper to broadcast messages to a AMQP bus.  The Scraper can be used as a stand-alone tool, or can be used via the ScraperWrapper in a message bus topology.

The Dispatcher takes in a list of URLs and dispatches them to available Scrapers waiting on the AMQP bus.  The dispatcher can run in a number of modes including 'broadcast all once' and 'broadcast each at an interval'.

###Scraper###

The Scraper requires a small amount of information to start scraping a target URL.  Here an example
of what a URL payload may look like:

    url = {
        'targeturl': targeturl,               # the root url to be scraped
        'title': title,                       # a title for the URL
        'description': descritpion,           # a description of the url
        'maxlinklevel': maxlinklevel,         # the max link level for the scraper to follow to
        'creationdatetime': creationdatetime, # ISO creation date and time
        'doctype': doctype,                   # the text for the magic lib to look for (ex. 'application/pdf')
        'frequency': frequency,               # the frequency in minutes the URL should be scraped
        'allowdomains': [],                   # a list of allowable domains for the scraper to follow
    }

Note that not all of the above fields are required by the Scraper.

Required Fields:

    targeturl
        This is a required field.  This holds the URL that the Scraper should start looking for 
        documents on.  The URL should be formatted as htttp://thedomain.com/.  Note that http,
        https, and ftp are all supported.  You can also specify a non-root domain such as
        http://thedomain.com/zeedocs.html.

    doctype
        This is the document type that you are looking for on the target URL.  

The Scraper (currently) runs in it's own thread and allows for call-backs when events occur.  The 
current events supporter are:

    finished
        The finished call back is called when the scraper has finished scraping the target url.

    started
        This call back is called when the scraper begins scraping the target url.  This is useful
        when the Scraper is being used by the ScraperWrapper so everyone listening on the message 
        bus knows that the Scraper is currently busy.

    broadcastdoc
        The broadcastdoc call back is called when the Scraper finds a document of the type that it is
        looking for.  This is also used by the ScraperWrapper to broadcast the information about the
        document to the message bus.


    