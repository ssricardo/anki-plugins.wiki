The add-on style may be customized with CSS, like on other parts of the cards. 
The following styles are defined on the add-on:

    input.ftb {    
        border-radius: 5px;
        border: 1px solid;
        min-width: 30px;
        max-width: 400px;
        padding: 3px;    
        margin: 2px;
    }
    /* Medium - default */
    input.ftb-md {
      width: 150px;
    }
    input.ftb-sm {
      width: 75px;
    }
    input.ftb-xs {
      width: 60px;
    }
    input.ftb-lg {
      width: 250px;
    }
    input.st-incomplete {
        background-color: #FFFF77;
        color: #333;
    }
    input.st-error {
        background-color: #ff9999;
        color: #333;
    }
    input.st-ok {
        background-color: #99ff99;
        color: #333;
    }

Each `input` field has the class `ftb`. The other classes are related to the state or the size.

## Customizing

They rewrite the desired CSS rule, adding a `.card` before. For example: 

    .card input.st-incomplete {
        background-color: orange;
        color: blue;
    }

### Alternative

Some people also achieved this customization with the following rule: 

    code#typeans { font-family: "Verdana"; font-size: 20px;} #typeans { width: 150px; } center { display:inline; }

## Dynamic Input Size

The size of the input-field is dynamic, based on the number of characters of the value. 
From version 2.5, the number (multiplier) used on the calculation may be customized.   
Check out the configuration _input-len-times_. 

### CSS classes by text size

Starting on version 2025.03-1, the follow css classes are added according to the size of the text (in 4 groups):

    input.ftb-md {
    }
    input.ftb-sm {
    }
    input.ftb-xs {
    }
    input.ftb-lg {
    }