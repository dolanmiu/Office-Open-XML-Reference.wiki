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

|Element|Description|
|---|---|
|gridCol|Specifies the details about a single grid column. The attributes are:<br>`<w:w>` -- specifies the width of the column in twentieths of a point. This alone does not determine the actual width, however. It can be overridden when the table is displayed by the table layout algorithm or by the preferred widths of particular cells that are a part of the column.<br>**Reference:** ECMA-376, 3rd Edition (June, 2011), Fundamentals and Markup Language Reference § 17.4.16.|

## Cell Spanning

The first cell with contents "AAA" spans the first two logical columns, so the width is the sum of the first and second `<w:gridCol>` element values (1638 + 1242 = 2880). Note that the `<w:gridSpan>` value is 2, meaning the cell spans two logical columns. The second cell with contents "BBB" spans the third and fourth logical columns, so the width is the sum of the third and fourth `<w:gridCol>` element values (2880 + 2178 = 5058). The `<w:gridSpan>` value is also 2.

The `<w:gridSpan>` indicates a cell horizontally spanning multiple logical cells (as defined by the `<w:tblGrid>`, much like the HTML colspan attribute placed on a cell. Cells can also span vertically using the `<w:vMerge>` element/property in a `<w:tcPr>` element.

![Cell Spanning](http://i.imgur.com/3uZND67.gif)

The last two rows are shown below.

```xml
<w:tr>
    <w:tc>
        <w:tcPr>
            <w:tcW w:w="1638" w:type="dxa"/>
        </w:tcPr>
        <w:p>
            <w:r>
                <w:t>DDD</w:t>
            </w:r>
        </w:p>
    </w:tc>
    <w:tc>
        <w:tcPr>
            <w:tcW w:w="4122" w:type="dxa"/>
            <w:gridSpan w:val="2"/>
        </w:tcPr>
        <w:p>
            <w:r>
                <w:t>EEE</w:t>
            </w:r>
        </w:p>
    </w:tc>
    <w:tc>
        <w:tcPr>
            <w:tcW w:w="2880" w:type="dxa"/>
            <w:vMerge w:val="restart"/>
        </w:tcPr>
        <w:p>
            <w:r>
                <w:t>FFF</w:t>
            </w:r>
        </w:p>
        <w:p>
            <w:r>
                <w:t>III</w:t>
            </w:r>
        </w:p>
    </w:tc>
</w:tr>
<w:tr>
    <w:tc>
        <w:tcPr>
            <w:tcW w:w="2880" w:type="dxa"/>
            <w:gridSpan w:val="2"/>
        </w:tcPr>
        <w:p>
            <w:r>
                <w:t>GGG</w:t>
            </w:r>
        </w:p>
    </w:tc>
    <w:tc>
        <w:tcPr>
            <w:tcW w:w="2880" w:type="dxa"/>
        </w:tcPr>
        <w:p>
            <w:r>
                <w:t>HHH</w:t>
            </w:r>
        </w:p>
    </w:tc>
    <w:tc>
        <w:tcPr>
            <w:tcW w:w="2880" w:type="dxa"/>
            <w:gridSpan w:val="2"/>
            <w:vMerge/>
        </w:tcPr>
        <w:p/>
    </w:tc>
</w:tr>
```