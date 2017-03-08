The columns of a table are defined by the `<w:tblGrid>` element. The `<w:tblGrid>` contains an element `<w:gridCol>` for each possible cell size (sometimes called logical columns) in the table. The number of `<w:gridCol>` elements needed for the table's `<w:tblGrid>` is determined by extending each cell's vertical borders and counting the total number of columns defined by the lines. For example, the table below has three columns and needs 3 `<w:gridCol>` elements in its `<w:tblGrid>`.

### Word 2007 Example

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

### Word 2007 Example

![Not Equal Length Table](http://i.imgur.com/6PUPKC9.gif)

The `<w:tblGrid>` for this table is below:

```xml
<w:tblGrid>
    </w:gridCol w:w="1638"/>
    </w:gridCol w:w="1242"/>
    </w:gridCol w:w="2880"/>
    </w:gridCol w:w="2178"/>
    </w:gridCol w:w="702"/>
</w:tblGrid>
```

**Note:** The width of each cell (`<w:tcW>`) will equal one of the `<w:gridCol>` element values, or will be the sum of two or more when the table is not sized automatically.

Consider the first row in the table directly above. It looks like this:

```xml
<w:tr>
    <w:tc>
        <w:tcPr>
            <w:tcW w:w="2880" w:type="dxa"/>
            <w:gridSpan w:val="2"/>
        </w:tcPr>
        <w:p>
            <w:r>
                <w:t>AAA</w:t>
            </w:r>
        </w:p>
    </w:tc>
    <w:tc>
        <w:tcPr>
            <w:tcW w:w="5058" w:type="dxa"/>
            <w:gridSpan w:val="2"/>
        </w:tcPr>
        <w:p>
            <w:r>
                <w:t>BBB</w:t>
            </w:r>
        </w:p>
    </w:tc>
    <w:tc>
        <w:tcPr>
            <w:tcW w:w="702" w:type="dxa"/>
        </w:tcPr>
        <w:p>
            <w:r>
                <w:t>CCC</w:t>
            </w:r>
        </w:p>
    </w:tc>
</w:tr>
```

## Elements

The `<w:tblGrid>` element contains one or more `<w:gridCol>` elements. (The `<w:tblGridChange>` element for tracking revisions has been omitted.)