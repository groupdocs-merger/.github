## Document Merger & Splitter API

[![Product Page](https://img.shields.io/badge/Product%20Page-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.com/merger/)
[![Docs](https://img.shields.io/badge/Docs-2865E0?style=for-the-badge&logo=Hugo&logoColor=white)](https://docs.groupdocs.com/merger/)
[![Demos](https://img.shields.io/badge/Demos-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.app/merger/family)
[![API](https://img.shields.io/badge/API-2865E0?style=for-the-badge&logo=html5&logoColor=white)](https://reference.groupdocs.com/merger/)
[![Blog](https://img.shields.io/badge/Blog-2865E0?style=for-the-badge&logo=WordPress&logoColor=white)](https://blog.groupdocs.com/category/merger/)
[![Search](https://img.shields.io/badge/Search-2865E0?style=for-the-badge&logo=searchengin&logoColor=white)](https://search.groupdocs.com/)
[![Support](https://img.shields.io/badge/Support-2865E0?style=for-the-badge&logo=Discourse&logoColor=white)](https://forum.groupdocs.com/c/merger)
[![Temp License](https://img.shields.io/badge/Temp%20License-2865E0?style=for-the-badge&logo=rocket&logoColor=white)](https://purchase.groupdocs.com/temporary-license)

**GroupDocs.Merger** is a high-performance document merger and splitter API. Combine PDF and Office files, split documents by pages or intervals, reorder, rotate, swap, extract, or remove pages—ideal for document assembly, content reorganization, and file hygiene workflows.

## 📰 Latest Merger News & Updates
* Implemented accessibility-respecting PDF merge/split flows to preserve tags, reading order, and structure.
* Published [GroupDocs.Merger for .NET](https://www.nuget.org/packages/GroupDocs.Merger).
* New blog articles on page-level manipulation, document protection, and preview generation at [GroupDocs.Merger Product Family](https://blog.groupdocs.com/categories/groupdocs.merger-product-family/).

## 📂 Supported Platforms & Repository Groups

### 🌐 .NET Document Merger (C#, ASP.NET, WinForms)
Enterprise-grade API for merging, splitting, and page manipulation on .NET Framework and .NET Core.
* **[GroupDocs.Merger-for-.NET](https://github.com/groupdocs-merger/GroupDocs.Merger-for-.NET)**: Core C# API with merge, split, rotate, swap, extract, remove, and protect operations.
* **Live Demos**: Explore hosted UI examples for PDF/Office merge & split scenarios.

```csharp
// Quick .NET Merge Example (merge two DOCX files)
string filePath1 = @"c:\docs\sample.docx";
string filePath2 = @"c:\docs\append.docx";
string output = @"c:\docs\result.docx";

using (var merger = new GroupDocs.Merger.Merger(filePath1))
{
    merger.Join(filePath2);
    merger.Save(output);
}
```

### ☕ Java Document Merger (Maven, Spring)
Native Java library for combining and splitting PDFs, Office files, images, and more.
* **[GroupDocs.Merger-for-Java](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Java)**: Java API for merge, split, rotate, swap, extract, and secure operations.

```java
// Quick Java Split Example (split PDF into single-page files)
try (com.groupdocs.merger.Merger merger = new com.groupdocs.merger.Merger("sample.pdf")) {
    com.groupdocs.merger.domain.options.SplitOptions options =
        new com.groupdocs.merger.domain.options.SplitOptions("page_{0}.pdf", new int[] {1,2,3});
    merger.split(options);
}
```

### 🟩 Node.js Document Merger (Node.js via Java)
Fast Node.js integration that wraps the Java engine for cross-platform merge & split automation.
* **[GroupDocs.Merger-for-Node.js-via-Java](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Node.js-via-Java)**: Runnable Node.js samples for merging, splitting, and page manipulation.

```javascript
// Quick Node.js Merge Example (PDF merge)
const groupdocs = require('@groupdocs/groupdocs.merger');

async function run() {
  const merger = new groupdocs.Merger('first.pdf');
  merger.join('second.pdf');
  await merger.save('merged.pdf');
}

run().catch(console.error);
```

### 🐍 Python Document Merger (Python via .NET)
Python scripts powered by the .NET engine to merge, split, and reorder documents at scale.
* **[GroupDocs.Merger-for-Python-via-.NET](https://github.com/groupdocs-merger/GroupDocs.Merger-for-Python-via-.NET)**: Python API for PDF/Office merge, split, rotate, and page-level operations.

```python
# Quick Python Extract Example (pull out selected pages)
from groupdocs.merger import Merger, ExtractOptions

with Merger("presentation.pptx") as merger:
    options = ExtractOptions([2, 4, 5])
    merger.extract_pages(options, "slides.pptx")
```

### Business Use-Cases
* **Document assembly & collation:** Merge multiple contracts, proposals, or reports into a single deliverable.
* **Regulatory & compliance packets:** Combine evidence files, statements, and exhibits; lock or password-protect outputs.
* **Batch splitting & extraction:** Split PDFs or DOCX by ranges or intervals; extract select pages for review workflows.
* **Page-level clean-up:** Remove blank/obsolete pages, rotate misaligned scans, reorder pages before archiving.
* **Content packaging for apps:** Automate merge/split flows in SaaS portals, RPA bots, or ETL pipelines.

---

## ✅ API Key Features & Benefits
* **Document merge**: Combine two or more documents (PDF, DOCX, XLSX, PPTX, images, Visio, OneNote, HTML, TXT, XPS).
* **Document split**: Split by specific pages, page intervals, or into single-page files with custom naming.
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

`document-merger` `document-splitter` `merge-pdf` `split-pdf` `merge-docx` `split-docx` `merge-powerpoint` `split-powerpoint` `page-extraction` `page-rotation` `page-reordering` `merge-documents-api` `document-assembly` `document-collation` `document-automation` `pdf-merge` `pdf-split` `office-merge` `office-split` `page-manipulation-api` `content-reorganization` `document-workflow`
