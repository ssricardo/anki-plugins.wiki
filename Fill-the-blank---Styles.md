The add-on style may be customized with CSS, like on other parts of the cards. 
The following slyles are defined on the add-on:

    input.ftb {    
        border-radius: 5px;
        border: 1px solid;
        width: 150px;
        min-width: 120px;
        max-width: 400px;
        padding: 3px;    
        margin: 2px;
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

> Until 1.7 they were forced with "!important", that is being removed on new releases

Each `input` field has the class `ftb`. The other classes are related to the state.

## Customizing

They rewrite the desired CSS rule, adding a `.card` before. For example: 

    .card input.st-incomplete {
        background-color: orange;
        color: blue;
    }

### Alternative

Some people also achieved this customization with the following rule: 

    code#typeans { font-family: "Verdana"; font-size: 20px;} #typeans { width: 150px; } center { display:inline; }
