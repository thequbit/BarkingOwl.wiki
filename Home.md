Welcome to the BarkingOwl wiki!

###About###

BarkingOwl is a set of tools packaged in a library that focus on finding different document types on websites (such as PDFs, DOC, XLS, TXT, HTML, etc).  The library is made up of two primary parts: the Scraper and the Dispatcher.

The BarkingOwl Scraper is the core of the system, and does most of the hard work.  There is an extension to the Scraper called the ScraperWrapper that allows for the Scraper to broadcast messages to a AMQP bus.  The Scraper can be used as a stand-alone tool, or can be used via the ScraperWrapper in a message bus topology.

The Dispatcher takes in a list of URLs and dispatches them to available Scrapers waiting on the AMQP bus.  The dispatcher can run in a number of modes including 'broadcast all once' and 'broadcast each at an interval'.

###Scraper###

####Stand-Alone Aggregated Output####

The barkingowl scraper can be used without the AMQP message bus by importing it directly.  The absolute simplest way to use the scraper is to issue it a URL and then wait for it to get all of the documents
and have it return them as a large list of tuples:

    from barking_owl import Scraper

    # first, we need to make a Scraper object that will do the work for us
    >>> s = Scraper()

    # next we need to define a website that we want to scrape
    >>> url_data = {
        'target_url': 'http://timduffy.me/',
        'doc_types': [
            'application/pdf',
        ],
        'title': 'Tim Duffy’s Website',
        'description': "Tim Duffy’s Personal Website.",
        'max_link_level': 2,
        'creation_datetime': str(datetime.datetime.now()),
        'allowed_domains': [ 
        
        ],
    }
    
    # set the url data within the scraper
    >>> s.set_url_data( url )

    # dispatch the scraper on the target URL.  Note that this function is blocking.
    >>> data = s.start()
 
    >>> print data['documents']
    [
        {
            'url: 'http://timduffy.me/Resume-TimDuffy-20130813.pdf',
            'tag_text': 'Resume',
            'page_title': 'TimDuffy.Me',
            'page_url': 'http://timduffy.me/',
        }
    ]
   
####Stand-Alone Continuous Output####

Another way to use the scraper is to have it call a callback function each time it finds a document.  This
can be useful if sites take a long time to scrape, or you are worried about loosing connection with the 
site during the scraping session.  It is also nice to queue up documents for further processing.

    from barking_owl import Scraper
    from mylib import save_doc

    def doc_callback(document_url, _data):
        save_doc(
            url = document['url'],
            tag_text = document['tag_text'],
            page_title = document['page_title'],
            page_url = document['page_url'],
        )

    # first, we need to make a Scraper object that will do the work for us
    s = Scraper()

    # next we need to define a website that we want to scrape
    url_data = {
        'target_url': 'http://timduffy.me/',
        'doc_types': [
            'application/pdf',
        ],
        'title': 'Tim Duffy’s Website',
        'description': "Tim Duffy’s Personal Website.",
        'max_link_level': 2,
        'creation_datetime': str(datetime.datetime.now()),
        'allowed_domains': [ 
        
        ],
    }
    
    # set the url data within the scraper
    s.set_url_data( url_data )

    # we'll set a callback function that will be called each time the scrape finds a document
    scraper.set_callbacks(
        found_doc_callback = doc_callback
    )

    # tell the scrape to find all of the documents on the website of the defined type
    data = s.start()

    docs = data['documents']

    # each time a document is found, the local doc_callback() function will be called.  This function
    # will be passed the URL info about the document, as well as the scrapers _data contents.

####Messaged####

The other way to use the scraper is with the AMQP message bus.  The scrape is linked to the message bus via
ScrapeWrapper class.  The wrapper class will spin up the scraper in it's own unique thread, and then listen
for AMQP messages on the master thread.  The scraper callbacks will allow for data to be passed between 
the scraper and the message bus.

    import uuid
    from scraperwrapper import ScraperWrapper

    scraper_uid = str(uuid.uuid4())

    # first create our scraper wrapper which will connect to the local machine ('localhost'), on the
    # AMQP exchange called 'barkingowl', and broadcast it's availability to the message bus every
    # 5 seconds.
    scraper_wrapper = ScraperWrapper(
        address = 'localhost',
        exchange = "barkingowl",
        broadcast_interval = 5,
        url_parameters = None,
        uid = scraper_uid,
        DEBUG = True,
    )

    -- or --

    # additionally, you can now pass the pika URLParameters object to the ScraperWrapper instead of setting
    # the address explicitly.  Note that if the url_paramters field is a non-None value, then it
    # will be used when configuring pika.  Note 2: barking_owl.URLParameters is simply just an 
    # import of pika.URLParameters.
    scraper_wrapper = ScraperWrapper(
        address = None,
        exchange = "barkingowl",
        broadcast_interval = 5,
        url_parameters = barking_owl.URLParameters(
            'amqp://guest:guest@rabbit-server1:5672/%2F?backpressure_detection=t'
        ),
        uid = scraper_uid,
        DEBUG=True,
    )

    # next, all we have to do is start the scraper wrapper instance to start it listening on the bus and
    # responding to commands.
    scraper_wrapper.start()

    # to send a URL to the scraper, do the following

    import uuid
    from barking_owl import BusAccess

    # create an instance of BusAccess to talk to the message bus    
    bus_access = BusAccess(
        uid = str(uuid.uuid4()),
        address = 'localhost',
        exchange = 'barkingowl',
        url_parameters = None, # can use this to connect to RabitMQ with URI
        DEBUG = True,
    )

    # define a URL packet to send
    url = {
        'target_uerl': "http://timduffy.me/",
        'doc_types': [
            'application/pdf',
        ],
        'title': "TimDuffy.Me",
        'description': "Tim Duffy's Personal Website",
        'max_link_level': 1,
        'creation_datetime': str(datetime.datetime.now()),
        'allowed_domains': [
        ],
    }

    # send the URL packet to the scraper (note the scraper_uid is used)
    bus_access.send_message(
        'command': 'url_dispatch',
        'destination_id': scraper_uid,
        'message': url,
    )

    # you can send the 'global_shutdown' command to any part of the barkingowl ecosystem to stop a process
    # from running.  Note that this process may take a few seconds to complete.

###Dispatcher###

The barkingowl dispatcher only works in AMQP mode (it must be interfacing to the message bus to do anything).
Starting the dispatcher and loading URLs into it is extremely simple:

    import uuid
    from barking_owl import Dispatcher

    dispatcher_uid = str(uuid.uuid4())

    # first, create our dispatcher instance connecting to the local machine ('localhost') AMQP bus, the 
    # 'barkingowl' exchange, and load it in queued dispatch mode (self_dispatch=False).  The queued mode
    # will dispatch all of the URLs that it is given, and then sit idle until it is given more URLs.  The
    # other option is to supply a 'frequency' field within the URL dictionary and the dispatcher will
    # re-dispatch the URL every frequency seconds. (a value of 'frequency': 3600 will result in the URL
    # being dispatched every hour)
    dispatcher = Dispatcher(
        address='localhost',
        exchange = 'barkingowl',
        uid = dispatcher_uid,
        self_dispatch=False,
        url_parameters = None,
        DEBUG=True,
    )

    -- or --

    # additionally, you can now pass the pika URLParameters object to the Dispatcher instead of setting
    # the address explicitly.  Note that if the url_paramters field is a non-None value, then it
    # will be used when configuring pika.  Note 2: barking_owl.URLParameters is simply just an 
    # import of pika.URLParameters.
    dispatcher = Dispatcher(
        address = None
        exchange = 'barkingowl',
        uid = dispatcher_uid,        
        self_dispatch=False,
        url_parameters = barking_owl.URLParameters(
            'amqp://guest:guest@rabbit-server1:5672/%2F?backpressure_detection=t'
        ),
        DEBUG=True,
    )

    # create a URL dict that has the three required fields within it
    url = {
        'target_uerl': "http://timduffy.me/",
        'doc_types': [
            'application/pdf',
        ],
        'title': "TimDuffy.Me",
        'description': "Tim Duffy's Personal Website",
        'max_link_level': 1,
        'creation_datetime': str(datetime.datetime.now()),
        'allowed_domains': [
        ],
    }

    # create a list of URLs to be sent to the dispatcher (the dispatcher takes  a list of URLs, not a single
    # url to dispatch).
    urls = []
    urls.append( url )

    # set the URLs within the dispatcher to start dispatching
    dispatcher.set_urls( urls )

    # and finally, start the dispatcher listening on the message bus!
    # note: this function is blocking.  You can always issue the 'global_shutdown' command to get the 
    #       dispatcher process to exit.
    dispatcher.start()

The dispatcher will listen on the message bus for the 'scraper_available' command being sent by the 
scrapers on the message bus.  Once the dispatcher sees the command, it issues a 'url_dispatch' command
to the source_id associated with the 'scraper_available' broadcast command.  If self_dispatch=False, 
the URL will only be dispatched once.  If self_dispatch=True and there is a 'frequency' key within the
url dictionary, the URL will be dispatched that often after successful scraping occurs.

###Bus Access###

The barkingowl library also comes with a convenient method of accessing the message bus that the parts of
the barkingowl eco-system are using.  You can consume messages simply:

    import uuid
    from barking_owl import BusAccess

    def message_callback( message ):
        print message

    # first create an instance to access the bus, connecting to the local machine ('localhost') and
    # connecting to the 'barkingowl' exchange.
    bus_access = BusAccess(
        uid = uuid.uuid4(),
        address = 'localhost',
        exchange = 'barkingowl',
    )

    -- or --

    # additionally, you can now pass the pika URLParameters object to BusAccess instead of setting
    # the address explicitly.  Note that if the url_paramters field is a non-None value, then it
    # will be used when configuring pika.  Note 2: barking_owl.URLParameters is simply just an 
    # import of pika.URLParameters.
    bus_access = BusAccess(
        uid = uuid.uuid4(),
        exchange = 'barkingowl',
        url_parameters = barking_owl.URLParameters(
            'amqp://guest:guest@rabbit-server1:5672/%2F?backpressure_detection=t'
        ),
        DEBUG = True,
    )


    # set a call back function for messages
    bus_access.set_callback( message_callback )

    # start listening on the message bus
    # note: this function is blocking
    bus_access.listen()

Sending message is really easy too!

    import uuid
    from barking_owl import BusAccess

    # first create an instance to access the bus, connecting to the local machine ('localhost') and
    # connecting to the 'barkingowl' exchange.
    bus_access = BusAccess(
        my_id = uuid.uuid4(),
        address = 'localhost',
        exchange = 'barkingowl',
    )

    # send a custom message.  You can include anything you want in the 'message' key within the dictionary
    # note that you can send your command to everyone on the exchange with destination_id = 'broadcast', or
    # you can send the message to a specific entity on the bus with setting the destination_id to the 
    # unique id of the entity ( I suggest you use uuid.uuid4() for all ID's ).
    bus_access.send_message(
        command = 'my_custom_command',
        destination_id = 'broadcast',
        message = {
            'meta_data': 'dasghawbsvaevsv',
        },
    )

    # send the gloabl_shutdown message
    bus_access.send_message(
        command = 'global_shutdown',
        destination_id = 'broadcast',
        message = {},
    )