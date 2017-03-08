A table consists of rows and cells and is structured much like an HTML table. It is defined with the <w:tbl> element.

```xml
<w:tbl>
    <w:tblPr>
        <w:tblStyle w:val="TableGrid"/>
        <w:tblW w:w="5000" w:type="pct"/>
    </w:tblPr>
    <w:tblGrid>
        <w:gridCol w:w="2880"/>
        <w:gridCol w:w="2880"/>
        <w:gridCol w:w="2880"/>
    </w:tblGrid>
    <w:tr>
        <w:tc>
            <w:tcPr>
                <w:tcW w:w="2880" w:type="dxa"/>
            </w:tcPr>
            <w:p>
                <w:r>
                    <w:t>AAA</w:t>
                </w:r>
            </w:p>
        </w:tc>
        <w:tc>
            <w:tcPr>
                <w:tcW w:w="2880" w:type="dxa"/>
            </w:tcPr>
            <w:p>
                <w:r>
                    <w:t>BBB</w:t>
                </w:r>
            </w:p>
        </w:tc>
        <w:tc>
            <w:tcPr>
                <w:tcW w:w="2880" w:type="dxa"/>
            </w:tcPr>
            <w:p>
                <w:r>
                    <w:t>CCC</w:t>
                </w:r>
            </w:p>
        </w:tc>
    </w:tr>
. . .

</w:tbl>
```
**Note**: When two adjacent tables having the same style are present together without any intervening `<w:p>` elements, the tables are treated as a single table.

**Reference**: ECMA-376, 3rd Edition (June, 2011), Fundamentals and Markup Language Reference § 17.4.38.

## Word 2007 Example

![Table Example](http://i.imgur.com/ssQ1UU9.gif)

### Elements:
The `<w:tbl>` element can contain a whole host of elements, mostly related to tracking revisions and adding custom XML. The core elements are shown below.

|Element|Description|
|---|---|
|tblGrid|Specifies the columns for the table. See Table Table Columns.<br>**Reference:** ECMA-376, 3rd Edition (June, 2011), Fundamentals and Markup Language Reference § 17.4.49.|
|tblPr|Specifies the table-wide properties for the table. These properties can be overridden by individual table level exception, row, and cell-level properties. See Table Table properties.<br>**Reference:** ECMA-376, 3rd Edition (June, 2011), Fundamentals and Markup Language Reference § 17.4.60.|
|tr|Specifies a table row. See Table Table Row.<br>**Reference:** ECMA-376, 3rd Edition (June, 2011), Fundamentals and Markup Language Reference § 17.4.79.|