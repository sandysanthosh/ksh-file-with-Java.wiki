Welcome to the ksh-file-with-Java wiki!


`try{`
`String scriptName = "test.ksh";`
`String argParameter = "satish"; // parameter passed to ksh file.`
`String scriptToBePassed = "/usr/bin/ksh "+scriptName+" "+argParameter;`
`Process proc = Runtime.getRuntime().exec(scriptToBePassed);`
`int exitValue = proc.waitFor();`
`s.o.p("Exit Value is : "+exitValue);`
`}`
`catch(Exception e)`
`{`
  `e.printStackTrace();`
`}`
