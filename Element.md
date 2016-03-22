**Understanding Element**

The concept of element can be a little foreign. People seldom talk about elements when discussing HL7 V2 messages tending to only refer to fields. Yet, element is a defined concept in the HL7 V2 standards and is required in a semantic expression to unequivocally locate data in an HL7 message.

In general conversation, people will say things like this: 
>"The patient's national identifier can be found in the PID segment, field three, the second repeat." 

While this is fine for humans it is not so good for a syntax. The problem with this statement is that it implies that a field has repeats and that those repeats are fields, which further implies that those repeated fields can also have more repeating fields, and on and on. This is simply not true for HL7 V2 messages.

To resolve this you need to understand the concept of 'Element'. An element contains many repeating fields and fields only contain components which in turn contain sub-components, which in turn contain content. Let's look at an example.                


#####Below is a very simple segment, notice it was three elements.***
 
![Example 1](https://github.com/angusmillar/PeterPiper/blob/Development/Documentation/Images/ElementSegmentImage.png)


#####We now expanded the example by adding four field repeats into the first element.

![Example 2](https://github.com/angusmillar/PeterPiper/blob/Development/Documentation/Images/ElementRepeatImage.png)

#####Now we demonstrate how to access the field repeats.
Notice in the syntax below there are two different ways to access the first repeat in the element. The rule for the ```Field()``` method is that it always returns the first repeat within an element. Yet, if the field repeat you require is not the first repeat then you must reference it via the ```Element()``` method followed by the ```Repeat()``` method specifying which repeat you want.

![Example 3](https://github.com/angusmillar/PeterPiper/blob/Development/Documentation/Images/ElementAccessImage.png)




**Create a new Element**

```C#
  //Remember to include the following using statement at the top of you source file.
  using PeterPiper.Hl7.V2.Model;

  //Create a new empty element instance and then set its content
  var oNewElement = Creator.Element();
  oNewElement.AsString = "This is an element";

  //Or, provide the content as you create
  oNewElement = Creator.Element("This is an element");      

  //Or, create with some not so basic content
  oNewElement = Creator.Element();
  oNewElement.

"This is field in an element~This is field two in an element~This is field three in an element"      

  //Or, create with some not so basic content
  oNewElement = Creator.Element("This is component one in field one of an element^This is component two in field one of an element");      



```