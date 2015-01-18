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
