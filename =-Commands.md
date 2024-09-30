[docs](https://github.com/bruno-beloff/docs/wiki) > 
[software repositories](https://github.com/bruno-beloff/docs/wiki/Software-repositories) > 
[scs_dev](https://github.com/bruno-beloff/scs_dev/wiki)
***


### Command groups
Command-line utilities within the scs_dev package fall into the following categories:

#### _**Environmental sampling**_
These utilities are used to perform environmental sampling.

* [climate_sampler](climate_sampler)
* [gases_sampler](gases_sampler)  
* [particulates_sampler](particulates_sampler)  
* [pressure_sampler](pressure_sampler)  

#### _**Device status**_
These utilities are used to sample the status of the host system.

* [disk_usage](disk_usage)
* [disk_volume](disk_volume)
* [ps](ps)  
* [psu_monitor](psu_monitor)  
* [status_sampler](status_sampler)
* [uptime](uptime)  

#### _**Device control**_
These utilities are used to control the operation of the host system.

* [control_receiver](control_receiver)  
* [interface_power](interface_power)  
* [led](led)  
* [led_controller](led_controller)  
* [modem_power](modem_power)  
* [psu](psu)  
* [scheduler](scheduler)  

#### _**Network data transmission**_
This utility is used to transmit data to another process on the local host or local area network.

* [socket_sender](socket_sender)  

#### _**Subscribing to / publishing live data**_
These utilities are used to publish and subscribe to data on either Amazon Web Services (AWS) data infrastructure.

* [aws_mqtt_client](aws_mqtt_client)

#### _**File-based data management**_
These utilities are used to store and retrieve data in comma-separated value (CSV) format, and to translate between CSV and JSON formats.

* [csv_logger](csv_logger)
* [csv_reader](csv_reader)
* [csv_writer](csv_writer)

#### _**Manipulating nodes within JSON documents**_
These utilities are used to modify JSON documents by either wrapping documents in topic-identifying tags, or accessing nodes within documents.

* [aws_topic_publisher](aws_topic_publisher)
* [aws_topic_subscriber](aws_topic_subscriber)  
* [node](node)

#### _**Device identity**_
These utilities are used to read the identity and serial number of the South Coast Science digital front-end (DFE) board, and the OPC firmware version.

* [dfe_product_id](dfe_product_id)  
* [display](display)  
