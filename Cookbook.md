Here are some solutions to common problems.

Below, you should replace all calls to `newGraphemeMatcher(s)` with an instantiation of a `GraphemeMatcher` of your choice, probably just `new GraphemeMatcher(s)`.

## Count emoji in string

    /**
     * @param input The string to count
     * @return The number of emoji in the given string
     */
    public static long countEmoji(String input) {
      return newGraphemeMatcher(input).results().count();
    }

    // countEmoji("alpha bravo charlie")      → 0L
    // countEmoji("alpha 🙂 bravo 🙂 charlie") → 2L

## Replace emoji with their names in string

    /**
     * @param input The string to transform
     * @return The given string with any emoji characters replaced with their respective names, enclosed in
     *         angle braces and in uppercase.
     */
    public static String replaceEmojiWithNames(String input) {
        return newGraphemeMatcher(input).replaceAll(r -> "<" + r.grapheme().getName().toUpperCase() + ">");
    }

    // replaceEmojiWithNames("alpha bravo charlie")      → "alpha bravo charlie"
    // replaceEmojiWithNames("alpha 🙂 bravo 🙂 charlie") → "alpha <SLIGHTLY SMILING FACE> bravo <SLIGHTLY SMILING FACE> charlie"

## Is string all emojis?

    /**
     * @param input The string to test
     * @return {@code true} if the given string is made up entirely of graphemes, or {@code false} otherwise.
     *         The empty string is considered to be all emoji.
     */
    public static boolean isStringAllEmoji(String input) {
      AtomicBoolean result = new AtomicBoolean(input.isEmpty());
      newGraphemeMatcher(input).results().forEachOrdered(new Consumer<GraphemeMatchResult>() {
        private boolean onto = true;
        private int lastEnd = 0;
    
        @Override
        public void accept(GraphemeMatchResult m) {
          if (m.start() != lastEnd)
            onto = false;
          lastEnd = m.end();
          result.set(onto && lastEnd == input.length());
        }
      });
      return result.get();
    }

    // isStringAllEmoji("")              → true
    // isStringAllEmoji("👩👩🏼👩🏽👩🏾👩🏿")      → true
    // isStringAllEmoji("👩 👩🏼 👩🏽 👩🏾 👩🏿")  → false
    // isStringAllEmoji("Hello, world!") → false
