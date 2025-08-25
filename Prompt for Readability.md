I want to create an app to check a website for text readability.

Website can have visual clutter with text components. 

For each content block, measure the whitespace (empty space) around each side( top, bottom, left and right) by calculating the distance from the block’s edges to the nearest surrounding element or image edge.

Set a minimum whitespace requirement on a percentage of the block’s height or width.

Check compliance with whitespace threshold:
Compare the measured whitespace around each side of the content block to the minimum threshold.
If any sides whitespace is below the threshold, flag that block as having “Low whitespace”
The output should have the ID of the block (number of block, image, whatever works) and the flag “Low whitespace”. We only want to get the blocks that fail the readability test. 

Requested ranges:

Output: Low whitespace. Range: <10%
Output: Basic readability. Range 10%-15%
Output: Ideal readability. Range 15%-25%
Output: Highly readable. Range: 25%-40%
Output: Excessive whitespace. Range: >40%

For the user, they will add their website URL and it will return all text component and ranges that they fall into, as a list.

Each list item, will have the range description, i.e. Low, Basic, etc, and the text in the component itself.

