# Welcome to the Javascript-semicolon-second-rule- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-semicolon-first-rule-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-semicolon-third-rule-/wiki)
***

This project contains the second rule of semicolons in Javascript. The other ones are found here:

* [First rule](https://github.com/Incrementis/Javascript-semicolon-first-rule-)
* [Third rule](https://github.com/Incrementis/Javascript-semicolon-third-rule-)

Javascript inserts internally semicolons, according to second rule:

1. When a following character cannot be parsed 

## Chracters
Nevertheless there are five characters which can be troublesome and should be used mindful. These are

|Character|Name          |
|---------|--------------|
|"_**(**_"|Paranthesis   |
|"_**[**_"|Square bracket|
|"_**+**_"|Plus          |
|"_**-**_"|Minus         |
|"_**/**_"|Slash         |

It is recommended to keep an eye to the next line following a statement, because it could help to avoid or find an error.

Another awareness should be invested when concatenating js files. With concatenating files it is meant that for example the content of two files are merged into one.

## Keywords
A newline directly after some specific keywords could cause unwanted results. These keywords are:

<table>
         <tr>
                <th>Keyword</th>
                <th>Example</th>
                <th>Description</th>
        </tr>
        <tr>
                <td>"<b>return</b>"</td>
                <td><pre lang = "javascript">
return
a;
                    </pre>  
                <td>No parse error, but does not return the value of a!</td>
        </tr>
        <tr>
                <td>"<b>throw</b>"</td>
                <td><pre lang = "javascript">
throw
"ERROR!";
                    </pre> 
                <td>Parse Error</td>
        </tr>
        <tr>
                <td>"<b>break</b>"</td>
                <td><pre lang = "javascript">
Label_one:
for(var i = 0; i < 4; ++i)
{
        Label_two:
        for(var j = 0; j < 2; ++j)
        {
           //ATTENTION
           break
           Label_one;
        }
}
                    </pre> 
                <td>No parse Error, but does not break <a href = "https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/label">Label_one!</a></td>
        </tr>
        <tr>
                <td>"<b>continue</b>"</td>
 <td><pre lang = "javascript">
Label_one:
for(var i = 0; i < 4; ++i)
{
        Label_two:
        for(var j = 0; j < 2; ++j)
        {
           //ATTENTION
           continue
           Label_one;
        }
}
                    </pre> 
                <td>No parse Error, but does not continue Label_one!</td>
        </tr>
</table>

For deeper insight, please execute the projects "**index.html**" and analyse "**rule.js**"!


## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.


![ERROR: No image found!](https://github.com/Incrementis/Javascript-semicolon-second-rule-/blob/master/wiki_images/Figure1.jpg)


To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.