What is Message Digest?

https://en.wikipedia.org/wiki/Cryptographic_hash_function

Support of Java for Message Digest? 

https://docs.oracle.com/javase/8/docs/api/java/security/MessageDigest.html 

Here Iterating over different has functions and getting the digest values for same document

    MessageDigest digest = MessageDigest.getInstance(algo);
    
    try (
        InputStream in = Files.newInputStream(PATH);
    ) {
        byte[] buffer = new byte[8 * 1024];
        int bytesRead;
        while((bytesRead = in.read(buffer)) != -1) {
            digest.update(buffer, 0, bytesRead);
        }
    } catch (IOException e) {
        throw new UncheckedIOException(e);
    }
    Utility.decoratedPrint(
    		Utility.printHexBinary(digest.digest()).toLowerCase(), algo );