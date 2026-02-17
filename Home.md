# Wikipage for mcp-statistics-denmark

Welcome to the official documentation for the **mcp-statistics-denmark** project. This server provides a high-performance bridge between the Model Context Protocol (MCP) and the official [Statistics Denmark (Danmarks Statistik) StatBank API](https://www.dst.dk/en/Statistik/hjaelp-til-statistikbanken/api).

---

## 📖 Overview
This MCP server allows AI models (like Claude) to interact directly with the Danmarks Statistik database. Instead of manually searching through the StatBank website, you can use natural language to query official Danish socio-economic data.

**Key Benefits:**
* **Real-time Access:** Queries live data directly from `api.statbank.dk`.
* **No Authentication:** The DST API is free and open, so no API keys are required.
* **English Language Support:** All metadata and data values are returned in English for easier integration with LLMs.

---

## 🛠 Tool Reference
The server exposes five primary tools to navigate and retrieve data.

| Tool | Purpose |
| :--- | :--- |
| `list_subjects` | Navigates the high-level hierarchy (e.g., Population, Labor, Education). |
| `list_tables` | Lists all tables under a specific subject. |
| `search_tables` | Finds tables using keywords across titles and descriptions. |
| `get_table_metadata` | Identifies variables (e.g., Year, Region) and their valid filter codes. |
| `get_table_data` | Retrieves the actual statistical figures based on selected filters. |

---

## 🔄 Standard Workflow
To get the most accurate data, follow this three-step discovery process:

1.  **Discovery:** Use `search_tables` to find the correct Table ID (e.g., `SKAT10` for taxes).
2.  **Inspection:** Use `get_table_metadata` to see which variables are required. This is crucial because you need specific **Value Codes** (like `000` for "All Denmark") to query the data.
3.  **Extraction:** Use `get_table_data` to pull the final numbers.

[Image of a flowchart showing the steps: Search Tables -> Get Table Metadata -> Get Table Data]

---

## 💻 Installation & Setup

### Prerequisites
* **Node.js:** v18 or higher.
* **npm:** v8 or higher.

### Local Setup
```bash
git clone [https://github.com/](https://github.com/)[your-username]/mcp-statistics-denmark
cd mcp-statistics-denmark