# 🎓 Academic Architect: Research Paper Formatter

Academic Architect is a zero-dependency, client-side web tool designed to instantly format academic paper content into professional, journal-ready layouts. It supports multiple widely used citation and publishing standards, making it easy to generate a polished document template for immediate submission or editing.

## ✨ Features

* **Multi-Format Support:** Easily switch between two major academic layout styles:
    * **IEEE Transactions:** Two-column layout with center-aligned metadata.
    * **Springer/Standard:** Single-column layout with left-aligned, standard paragraph spacing.
* **Real-Time Preview:** View how your title, authors, abstract, and section content will look in the selected format as you type.
* **Dynamic Author Management:** Add and remove authors and their affiliations instantly.
* **Structured Content Input:** Dedicated fields for the Title, Abstract, Keywords, and core research sections (Introduction, Methodology, Results, Conclusion, References).
* **Multiple Export Options:** Download your formatted content in two popular formats:
    * **Microsoft Word (.DOCX):** Generates a structured Word document with all styles, headings, and lists correctly applied (using the `docx` library).
    * **PDF:** Exports the rendered layout directly to a high-fidelity PDF (using browser native print functionality).

---

## 🚀 How to Use

Since this is a client-side application, you don't need a server or complex setup to run it.

### 1. Running Locally

1.  **Save the Code:** Copy the entire code block provided (HTML, CSS, and JavaScript) and save it as a single file named `index.html`.
2.  **Open in Browser:** Double-click the `index.html` file. It will open directly in your web browser (Chrome, Firefox, Edge, etc.).

### 2. Formatting Your Paper

1.  **Select Format:** Use the **Publication Format** dropdown to choose between **IEEE** and **Springer**.
2.  **Add Authors:** Use the **Add Author** button to enter names and affiliations. The preview will update the author block dynamically.
3.  **Enter Content:** Paste your paper's title, abstract, keywords, and text content into the corresponding text fields.
4.  **Enter References:** Paste your reference list (one reference per line) into the **References** text area. The Word export will automatically apply correct numbering/bulleting based on the chosen format.

---

## ⬇️ Download & Export

The buttons in the footer allow you to export the document in different ways:

### 📄 Download DOCX

* Click the **Download DOCX** button.
* This generates a native Microsoft Word file using the `docx.js` library.
* The DOCX file will contain all the necessary formatting (columns, font sizes, margins, headings) for the selected standard.

### 🖨️ Export PDF

* Click the **Export PDF** button.
* This triggers your browser's print dialogue.
* In the print dialogue box, select **"Save as PDF"** or **"Microsoft Print to PDF"** as the destination to save the high-fidelity HTML layout as a PDF document.

---

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **HTML5/CSS3** | Core structure and layout. |
| **JavaScript (Vanilla)** | All application logic, real-time preview updates, and data management. |
| **Bootstrap 5** | Styling for forms and responsive design elements. |
| **`docx` Library** | Client-side library used to programmatically generate the Microsoft Word (.DOCX) file structure. |
| **`FileSaver.js`** | Facilitates client-side file saving for the DOCX output. |

---

## 🤝 Contributing

Contributions are welcome! If you have suggestions for new formats (e.g., APA, ACM) or feature improvements, please open an issue or submit a pull request.
