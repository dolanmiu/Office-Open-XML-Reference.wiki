The columns of a table are defined by the `<w:tblGrid>` element. The `<w:tblGrid>` contains an element `<w:gridCol>` for each possible cell size (sometimes called logical columns) in the table. The number of `<w:gridCol>` elements needed for the table's `<w:tblGrid>` is determined by extending each cell's vertical borders and counting the total number of columns defined by the lines. For example, the table below has three columns and needs 3 `<w:gridCol>` elements in its `<w:tblGrid>`.

## Word 2007 Example

![Example Table](http://i.imgur.com/ssQ1UU9.gif)

The `<w:tblGrid>` for this table is below:

```xml
<w:tblGrid>
    </w:gridCol w:w="2880"/>
    </w:gridCol w:w="2880"/>
    </w:gridCol w:w="2880"/>
</w:tblGrid>
```
**Reference:** ECMA-376, 3rd Edition (June, 2011), Fundamentals and Markup Language Reference § 17.4.49.

Things become more complicated when cells are not of equal length from row to row. For example, the table below has five columns and so needs 5 `<w:gridCol>` elements in its `<w:tblGrid>` element.