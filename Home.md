# Peter Piper Parser

## ## This documentation is still under construction 
***

> MSH|^~\&|~Peter Piper parsed a peck of pickled patients~A peck of pickled patients Peter Piper parsed~If Peter Piper picked a peck of pickled patients~Where's the peck of pickled patients Peter Piper parsed?

***

****Peter Piper is an HL7 V2 Parser for .net implemented in C#****

```C#
//Simple example:
using PeterPiper.Hl7.V2.Model;

string MyHL7V2Message = "Any HL7 V2 Message as a string";
Message oHl7 = new Message(MyHL7V2Message);

string sPatientSurname = oHl7.Segment("PID").Field(5).Component(1).AsString;

```

I have worked with HL7 V2 messaging for many years and certainly know the pain that most implementers face. Of main concern are live interfaces outputting non-standard messages. This is the norm, not the exception. Yet, the leading V2 parsers tend to be written on the premise that all messages will be standards compliant and make working with, even the slightly non-standard, messages difficult.

Petter Piper takes a different approach. With the loss of descriptive properties and concrete validation, Peter Piper gains tremendous flexibility and simplicity. This is a design trade-off that has been taken for few reasons:

* Simplicity
* Flexibility
* The majority of messages in the wild are not standard
* You are the expert and it's your job to validate as required, not the parser

Of course, in a perfect world the last point would be false, but for V2 the horse has bolted and we are left to deal with what we have; a non-perfect world. If you have spent any time in V2 messages land then you will know the phrase:
> "If you have seen one HL7 V2 interface, then you have seen one HL7 V2 interface."

So how does Peter Piper work. It deals with the very basics of HL7 V2 messages, the basic syntax of the message and not the archetypes that are then built on top of the basics. The core parts of a V2 message are:

* ***Message:*** the message as a whole
* ***Segments:*** each line in a message
* ***Elements:*** a Field that can hold many repeating fields, e.g Element = ```|this is field 1~this is field 2|```  
* ***Repeats:*** a Repeat is a single Field when there are many within an Element, as in the example above. 
* ***Fields:*** a single Field within an Element. Often when we have many Fields in an Element we call them Repeats
* ***Components:*** a Field can have many Components e.g ```|Compoent1^Compoent2^Compoent3|```
* ***SubCompoents:*** a Component can have many SubComponents e.g ```|Compoent1^SubCompoent1&SubCompoent2&SubCompoent3^Compoent3|``` 
* ***Content:*** A string can have escapes within it such as the highlighting escape ```\H\```. Content is the stuff between the escapes e.g ```|This is content 0 not highlighted\H\ this is content 1 highlighted \N\ this is content 2 not highlighted|``` 

 
    
 