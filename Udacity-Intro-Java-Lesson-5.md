##Comparing Strings

use `equal`, not == 

## Comparing Decimal Number

use `Math.abs(x-y)<EPSILON`, not ==

### `i`th char

        for (int i = 0;i<word.length(); i++)

        {

            String letter = word.substring(i, i+1);

        }


------------------------------
    if(!"aeiouAEIPU".contains(longPost.substring(i,i+1)))
    {
        shortPost = shortPost + longPost.substring(i,i+1);
    }