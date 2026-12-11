<h1 align="center">GroupDocs.Merger</h1>

<h3 align="center">Merge, split and reorganize the pages of 50+ document formats with one API for .NET, Java, Node.js and Python</h3>

<p align="center">
  <strong>GroupDocs.Merger</strong> is an on-premise document merger and splitter API. Combine PDF, Word, Excel, PowerPoint, Visio, OneNote, image and archive files, split documents by pages or intervals, and move, swap, rotate, extract or remove pages, with password protection and page previews, without Microsoft Office or Adobe Acrobat.
</p>

[![Product Page](https://img.shields.io/badge/Product%20Page-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.com/merger/)
[![Docs](https://img.shields.io/badge/Docs-2865E0?style=for-the-badge&logo=Hugo&logoColor=white)](https://docs.groupdocs.com/merger/)
[![Demos](https://img.shields.io/badge/Demos-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.app/merger/family)
[![API](https://img.shields.io/badge/API-2865E0?style=for-the-badge&logo=html5&logoColor=white)](https://reference.groupdocs.com/merger/)
[![Blog](https://img.shields.io/badge/Blog-2865E0?style=for-the-badge&logo=WordPress&logoColor=white)](https://blog.groupdocs.com/category/merger/)
[![Search](https://img.shields.io/badge/Search-2865E0?style=for-the-badge&logo=searchengin&logoColor=white)](https://search.groupdocs.com/)
[![Support](https://img.shields.io/badge/Support-2865E0?style=for-the-badge&logo=Discourse&logoColor=white)](https://forum.groupdocs.com/c/merger)
[![Temp License](https://img.shields.io/badge/Temp%20License-2865E0?style=for-the-badge&logo=rocket&logoColor=white)](https://purchase.groupdocs.com/temporary-license)

## Latest Merger News & Updates
* **NEW:** Released [GroupDocs.Merger for Python via .NET 26.12](https://releases.groupdocs.com/merger/python-net/release-notes/) on [PyPI](https://pypi.org/project/groupdocs-merger-net/), on the 26.11 engine and .NET 10: a `groupdocs-merger` command that merges, splits, extracts and removes pages, spreadsheet rows joined into one worksheet, control over the external resources a document loads, and previews and split parts in memory. Presentations no longer need `libgdiplus` on Linux and macOS.
* Released [GroupDocs.Merger.Mcp 26.9](https://www.nuget.org/packages/GroupDocs.Merger.Mcp), an MCP server that lets AI agents (Claude, Cursor, GitHub Copilot) merge and split documents **locally**: files never leave your machine. [Get started](https://products.groupdocs.com/merger/mcp/).
* Published [GroupDocs.Merger 26.11](https://www.nuget.org/packages/GroupDocs.Merger/) for .NET on NuGet: a .NET Framework 4.8 build, and Word page operations that follow the real page layout when a table spans several pages.
* Published GroupDocs.Merger [26.4 for Java](https://releases.groupdocs.com/java/repo/com/groupdocs/groupdocs-merger/26.4/), whose merged PDFs no longer double in size, and [24.12 for Node.js via Java](https://www.npmjs.com/package/@groupdocs/groupdocs.merger): OOXML compliance for Word output, and EMF and EMZ images.

## Supported Platforms & Repository Groups

### .NET Document Merger (C#, ASP.NET, Services)
Merge, split and page operations on .NET Framework 4.6.2 and 4.8 and on .NET 6, 8 and 10. `dotnet add package GroupDocs.Merger`
* **[GroupDocs.Merger-for-.NET](https://github.com/groupdocs-merger/GroupDocs.Merger-for-.NET)**: Core C# API examples for merge, split, rotate, swap, extract, remove and protect operations.
* **[pdf-binder-merge-multiple-docs-using-groupdocs-merger-dotnet](https://github.com/groupdocs-merger/pdf-binder-merge-multiple-docs-using-groupdocs-merger-dotnet)** and **[split-documents-into-page-chunks-for-rag-dotnet](https://github.com/groupdocs-merger/split-documents-into-page-chunks-for-rag-dotnet)**: A PDF binder from Word, Excel and PDF files, and page chunks for RAG ingestion.

```csharp
// Merge two Word documents into one (.NET)
using (GroupDocs.Merger.Merger merger = new GroupDocs.Merger.Merger("sample.docx"))
{
    merger.Join("append.docx");
    merger.Save("result.docx");
}
```

### Java Document Merger (Maven, Spring Boot)
Native Java library for combining and splitting PDF, Office, image and other files, from the [GroupDocs Maven repository](https://releases.groupdocs.com/java/repo/): `com.groupdocs:groupdocs-merger:26.4`.
* **[GroupDocs.Merger-for-Java](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Java)**: Java API examples for merge, split, rotate, swap, extract and security operations.
* **[merge-protected-pdfs-with-passwords-using-groupdocs-merger-java](https://github.com/groupdocs-merger/merge-protected-pdfs-with-passwords-using-groupdocs-merger-java)**: Unlock password-protected PDFs, merge them and protect the result.

```java
// Split pages 1, 2 and 3 of a PDF into single-page files (Java)
com.groupdocs.merger.Merger merger = new com.groupdocs.merger.Merger("sample.pdf");
try {
    merger.split(new com.groupdocs.merger.domain.options.SplitOptions("./page_{0}.pdf", new int[] {1, 2, 3}));
} finally {
    merger.dispose();
}
```

### Node.js Document Merger (Node.js via Java)
The Java engine from Node.js. `npm install @groupdocs/groupdocs.merger`
* **[GroupDocs.Merger-for-Node.js-via-Java](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Node.js-via-Java)**: Runnable Node.js samples for merging, splitting and page manipulation.

```javascript
// Merge two PDF files (Node.js via Java)
const groupdocs = require('@groupdocs/groupdocs.merger');

async function run() {
  const merger = new groupdocs.Merger('first.pdf');
  merger.join('second.pdf');
  await merger.save('merged.pdf');
}

run().catch(console.error);
```

### Python Document Merger (Python via .NET)
The .NET engine from Python 3.5 to 3.14, on Windows, Linux and macOS, with the runtime embedded. `pip install groupdocs-merger-net`
* **[GroupDocs.Merger-for-Python-via-.NET](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Python-via-.NET)**: Runnable Python examples for every documented scenario.
* **[billing-consolidator-demo-using-groupdocs-merger-python](https://github.com/groupdocs-merger/billing-consolidator-demo-using-groupdocs-merger-python)**: A bill from an invoice PDF and its attachments, with encrypted files and page ranges.
* [PyPI](https://pypi.org/project/groupdocs-merger-net/) · [Docs](https://docs.groupdocs.com/merger/python-net/) · [API reference](https://reference.groupdocs.com/merger/python-net/) · [Releases](https://releases.groupdocs.com/merger/python-net/)

```python
# Extract slides 2, 4 and 5 into a new presentation (Python via .NET)
from groupdocs.merger import Merger
from groupdocs.merger.domain.options import ExtractOptions

with Merger("sales-review.pptx") as merger:
    merger.extract_pages(ExtractOptions([2, 4, 5]))
    merger.save("sales-highlights.pptx")
```

The package also installs a `groupdocs-merger` command:

```bash
groupdocs-merger merge report.pdf appendix.pdf -o combined.pdf
groupdocs-merger extract sales-review.pptx -o sales-highlights.pptx --pages 2,4,5
```

### MCP Server for AI Agents (Claude, Cursor, Copilot)
Let AI agents merge, split and inspect documents through the GroupDocs engine, **locally over MCP**: no uploads, no cloud; it runs in evaluation mode out of the box and with your existing license.
* **[GroupDocs.Merger.Mcp](https://github.com/groupdocs-merger/GroupDocs.Merger.Mcp)**: The MCP server, with one-click IDE install buttons, a NuGet tool and a Docker image.
* **[GroupDocs.Mcp.Installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer)**: Cross-platform installer, per-client registration and post-install verification.
* **[GroupDocs.Merger.Mcp.Tests](https://github.com/groupdocs-merger/GroupDocs.Merger.Mcp.Tests)**: Integration suite that verifies every published release.

```bash
# Install and run in one command (.NET 10), then just ask your agent:
dnx GroupDocs.Merger.Mcp --yes
```

> "Merge invoice.pdf and terms.pdf into one file."
> "Split report.docx into one file per page."

🌐 [Product page](https://products.groupdocs.com/merger/mcp/) · 📘 [MCP documentation](https://docs.groupdocs.com/merger/mcp/) · 📦 [NuGet](https://www.nuget.org/packages/GroupDocs.Merger.Mcp) · [All GroupDocs MCP servers](https://docs.groupdocs.com/total/mcp/servers/)

### Business Use-Cases
* **Document assembly & collation:** Merge multiple contracts, proposals, or reports into a single deliverable.
* **Regulatory & compliance packets:** Combine evidence files, statements, and exhibits; lock or password-protect outputs.
* **Batch splitting & extraction:** Split PDFs or DOCX by ranges or intervals; extract select pages for review workflows.
* **Page-level clean-up:** Remove blank/obsolete pages, rotate misaligned scans, reorder pages before archiving.
* **Content packaging for apps:** Automate merge/split flows in SaaS portals, RPA bots, or ETL pipelines.

---

## ✅ API Key Features & Benefits
* **50+ formats**: PDF, DOCX, DOC, RTF, ODT, XLSX, XLS, ODS, CSV, PPTX, PPT, ODP, VSDX, ONE, HTML, EPUB, TXT, images (PNG, JPEG, TIFF, SVG and more) and archives (ZIP, TAR, 7Z).
* **Document merge**: Join whole documents or selected pages, place images one below another or side by side, and join spreadsheets as worksheets or as rows of one worksheet.
* **Document split**: Split by specific pages, page intervals, or into single-page files with custom naming; split text files by lines.
* **Page manipulation**: Reorder, swap, rotate, extract, or remove single/multiple pages.
* **Orientation & layout**: Change page orientation (portrait/landscape) and generate page previews.
* **Security operations**: Set, update, or remove passwords to protect merged or split outputs.
* **Metadata & info**: Retrieve document info and pages metadata for routing and auditing.
* **Performance & scale**: Optimized for server-side, batch document processing.

## 🆘 Technical Support & Resources
* **Documentation:** In-depth [Guides and Tutorials](https://docs.groupdocs.com/merger/).
* **Support:** Ask experts at the [GroupDocs Free Support Forum](https://forum.groupdocs.com/c/merger).
* **Evaluation:** Get a [Temporary License](https://purchase.groupdocs.com/temporary-license) for full feature testing.
* **Live Demo:** Try merge/split workflows online at [GroupDocs.Merger apps](https://products.groupdocs.app/merger/family).

## 🏷️ Tags

`python` `mcp` `mcp-server` `ai-agents` `document-merger` `document-splitter` `merge-pdf` `split-pdf` `merge-docx` `split-docx` `merge-powerpoint` `split-powerpoint` `merge-excel` `page-extraction` `page-rotation` `page-reordering` `merge-documents-api` `on-premise` `dotnet` `java` `nodejs`
