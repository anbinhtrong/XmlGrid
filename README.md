# XmlGrid 📊

**XmlGrid** is a simple and intuitive web application built with ASP.NET Core MVC and Bootstrap 5 that allows you to instantly visualize XML data. Just drag and drop an XML file, and the application will render its contents into a clean, sortable, and searchable table.

---

## ✨ Key Features

-   **Drag & Drop Interface**: Easily upload XML files without navigating through file dialogs.
-   **Instant Rendering**: Client-side parsing for a fast and responsive experience.
-   **Bootstrap 5 Styling**: A modern and clean UI that looks great on all devices.
-   **No Backend Processing Needed**: All file reading and parsing are done securely in your browser.

---

## 🚀 How to Use

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/anbinhtrong/XmlGrid.git
    cd src\XMLGrid	
    ```

2.  **Run the application**:
    ```bash
    dotnet run
    ```

3.  **Open your browser** and navigate to `https://localhost:5001`.

4.  **Drag and drop** your XML file onto the designated area to see the data table.

## ⚙️ Application Workflow

The following diagram illustrates the entire client-side process from opening the page to viewing the data.

```mermaid
flowchart TD
    A["User opens the web page"] --> B{Waits for user action};
    B --> C["User drags an XML file over the drop zone"];
    C --> D["JavaScript highlights the drop zone"];
    D --> E["User drops the file"];
    E --> F["JavaScript captures the file"];
    F --> G{Is it an XML file?};
    G -- Yes --> H["FileReader API reads the file content"];
    G -- No --> I["Show an error message"];
    H --> J["DOMParser analyzes the XML string"];
    J --> K["JavaScript dynamically builds an HTML table"];
    K --> L["Injects the table into the page DOM"];
    L --> M["User sees the data displayed in a table"];
```