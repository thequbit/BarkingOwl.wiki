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