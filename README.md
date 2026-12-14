# css

What is Margin Collapse in CSS?
Margin collapse is a CSS layout behaviour in which the vertical margins of adjacent block-level elements combine into a single margin instead of being added together.
It occurs with margin-top and margin-bottom, not with horizontal margins (margin-left and margin-right).
Example:
<div class="box1">Box 1</div>
<div class="box2">Box 2</div>
.box1 {
  margin-bottom: 30px;
}
.box2 {
  margin-top: 20px;
}
In this example, the vertical gap between the two elements will be 30px, not 50px, because CSS collapses the margins and applies the larger positive value.
\[
\text{Collapsed margin} = \max(30px, 20px) = 30px
\]

Types of margin collapsing:
1. Adjacent sibling elements: The bottom margin of one block element collapses with the top margin of the next block element.
2. Parent and first child: The top margin of the first child can collapse with the top margin of its parent.
3. Parent and last child: The bottom margin of the last child can collapse with the bottom margin of its parent.
4. Empty block elements: An element with no content, height, padding, or border can have its own top and bottom margins collapse together.
   
- Two positive margins: The larger value wins.
- Two negative margins: The more negative value is applied.
- One positive and one negative margin: The positive value and negative value are added.
For example:
- 30px and 20px = 30px
- -30px and -20px = -30px
- 30px and -10px = 20px
- 
You can prevent margin collapsing by establishing a new Block Formatting Context (BFC) on the parent:
.parent {
  display: flow-root;
}
Other approaches include:
- display: flex
- display: grid
- Adding padding or a border to the parent.
- Using overflow: auto (although it may introduce unwanted scrolling).
  
Important technical points:
- Margin collapsing happens only with vertical margins in normal block layout.
- Margins of flex and grid items do not collapse with each other.
- Floated and absolutely positioned elements do not participate in normal margin collapsing.
- Horizontal margins never collapse.
- Margin collapsing does not mean margins disappear; it means they combine according to CSS layout rules.
