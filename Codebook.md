The rules governing our markup:

# Rule 1.  
**For coding people and places**   
Use the `<persName>` element when tagging people.   
Use the `<placeName>` element when tagging places.  

# Rule 2.  
**For coding speech**  
Use the `<q>` element to represent when a character is speaking.  
  


# Schematron
- page breaks `<pb>` must be in numerical order
- every div element must contain an @type attribute
- Every reading (@ref) after the hashtag (Do we want to include hashtags?) for persName must match an xml:id defined in the list of person elements in this file!
- Every reading (@ref) after the hashtag for placeName must match an xml:id defined in the list of place elements in this file!
- There must be 10 div @type = Day and each must contain 10 div @type novella

* Feel free to add to these rules if you come up with them along the way!
