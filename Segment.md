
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
      
//Or, even just create it by parseing the whole segment as a raw string, like this
var oNewOBXSegment = Creator.Segment("OBX|1|NM|^^^HB^Haemoglobin^GOODLAB||145|g/L^^ISO+|130-180||||F|||201504100930+1000");

```

**Access parts of a Segment**

```C#
//Parse a whole message into the object model from a string 
string MessageExample = "<This would be a HL7 V2 Message with an OBX segment>"
var oHL7 = Creator.Message(MessageExample);

//Access parts of the OBX segment
string TheResult = oHL7.Segment("OBX").Field(5).AsString;
string TheResultUnitType = oHL7.Segment("OBX").Field(6).Component(3).AsString;

```

**Locate a Segment**
```C#
//Parse a whole message into the object model from a string 
string MessageExample = "<This would be a HL7 V2 Message with an OBX segment>"
var oHL7 = Creator.Message(MessageExample);

//Setup some string variables to populate
string TheSegmentCode = string.Empty;
string ThePatientSurname = string.Empty;

//Check the message has a PID segment
if (oHL7.SegmentCount("PID") > 0)
{
  //Create a referance to the PID segment
  var oPID = oHL7.Segment("PID");

  //What is the segment's code, (obviously its 'PID') 
  string TheSegmentCode = oPID.Code;

  //Acccess the patients surname from PID-5
  string ThePatientSurname = oPID.Field(5).Component(1).AsString;
}

if (oHL7.SegmentCount("OBX") > 0)
{
  var oOBXHemaglobin = oHL7.SegmentList("OBX").SingleOrDefault(x => x.Field(3).Component(4).AsString == "HB");
  

}

```
