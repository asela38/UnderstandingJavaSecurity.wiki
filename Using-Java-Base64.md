What is Base64? 

https://en.wikipedia.org/wiki/Base64 

How Java Helps to deal with it ? 

https://docs.oracle.com/javase/8/docs/api/java/util/Base64.html

* Manually Convert a String to Base64 *

In [Base64Test.manualBase64EncodingNonPaddingCase](https://github.com/asela38/UnderstandingJavaSecurity/blob/master/src/test/java/com/asela/java/util/Base64Test.java#L67), it is attempted to manually converting an String to base64. Since base 64 has padding rules, here it's choose a string which length is divisible by 3 ( subject.length() % 3 == 0 ). 

First I have constructed the base64 Alphabet [based on RFC648](https://tools.ietf.org/html/rfc4648)

    private static final Map<Integer, Character> RFC4648_ALPHABET = new HashMap<>(64, 1);
    static {
        AtomicInteger index = new AtomicInteger(0);
        HashMap<Character, Character> ranges = new LinkedHashMap<>(3, 1);
        ranges.put('A', 'Z');
        ranges.put('a', 'z');
        ranges.put('0', '9');
        ranges.forEach(
                (F, T) 
                ->  RFC4648_ALPHABET.putAll(
                        IntStream.rangeClosed(F, T)
                        .boxed()
                        .collect(
                                Collectors.toMap(
                                        k -> index.getAndIncrement(), 
                                        v -> new Character((char) v.intValue())
                                 )
                        )
                   )
         );

        RFC4648_ALPHABET.put(index.getAndIncrement(), '-');
        RFC4648_ALPHABET.put(index.getAndIncrement(), '_');

        Utility.decoratedPrint(RFC4648_ALPHABET, "RFC4648 Alphabet");

    }
    private static final Character RFC4648_PAD = new Character('=');

Then converted String to Binary String (Each character with 8 bit representation) 

        byte[] bytes = subject.getBytes();
        String subjectInBinary = 
                IntStream.range(0, bytes.length)
                    .map(i -> bytes[i]).boxed()
                    .map(Integer::toBinaryString)
                    .map(s -> "0" + s)
                    .peek(System.out::println).reduce((s1, s2) -> s1 + s2)
                    .get();

Thirdly split the string int 6 bit portions 

       String[] split = subjectInBinary.split("(?<=\\G.{6})");

Finally construct the base64 String using the previously constructed alphabet

       String base64String = 
                    Arrays.stream(split)
                        .map(s -> Integer.parseInt(s, 2))
                        .map(RFC4648_ALPHABET::get)
                        .map(String::valueOf)
                        .reduce((s1, s2) -> s1 + s2)
                        .get();