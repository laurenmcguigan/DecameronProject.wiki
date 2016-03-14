The rules governing our markup:

# Rule 1.  
**For coding people and places**   
Use the `<persName>` element when tagging people.   
Use the `<placeName>` element when tagging places.  

# Rule 2.  
**For coding speech**  
Use the `<q>` element to represent when a character is speaking.  
  
Attributes:  
- `@type` values  
    type="spoken"  
- `@who` values  
    who="mainChar" _for showing a main character is speaking_  
    who="minorChar" _for showing a minor character is speaking_  


# Schematron
- page breaks `<pb>` must be in chronological order
- All `<p>` elements must be in chronological order
- every div element must contain an @type attribute with a variable of "day" <em>OR</em> "story"
- Every reading (@id) after the hashtag for persName must match an xml:id defined in the list of person elements in this file!
- Every reading (@id) after the hashtag for placeName must match an xml:id defined in the list of place elements in this file!