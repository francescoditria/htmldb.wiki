### Examples of commands
`import ui.Parser;`<br>
`...`<br>
`String result;`<br>
`Parser parser=new Parser();`<br>
`result=parser.parse("create database test");`<br>
`System.out.println(result);`<br>
`result=parser.parse("show databases");`<br>
`System.out.println(result);`<br>
`result=parser.parse("use test");`<br>
`System.out.println(result);`

