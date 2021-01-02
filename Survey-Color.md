**Hey @name can you please share me the survey link?**

1. Go to the survey 
2. Right-click anywhere on the web page. Your right-click menu will pop up in a drop-down box.
3. Select **Inspect** on the drop-down menu. 
4. Now on the right side you can see the source code of the survey
5. Look for the **_class attribute_** in the _**body tag**_
6. The **value** of the **_class attribute_** changes as you goto the _**next page**_ or the _**previous page**_
7. So, if you want to change the _**background color**_ of the opening image of any survey look for the **_class attributes value_** and then add the css to the footer of the survey settings 
8. You can get the value of the _**data-url**_  from the **body tag** itself

For example, 

`if <body class="blue">`  
**css**
`[data-url~="http://voxpop.youthkiawaaz.com/29-youarewhatyoueat"].blue {`
 `background-color: #006B87;`
`}`

9. Similarly, if you want to change the background color of any other page then look for the **_class attribute_** in the _**body tag**_ and follow everthing from step 7