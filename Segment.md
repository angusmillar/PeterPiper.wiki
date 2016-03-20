
**Create a new Segment**
```C#
//Remember to include the following using statement at the top of you source file.
using PeterPiper.Hl7.V2.Model;

//Create a new OBX segment instance as follows:
//example: OBX|1|NM|^^^HB^Haemoglobin^GOODLAB||145|g/L^^ISO+|130-180||||F|||201504100930+1000
var oNewOBXSegment = Creator.Segment("OBX");
oNewOBXSegment.Field(1).AsString = "1";
oNewOBXSegment.Field(2).AsString = "NM";
oNewOBXSegment.Field(3).Component(4).AsString = "HB";
oNewOBXSegment.Field(3).Component(5).AsString = "Haemoglobin";
oNewOBXSegment.Field(3).Component(6).AsString = "GOODLAB";
oNewOBXSegment.Field(5).AsString = "145";
oNewOBXSegment.Field(6).Component(1).AsString = "g/L";
oNewOBXSegment.Field(6).Component(3).AsString = "ISO+";
oNewOBXSegment.Field(7).AsString = "130-180";
oNewOBXSegment.Field(11).AsString = "F";
oNewOBXSegment.Field(14).AsString = "201504100930+1000";
      
//Or, even just create it by parsing the whole segment as a raw string, like this
var oNewOBXSegment = Creator.Segment("OBX|1|NM|^^^HB^Haemoglobin^GOODLAB||145|g/L^^ISO+|130-180||||F|||201504100930+1000");

```

**Access parts of a Segment**

```C#
//Parse a whole message into the object model from a string 
string MessageExample = "<This would be a HL7 V2 Message with many OBX segments>"
var oHL7 = Creator.Message(MessageExample);

//Access parts of the OBX segment
string TheResult = oHL7.Segment("OBX").Field(5).AsString;
string TheResultUnitType = oHL7.Segment("OBX").Field(6).Component(3).AsString;

```

**Locate a Segment**

Notice in the example above we did not specify which OBX segment we required. Peter Piper will always default to the first segment of the type asked for starting from the top of the message. Below we will look at other ways to select the desired segment when there are many of the same type present. 

*Our example message will be as follows:*
```
MSH|^~\&|GOODLIS|GOODLAB|EMR|GOODHOSP|20150411102500+1000||ORU^R01^ORU_R01|300000000-1|P|2.4|||AL|NE|
PID|1||1000003^^^GOOHOSP^MR||PatientSurname^PatientFirstname||194506241031|M|||Unit 1^111 Good Street^Brisbane^^4000^AUS^H||^PRN^PH^^^^93235615|^WPN^CP^^^^0414778341
PV1|1|O
ORC|RE|300001|15100003-330001|3|CM||||201504100800+1000|||DFTR^DrBSurname^DrOrdering^^^Dr^^^GOODLIS||^WPN^PH^^^^0893412041|201504100730+1000
OBR|1|300001|15100003-330001|^^^FBE^Full Blood Count^GOODLIS|||201504100930+1000|||||||201504101100+1000||DFTR^DrBSurname^DrOrdering^^^Dr^^^GOODLIS|^WPN^PH^^^^0893412041|||||201504101115+1000||HM|F||^^^201504100800+1000^^RT|||||8003615833340784&Howser&Kara&&&Dr&&&AUSHIC
OBX|1|NM|^^^HB^Haemoglobin^GOODLAB||145|g/L^^ISO+|130-180||||F
OBX|2|NM|^^^RCC^Red Cell Count^GOODLAB||5.30|x10\S\12/L^^ISO+|4.50-6.50||||F
OBX|3|NM|^^^HCT^HCT^GOODLAB||0.43|L/L^^ISO+|0.40-0.54||||F
```
***The Code:***

```C#
//Parse a whole message into the object model from a string
 
//Parse the message
string MessageExample = "<This would be the example HL7 message from above>"
var oHL7 = Creator.Message(MessageExample);

//Setup some string variables to populate. 
//We will get the Haemoglobin's result value and the HCT's normal range.
string TheHaemoglobinResultValue = string.Empty;
string TheHctNormalRangeValue = string.Empty;

//Check there are more then zero OBX Segments in our message
if (oHL7.SegmentCount("OBX") > 0)
{
  //Obtain a reference to the Segments we are interested in
  var oOBXHemaglobin = oHL7.SegmentList("OBX").SingleOrDefault(x => x.Field(3).Component(4).AsString == "HB");
  var oOBXHct = oHL7.SegmentList("OBX").SingleOrDefault(x => x.Field(3).Component(4).AsString == "HCT");

  //Get the values we are interested in from the Segments.
  //I also check we actually found the segment with a check for null.  
  if (oOBXHemaglobin != null)
    TheHaemoglobinResultValue = oOBXHemaglobin.Field(5).AsString;
  
  if (oOBXHct != null)  
    TheHctNormalRangeValue = oOBXHct.Field(7).AsString;

  //Although not as useful we can also locate a segment via its zero base index in the message
  //This gets the sixth segment
  oOBXHemaglobin = oHL7.Segment(5);

  //This gets the seventh segment
  oOBXHct = oHL7.Segment(7);

  //Or we could get the list of all the OBX segments and locate via the index in the list
  oOBXHemaglobin = oHL7.SegmentList("OBX")[1]; 
  oOBXHct = oHL7.SegmentList("OBX")[3]    

  //Or finally, you could iterate all segments looking for what you want
  for (int i = 0; i < oHL7.SegmentCount(); i++)
  {
    if (oHL7.Segment(i).Code == "OBX")
    {
      if (oHL7.Segment(i).Field(3).Component(4).AsString == "HB")
      {
        TheHaemoglobinResultValue = oHL7.Segment(i).Field(5).AsString;
      }
    }
  } 

  //Although of all these, I find the first example the most flexible and useful 
}

```