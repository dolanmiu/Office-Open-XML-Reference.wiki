DrawingML is the language for defining graphical objects such as pictures, shapes, charts, and diagrams within OOXML documents. It also specifies package-wide appearance characteristics, i.e., the package's theme. DrawingML is not a standalone markup language; it supports and appears within wordprocessingML, spreadsheetML, and presentationML documents. DrawingML is distinct from SVG and VML. SVG (scaleable vector graphics) is a graphics file format for two-dimensional graphics in XML. It is used mostly on the web and in desktop publishing. VML is a competing language for vector graphic files. It is now largely deprecated in favor of SVG. According to the ECMA OOXML specification, "The DrawingML format is a newer and richer format created with the goal of eventually replacing any uses of VML in the Office Open XML formats. VML is a transitional format; it is included in Office Open XML for legacy reasons only." VML is still used extensively within Microsoft Word for certain graphic components, in particular for things as shapes and text boxes.

DrawingML is a sprawling, confusing set of specifications for a number of different visual components within office documents. It is composed of a number of different namespaces, and care must be taken to be sure you have the correct namespace and namespace prefix for a given element within a particular document type. One must also be mindful of the differences between specification of the object and placement of the object within the document. Sometimes the definition (and namespace) of the object is the same throughout the three document types and only the specification of placement varies from document type to document type. In other cases, both the object and placement are unique to each document type.

Below is a brief summary of the various object types within the three document types and their corresponding namespaces. DrawingML objects such as charts and diagrams in any document type are all placed within a `<a:graphic>` element, which in turn contains a `<a:graphicData>` element. These elements are part of the main drawingML namespace: `xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main"`. The `<a:graphicData>` element is essentially undefined, so applications can support or not support the particular object that is defined within it. The element has a uri attribute which is used to specify the type of data and/or "server" that can process the contents of the element. For example, the uri for a picture within Word is `"http://schemas.openxmlformats.org/drawingml/2006/picture"`. Microsoft Office supports a set of objects, including charts, diagrams, locked canvas, table, ole, etc. Other applications will have their own set of supported object types.

## Pictures

The picture object is defined with other content in the content part, document.xml, within the `<pic:pic>` element. This is wrapped within a `<w:drawing>` element within the regular wordprocessing namespace: `xmlns:w="http://schemas.openxmlformats.org/wordprocessingml/2006/main"`.

The namespace for the picture definition is `xmlns:pic="http://schemas.openxmlformats.org/drawingml/2006/picture"`.

The XML for placement of the picture (e.g., whether it is inline [`<wp:inline>`] or anchored [`<wp:anchor>`]) is within the wordprocessing drawingML namespace: `xmlns:wp="http://schemas.openxmlformats.org/drawingml/2006/wordprocessingDrawing"`.

Shapes	See textboxes below.

## Charts
	
A diagram is defined outside of the regular content (`document.xml`) part and is instead defined in a separate part (one for each chart), `chart1.xml` (or `chart2.xml`, etc.).

The chart is placed in the document.xml within a `<a:graphicData>` element, as noted above, by placing a reference to the chart part in an attribute of `<a:graphicData>`. The namespace (and uri attribute value of <a:graphicData>) for the diagram specification is `xmlns:dgm="http://schemas.openxmlformats.org/drawingml/2006/chart"`.

The XML for placement of the chart (e.g., whether it is inline [`<wp:inline>`] or anchored [`<wp:anchor>`]) is within the wordprocessing drawingML namespace: `xmlns:wp="http://schemas.openxmlformats.org/drawingml/2006/wordprocessingDrawing"`.

## Diagrams

A diagram is defined outside of the regular content (`document.xml`) part and is instead defined in a group of four separate parts (one group for each diagram): `colors#.xml`, `data#.xml`, `layout#.xml`, and `quickStyle#.xml`. There is also a fifth part, `drawing#.xml`, which Microsoft added as an extension for persisting diagram layout information.

The diagram is placed in the document.xml within a `<a:graphicData>` element, as noted above, by placing references to the diagram parts using a `<dgm:relIds>` element. The namespace (and uri attribute value of `<a:graphicData>`) for the diagram specification is `xmlns:dgm="http://schemas.openxmlformats.org/drawingml/2006/diagram"`.

The XML for placement of the diagram (e.g., whether it is inline [`<wp:inline>`] or anchored [`<wp:anchor>`]) is within the wordprocessing drawingML namespace: `xmlns:wp="http://schemas.openxmlformats.org/drawingml/2006/wordprocessingDrawing"`.

## Textboxes
Shapes and textboxes in Microsoft Word 2003 and 2007 are implemented with VML, which has been largely deprecated and is not covered on this site. With Word 2010, Microsoft has moved toward using the same data structures that are used for diagrams and charts. Word 2010 includes both VML and drawingML in the XML for the document, using `<mc:AlternateContent>` with a pair of child elements: `<mc:Choice Requires="wps">`, which contains the drawingML xml, and `<mc:Fallback>`, which contains the VML. The wps for the Requires attribute refers to the new namespace word wordprocessing shapes (as well as to the uri attribute value of `<a:graphicData>`): `xmlns:wps="http://schemas.microsoft.com/office/word/2010/wordprocessingShape"`.

Textboxes and shapes are inserted within the `<a:graphicData>` element, using a `<wps:wsp>` element. The extensions by Microsoft of drawingML for Word are not covered in detail here. Finally, note that text frames are similar to text boxes in many ways, but their underlying XML is very different. They are not part of drawingML. Instead they are within wordprocessingML and their specification is part of the specification of a paragraph. See WordprocessingML - Text Frames.

## Themes
Themes enable common styling across document types and are defined within the main drawingML namespace: `xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main"`. They are defined in a separate `theme1.xml` part.