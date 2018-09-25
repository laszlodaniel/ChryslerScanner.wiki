The scanner uses data packets to communicate with the outside world. These packets are multi-functional. You can either talk to the scanner or one of the supported buses (CCD/SCI) with the message inserted in the payload. By default a byte-based approach is used.

![](https://chryslerccdsci.files.wordpress.com/2018/09/github_wiki_table_01.png)

This packet starts with 0x33 as the SYNC byte. For future compatibility this should be changed to a less common ASCII character when the communication is using another text based messaging protocol (like the Hayes AT-commands). This character-based approach is readable by humans and more user friendly.

Let's look at the components of this message:
* **SYNC** byte: fixed value at the beginning of every packet,
* **LENGTH** bytes: number of bytes following until the **CHECKSUM** byte is reached (minimum size is 2),
* **DATA CODE** byte: contains the source/target of the packet and broadly describes the contents,
* **SUB-DATA CODE** byte: describes the packet further if needed,
* **PAYLOAD** byte(s): arbitrary data can be stored here within a size limit (precisely 1018 bytes), can be omitted,
* **CHECKSUM** byte: every byte after the SYNC byte is summed and the lower byte of the result is kept here as error detection.

There's not much to say about the **LENGTH** bytes. Always two bytes, no more than $03 $FA and no less than $00 $02. In this example the size is 6 bytes. We can conclude that there are 4 **PAYLOAD** bytes in it. What they mean is a mystery right now.

The **DATA CODE** byte however contains three important properties of the packet merged into 8 bits.

![](https://chryslerccdsci.files.wordpress.com/2018/09/github_wiki_table_02.png)

The rest of the lower 4 bits describe the DC command that gives an overview on the packet which as of now is the following:
* 4b0000 ($00): Reboot scanner
* 4b0001 ($01): Handshake request
* 4b0010 ($02): Status report request
* 4b0011 ($03): Change scanner settings
* 4b0100 ($04): General request to the scanner
* 4b0101 ($05): General response from the scanner
* 4b0110 ($06): Send message to the CCD/SCI-bus
* 4b0111 ($07): Send message(s) repeatedly to the CCD/SCI-bus
* 4b1000 ($08): Stop message flow to the CCD/SCI-bus
* 4b1001 ($09): Message forwarded from the CCD/SCI-bus
* 4b1010 ($0A): Run self-diagnostics
* 4b1011 ($0B): Create scanner settings backup
* 4b1100 ($0C): Restore scanner settings
* 4b1101 ($0D): Restore default scanner settings
* 4b1110 ($0E): Debug
* 4b1111 ($0F): OK/ERROR

***
