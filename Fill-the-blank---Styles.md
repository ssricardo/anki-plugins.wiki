The add-on styles may be customized with CSS, like on other parts of Anki cards. 
 
The following styles are defined on the add-on:

    input.ftb {    
        border-radius: 5px;
        border: 1px solid;
        min-width: 30px;
        max-width: 400px;
        padding: 3px;    
        margin: 2px;
    }

    /* Sizes: md (Medium), sm (Small), xs (extra-small), lg (Large) */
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

    /* Input field in distinct states */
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

If the rules above aren't applied, you try enforcing them by adding a `.card` before. For example: 

    .card input.st-incomplete {
        background-color: orange;
        color: blue;
    }

### Alternative

Some people also achieved this customization with the following rule: 

    code#typeans { font-family: "Verdana"; font-size: 20px;} #typeans { width: 150px; } center { display:inline; }

> This `#typeans` address the id of the input field directly, instead of CSS classes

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

## Customizing Result

For the back-card, some people prefer to have the feedback (like wrong answer) in a different position (or color/size, etc).  
It's possible to customize that too. The following CSS rules are available:  

    /* Container with the wrong response that you typed in */
    cloze.st-error {
        color: red;
        text-decoration: line-through;
    }

    /* Container with the wrong expected value */
    cloze.st-expected {
        color: blue;
        text-decoration: line-through;
    }

    /* When you typed it correctly */
    cloze.st-ok {
        color: blue;
        text-decoration: line-through;
    }


## I don't know CSS, help me

Luckily nowadays we have ChatGPT, and it works very well with such things.  
Example of request:  
> In the context of HTML and CSS, I have a text with the following CSS style:
     `cloze.st-error {
        color: red;
        text-decoration: line-through;
    }` 

> How to remove the line in the middle, make it a little smaller and add some space (a margin or padding) on the right side?

Try it out, interact with it a litte and it'll definitely help you. 
