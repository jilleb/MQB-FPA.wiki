Place the template in %UserProfile%\Documents\SweetScape\010 Templates\Repository

* Open up the XML-file that holds the FPA-dataset. Usually that would be in ODIS or VCP format.

![](https://github.com/jilleb/MQB-FPA/blob/main/images/xmldata.png?raw=true)


* Copy the raw data, which is usually the data underneath startaddress 0x0000B8, to clipboard.
* Go to 010 editor, open a new document and set it to hex-mode:

![](https://github.com/jilleb/MQB-FPA/blob/main/images/editashex.png?raw=true)

* Paste from hex:

![](https://github.com/jilleb/MQB-FPA/blob/main/images/pastefromhex.png?raw=true)


* The 0x00-shaped hex data is now pasted into the hex view. If you see 0x00-shaped ASCII on the right side of your screen, you didn't paste as hex text.

![](https://github.com/jilleb/MQB-FPA/blob/main/images/rawhex.png?raw=true)


* Run the template on this document.

![](https://github.com/jilleb/MQB-FPA/blob/main/images/runtemplate.png?raw=true)


* Data will now be marked with various colors. Green = known and verified meaning, yellow = possible meaning, red = unknown. Blue = data for hybrid cars.

![](https://github.com/jilleb/MQB-FPA/blob/main/images/markeddata.png?raw=true)

* The variables view will show data in some structured way:

![](https://github.com/jilleb/MQB-FPA/blob/main/images/variables.png?raw=true)


* And the output console shows a summary of the data inside this dataset:

![](https://github.com/jilleb/MQB-FPA/blob/main/images/output.png?raw=true)



You are now ready to investigate what's inside the file, make changes and have fun!

