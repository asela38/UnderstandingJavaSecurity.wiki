What is Base64? 

https://en.wikipedia.org/wiki/Base64 

How Java Helps to deal with it ? 

https://docs.oracle.com/javase/8/docs/api/java/util/Base64.html


In [Base64Test](https://github.com/asela38/UnderstandingJavaSecurity/blob/master/src/test/java/com/asela/java/util/Base64Test.java#L67) is attempt of manually converting an String to base64. Since base 64 has some padding rules. Here it's choose a string which length is divisible by 3 ( subject.length() % 3 == 0 ) 