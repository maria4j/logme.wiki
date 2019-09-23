```text
<message> ::= "" 
            | <messagePart> 
            | <messagePart> <message> 

<messagePart> ::= <tags> 
            | <text> 
            | <parameters> 

<tags> ::= <tag> 
         | <tag> <tags> 

<tag> ::= "[" <string> "]"

<parameters> ::= <openingMark> <singlelineParameters> <closingMark>
               | <multilineOpeningMark> <multilineParameters> <multilineClosingMark>

<singlelineParameters> ::= <parameter> 
                         | <parameter> <delimiter> <singlelineParameters>

<multilineParameters> ::= <parameter> 
                        | <parameter> <multilineDelimiter> <multilineParameters>

<openingMark> ::= "{" 
<multilineOpeningMark> ::= "{" <eol> <indent>

<closingMark> ::= "}" 
<multilineClosingMark> ::= <eol> <indent> "}"

<delimiter> ::= ", " 
<multilineDelimiter> ::= ", " <eol> <indent>

<eol> ::= system line break
<indent> ::= computable indent 

<parameter> ::= <name> "=" <value>
              | <name> "=" "[" <values> ]"

<values> ::= <value>
           | <value> ", " <values>

<value> ::= <primitive>
          | <wrapper>
          | <string>
          | <object>

<primitive> ::= boolean 
              | byte 
              | int 
              | short 
              | long 
              | float 
              | double 
              | char

<wrapper> ::= java.lang.Boolean 
            | java.lang.Byte 
            | java.lang.Integer 
            | java.lang.Short 
            | java.lang.Long 
            | java.lang.Float 
            | java.lang.Double
            | java.lang.Character

<object> ::= java.lang.Object

<text>, <name>, <string> ::= java.lang.String
```